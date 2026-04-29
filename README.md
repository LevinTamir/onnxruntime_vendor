# onnxruntime_vendor

ROS 2 vendor package for [Microsoft ONNX Runtime](https://github.com/microsoft/onnxruntime).

Downloads the official prebuilt Linux x64 CPU tarball at build time via CMake `FetchContent` and exposes `onnxruntime::onnxruntime` as an imported CMake target. Consumed by ROS 2 packages that need ONNX inference at runtime (e.g. RL policy controllers).

Pinned ONNX Runtime version: **1.25.0**.

## Usage

In your `package.xml`:

```xml
<depend>onnxruntime_vendor</depend>
```

In your `CMakeLists.txt`:

```cmake
find_package(onnxruntime_vendor REQUIRED)
target_link_libraries(your_target PRIVATE onnxruntime::onnxruntime)
```

## Bumping the ONNX Runtime version

Update `ORT_VERSION` in `CMakeLists.txt` and rebuild. The download URL is derived from the version number.

## License

MIT (this wrapper). ONNX Runtime itself is MIT-licensed by Microsoft.
