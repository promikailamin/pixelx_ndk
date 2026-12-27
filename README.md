# PixelX NDK

A plugin for [PixelX](https://github.com/promikailamin/pixelx) that lets projects build C and C++
(`jni/`) on the phone. It has no screen and no code: it is the compiler.

- Android 9 or newer, arm64.
- Signed with the same key as PixelX. Add the repository secrets `PIXELX_KEYSTORE_BASE64` and
  `PIXELX_KEYSTORE_PASSWORD`, then run the workflow.
- `jniLibs/`: clang, lld and llvm-objcopy, renamed to `lib*.so` so Android installs them as
  runnable files. `assets/toolchain.zip`: headers and the libraries to link with.
- `tools/prepare.py` downloads a pinned build and checks its SHA-256. Binaries are not in git.

The toolchain is [lzhiyong/termux-ndk](https://github.com/lzhiyong/termux-ndk) r30, a community
build of LLVM; its licence notices are in the APK (`assets/NOTICE`).
