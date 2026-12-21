# mifaced-rs

A native Rust implementation of the Android Face AIDL HAL with a QSEECom
`seccammi` TA backend, including an OPlus/ColorOS-compatible enrollment layer.

The HAL implements `IFace`/`ISession`, the Camera2 NDK pipeline, the QSEECom
transport, and the `seccammi` TA protocol, and adds the enrollment behavior
expected by the OPlus biometrics framework:

- translation of stock TA `vendorCode` values into OPlus enrollment help codes;
- a deterministic five-step enrollment progress sequence;
- preview retention and camera reuse when enrollment fails or is canceled;
- retry-safe camera opening without restarting the secure preview stream.

The non-secure world never stores face templates. Frames, secure buffer file
descriptors, and HardwareAuthTokens are forwarded between the framework, the
camera provider, and the TA.

## Architecture

```text
┌─────────────────────────────────────────────────────────────────────┐
│ Android framework                                                   │
│  FaceService / Settings / Keyguard                                  │
│    │ Binder: IFace, ISession, ISessionCallback                      │
│    │ Binder: IMiSecCam (compatibility)                              │
└────┼────────────────────────────────────────────────────────────────┘
     │
┌────▼────────────────────────────────────────────────────────────────┐
│ /odm/bin/hw/mifaced (this project)                                  │
│                                                                     │
│  main.rs    registers Binder services, joins the thread pool        │
│  service.rs IFace / ISession state machine, enrollment policy       │
│  unlock.rs  typed TA command layer, HAT serialization               │
│  ta.rs      QSEECom FFI, shared buffers, secure/ION descriptors     │
│  camera.rs  Camera2 NDK FFI, image reader, preview surface parking  │
│  seccam.rs  IMiSecCam Binder endpoint                               │
└────┬──────────────────────────────┬─────────────────────────────────┘
     │ dlopen/dlsym                 │ dlopen/dlsym
     │                              │
┌────▼──────────────────┐   ┌───────▼─────────────────────────────────┐
│ libcamera2ndk_vendor  │   │ libQSEEComAPI                           │
│ libmediandk           │   │                                         │
│ libnativewindow       │   │  start_app / start_app_V2               │
│                       │   │  send_cmd / send_modified_cmd_64        │
│ Camera provider,      │   │  set_bandwidth / shutdown_app           │
│ secure buffers        │   └───────┬─────────────────────────────────┘
└───────────────────────┘           │
                                    │ QSEECom
                              ┌─────▼──────────────────────────────┐
                              │ Qualcomm TEE / QSEE                │
                              │  seccammi TA                       │
                              │  keymaster64 TA                    │
                              │                                    │
                              │  templates, matching, HAT MAC      │
                              └────────────────────────────────────┘
```

## Runtime model

`src/main.rs` starts logcat under the `oplus-miface` tag, optionally opens the camera
once when `/data/local/tmp/camtest` exists, initializes the TA, registers
`IFace/default` and `IMiSecCam/default`, and joins the Binder thread pool.

Each `createSession` creates a session with its own state (`Idle`, `Busy`,
`Closed`) and callback. Enrollment and authentication run on named worker
threads (`face-enroll`, `face-authenticate`). Cancellation is an atomic flag
which also wakes the frame wait condition.

Global resources are serialized:

- the TA is protected by a process-wide mutex;
- only one camera session may be open or parked at a time.

### Session operation map

| AIDL method | Behavior |
| --- | --- |
| `generateChallenge` | TA `0x5208`; returns challenge or `0` |
| `revokeChallenge` | TA `0x5209`; echoes revoked challenge |
| `getEnrollmentConfig` | Returns an empty list |
| `enroll` | TA `0x520a`, opens camera, processes frames, TA `0x520b` |
| `authenticate` | TA `0x520c`, opens camera, processes frames, TA `0x520d` |
| `detectInteraction` | Unsupported; reports `UNABLE_TO_PROCESS` |
| `enumerateEnrollments` | TA `0x5206`; callback with ID list |
| `removeEnrollments` | TA `0x5201`; callback with removed IDs |
| `getFeatures` | TA `0x5204`; requires at least one enrolled face |
| `setFeature` | TA `0x5205`; HAT required |
| `getAuthenticatorId` | TA `0x5202`; callback with ID |
| `invalidateAuthenticatorId` | TA `0x5203`; callback with new ID |
| `resetLockout` | TA `0x520e`; HAT required |
| `close` | Marks the session closed; emits `onSessionClosed` |
| `*WithContext` | Delegates to the non-context implementation |
| `onContextChanged` | No-op |

Operations are serialized by `Session::begin()`. If the state is not `Idle`, the
HAL retries up to six times with increasing 150 ms delays. A closed session
rejects new work.

Vendor error codes used by this HAL:

- `0x7d1` — session state machine error
- `0x7d4` — camera open error

## Enrollment flow

1. The framework calls `enroll(hat, enrollmentType, features, previewSurface)`.
2. The HAL packs the AIDL `HardwareAuthToken` into its 69-byte form and sends
   `0x520a` (`enroll_start`). Success is reported as `0x778899`.
3. The camera opens in secure or non-secure mode. When the framework supplies a
   preview `NativeHandle`, the HAL converts it into a `native_handle_t` and adds
   a second Camera2 output for preview alongside the image-reader output.
4. Each image is processed by TA command `0x520f` (`process_frame`):
   - secure mode: the `AHardwareBuffer` native handle is inspected and its file
     descriptor is passed to the TA through QSEECom;
   - non-secure mode: YUV420_888 is converted to NV12 and sent through the
     shared-buffer path.
5. A non-zero TA process status is reported through
   `onEnrollmentFrame(EnrollmentFrame { stage: FIRST_FRAME_RECEIVED, ... })`.
   A zero status ends the frame loop.
6. The HAL calls `0x520b` (`enroll_end`). The returned value becomes the
   enrollment ID used by the final `onEnrollmentProgress(enrollmentId, 0)`.
7. On success the camera remains open for 3800 ms while frames continue to be
   acquired and deleted. This keeps the preview stream alive while the framework
   runs its success animation and detaches the preview surface.

The enrollment timeout is 60 seconds. All in-progress frames use
`FIRST_FRAME_RECEIVED`; progress detail is carried in `vendorCode` and
`acquiredInfo`.

### OPlus help-code mapping

The stock TA reports its own vendor information codes. The OPlus framework adds
`1000` to `vendorCode` to obtain a help code and then ignores values it has no
string for. The HAL therefore maps the raw TA value directly onto the OPlus help
code space:

```rust
const OPLUS_ENROLL_TIP: i8 = 11;

fn oplus_help_code(info: u32) -> i8 {
    match info as i32 {
        1..=9 | 11 | 12 | 14 | 21 | 101 | 104 | 112..=115 | 119 => info as i8,
        _ => OPLUS_ENROLL_TIP,
    }
}
```

- Known OPlus codes are passed through as `acquiredInfo`.
- Any other code becomes `11`, the generic “keep your face in the frame” tip.
- The original TA value is always preserved in `vendorCode`.

Raw TA values observed during enrollment include `19`, `30`, `1001`, and
`7587`. Their semantics are not decoded; they reach the framework as help code
`11`.

### Enrollment progress

`onEnrollmentProgress` is used to drive the OPlus enrollment animation:

```text
first processed frame      5, 4
every ~700 ms thereafter   3, 2, 1
on success                 enrollmentId, 0
```

Intermediate callbacks use `enrollmentId = 0` so the framework does not treat
them as a completed enrollment. The first frame emits `5` and `4` immediately to
force a redraw, then the remaining values are paced. A retry starts a fresh
sequence.

### Failure and preview retention

When enrollment fails or is canceled, Settings releases its preview handle. If
the HAL stops the stream and closes the camera at that point, the secure preview
surface loses its producer and the next preview turns solid green.

The HAL instead keeps the camera repeating and parks it:

- timeout → `Error::TIMEOUT`;
- canceled (`Settings` gives up, TA code `5`) → `Error::CANCELED`;
- other non-zero result → `Error::UNABLE_TO_PROCESS`;
- camera/TA error → `Error::HW_UNAVAILABLE`.

When the failure is not a camera error, `Camera::park()` drains pending images,
keeps the repeating request active, and stores the camera in `SPARE_CAMERA`.
A generation-tagged watchdog closes the parked camera after 30 seconds of
inactivity. If a new enrollment arrives first, the parked camera is reused when
its secure mode and preview integer payload match, which avoids tearing down the
surface that Settings is about to reuse.

If no parked camera is available, `open_with_preview` retries for up to
4000 ms with 150 ms backoff while waiting for the busy flag. The retry loop also
checks the spare slot so a concurrently parked camera can satisfy the open.

## Authentication flow

1. The framework calls `authenticate(operationId)`.
2. The HAL sends `0x520c` (`authenticate_start`). The TA response selects the
   path: continue, `onLockoutTimed(value)`, `onLockoutPermanent()`, or
   `UNABLE_TO_PROCESS`.
3. The camera is opened without a preview surface and frames are processed with
   `0x520f`, identically to enrollment.
4. On frame completion the HAL sends `0x520d` (`authenticate_end`). A zero status
   yields the enrollment ID and a packed 69-byte HAT at response offset `0x13`.
   The HAT is parsed into the AIDL structure and emitted through
   `onAuthenticationSucceeded(enrollmentId, hat)`.
5. Failures, missing tokens, timeouts, cancellation, and camera errors produce
   `onAuthenticationFailed()` or the corresponding error callback.

The authentication timeout is 5 seconds. The HAL does not verify the HAT MAC;
the token is produced by the TA and consumed by the framework/Keymaster.

### Buffer draining

The image reader is created with `maxImages = 4`. If the HAL stops calling
`AImageReader_acquireLatestImage` while the camera remains active, the producer
blocks when all slots are full. The 3800 ms success hold and the park path both
drain the reader explicitly:

```text
wait for frame or deadline
while acquireLatestImage() succeeds:
    delete image
```

This preserves the preview stream and prevents a stalled camera pipeline.

## Camera pipeline

Camera access is runtime-bound with `dlopen`/`dlsym`; there is no link-time
dependency on vendor camera libraries.

Libraries searched, in order:

- `libcamera2ndk_vendor.so`, `/vendor/lib64/libcamera2ndk_vendor.so`,
  `libcamera2ndk.so`, `/system/lib64/libcamera2ndk.so`
- `libmediandk.so`, `/system/lib64/libmediandk.so`
- `libnativewindow.so`, `/system/lib64/libnativewindow.so`

Camera setup:

| Setting | Value |
| --- | --- |
| Camera selection | First camera reporting `LENS_FACING_FRONT` |
| Template | `TEMPLATE_PREVIEW` |
| Image size | `640x480` |
| Image format | `YUV_420_888` (`0x23`) |
| Reader capacity | `4` |
| Non-secure usage | `USAGE_CPU_READ_OFTEN` (`3`) |
| Secure usage | `USAGE_PROTECTED` (`0x4000`) |
| Request tag | `com.xiaomi.sessionparams.faceunlockMode` |
| Tag value | `1` with preview, `2` without preview |

The capture session contains an `AImageReader` output for TA processing and,
optionally, the framework preview output converted from an AIDL `NativeHandle`:

```text
version = 12
numFds  = number of file descriptors
numInts = number of integer words
fds[]   = duplicated file descriptors
ints[]  = original NativeHandle integer payload
```

The duplicated fds are closed when `PreviewSurface` is dropped. A parked camera
retains the same preview target; a reused camera installs the new handle after
resuming the repeating request.

Secure frame extraction:

```text
AImage_getHardwareBuffer(image)
  -> AHardwareBuffer_getNativeHandle(buffer)
  -> native_handle_t.fd[0]
  -> unlock::process_frame_with_secure_fd(fd)
```

The TA receives only the buffer fd and metadata; userspace does not map or copy
protected pixels.

Normal teardown stops the repeating request, closes the capture session, frees
outputs and preview targets, deletes the image reader, closes the camera device,
and clears the busy flag. The failure path uses `park()` instead.

## Build

Requirements:

- Rust with Edition 2024 support (Rust 1.85 or newer)
- Android NDK r28 (or a compatible NDK with API 34 clang wrappers)
- `libclang` for the vendored `bindgen` build
- `cargo` available in `PATH` while the build script compiles its stub
- the `aarch64-linux-android` Rust target

```sh
rustup target add aarch64-linux-android

export ANDROID_NDK_ROOT="$HOME/android-ndk-r28"
export LIBCLANG_PATH="$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/lib"
export BINDGEN_EXTRA_CLANG_ARGS="--target=aarch64-linux-android34 \
  --sysroot=$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/sysroot \
  -I$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/include/c++/v1 \
  -I$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/include \
  -I$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/include/aarch64-linux-android \
  -D__ANDROID_API__=34"

cargo build --release --target aarch64-linux-android
```

Create `.cargo/config.toml` locally; the repository ignores the machine-specific
file and ships `.cargo/config.toml.example`:

```toml
[target.aarch64-linux-android]
linker = "/path/to/android-ndk-r28/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android34-clang"
```

Outputs:

```text
target/aarch64-linux-android/release/mifaced
target/aarch64-linux-android/release/ext_cmd
target/aarch64-linux-android/release/test_client
```

`mifaced` is the HAL service. The other two binaries are optional diagnostic
tools.

## Deployment

The stock firmware usually keeps the vendor HAL at `/odm/bin/hw/mifaced` on an
EROFS partition. A non-persistent deployment bind-mounts the new binary over it:

```sh
adb push target/aarch64-linux-android/release/mifaced /data/local/tmp/mifaced-rust
adb shell su -c 'chmod 755 /data/local/tmp/mifaced-rust'
adb shell su -c 'chcon u:object_r:hal_miface_default_exec:s0 /data/local/tmp/mifaced-rust'
adb shell su -c 'stop vendor.miface'
adb shell su -c 'umount /odm/bin/hw/mifaced 2>/dev/null'
adb shell su -c 'mount --bind /data/local/tmp/mifaced-rust /odm/bin/hw/mifaced'
adb shell su -c 'start vendor.miface'
```

The init service is `vendor.miface`. The binary must run with the SELinux label
and process context expected by that service. The bind mount and process state
are lost on reboot.

The device must already provide:

- the `seccammi` and `keymaster64` TA firmware;
- a working `libQSEEComAPI.so`;
- the vendor Camera2 NDK provider;
- permission for the face HAL domain to access camera, QSEECom, and firmware;
- the stock face HAL init service and its dependency ordering.

No TA image, firmware file, signing key, or vendor library is installed by this
repository.

## Diagnostics

Logcat tag: `oplus-miface`. Every record is prefixed with `hoshikv | `.

```sh
adb logcat -s oplus-miface
```

Useful messages from the OPlus layer:

```text
oplus-miface: hoshikv | enroll info=<raw> -> help=<mapped>
oplus-miface: hoshikv | camera parked
oplus-miface: hoshikv | camera reused secure=<bool> preview=<bool>
oplus-miface: hoshikv | camera is busy
```

`ext_cmd` initializes the TA, sets the active user, generates and revokes a
challenge, and prints features, enrollment count, and authenticator ID.
`test_client` connects to `IFace/default`, enumerates sensors and enrollments,
and logs all `ISessionCallback` events.

If `/data/local/tmp/camtest` exists, `mifaced` opens a secure camera once during
startup and logs the result before registering Binder services. This is a
bring-up hook; remove the marker to disable it.

`src/ta.rs` contains hexadecimal request/response logging at WARN level. It is
useful for TA ABI bring-up but noisy for production.

## Project layout

```text
.
├── .cargo/
│   └── config.toml.example
├── Cargo.toml
├── aidl/vendor/xiaomi/hardware/seccam/
│   ├── IMiSecCam.aidl
│   └── IMiSecCamCallback.aidl
├── src/
│   ├── bin/
│   │   ├── ext_cmd.rs
│   │   └── test_client.rs
│   ├── gen/
│   │   ├── android/hardware/biometrics/{common,face}/
│   │   ├── android/hardware/{common,keymaster}/
│   │   └── vendor/xiaomi/hardware/seccam/
│   ├── camera.rs
│   ├── lib.rs
│   ├── log.rs
│   ├── main.rs
│   ├── seccam.rs
│   ├── service.rs
│   ├── ta.rs
│   └── unlock.rs
└── vendor/binder_ndk_sys/
    ├── build.rs
    └── src/
```

`src/gen` contains the generated AIDL bindings. `vendor/binder_ndk_sys` is a
vendored Binder NDK wrapper with the required headers and symbol list.

## Constraints and limitations

- The implementation targets devices whose vendor stack exposes the
  `seccammi` TA, `libQSEEComAPI.so`, and the vendor Camera2 NDK provider.
- The TA ABI and protocol are reverse-engineered. Raw info codes observed during
  enrollment are not semantically decoded; unknown values use the generic OPlus
  help tip.
- The preview parking window is 30 seconds. A new enrollment after that window
  performs a cold camera open.
- Reuse requires the same secure mode and matching preview integer payload. A
  different surface geometry falls back to a fresh open.
- The HAT is returned as produced by the TA; this HAL does not verify its MAC.
- Secure preview depends on the framework and camera provider preserving the
  protected buffer across a failed enrollment. The park path keeps a producer
  alive but cannot repair a surface the framework has already destroyed.
- `detectInteraction` is not implemented.
- No TA image, firmware, signing key, or vendor library is included.

## Credits

The HAL structure and TA/camera plumbing are part of this repository; the
OPlus/ColorOS enrollment compatibility layer and the preview-retention fix are
integrated directly into the main tree.
