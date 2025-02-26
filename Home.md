Welcome to the pixnbt wiki!

# How to include
Due to how I wrote it, you'll need to add a few things to your `CMakeLists.txt`

```cmake
include_directories(
    "${PROJECT_SOURCE_DIR}/nbt"
    "${PROJECT_SOURCE_DIR}/"
)
```

```cmake
add_executable(
    "${PROJECT_SOURCE_DIR}/include/tags/tag.cpp
    "${PROJECT_SOURCE_DIR}/include/nbt.cpp
)
```