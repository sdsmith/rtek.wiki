Welcome to the rtek wiki!

Build commands I use:
```
cmake -S. -B./build -G"Unix Makefiles" -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DFETCHCONTENT_SOURCE_DIR_SDSLIB="C:/Users/stewa/source/repos/sdslib-cpp" -DRK_OGL_DEBUG=ON -DCMAKE_CXX_COMPILER=cl -DRTEK_BUILD_TESTS=ON

cmake -S. -B./build -G"Unix Makefiles" -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DFETCHCONTENT_SOURCE_DIR_SDSLIB="C:/Users/stewa/source/repos/sdslib-cpp" -DRK_OGL_DEBUG=ON -DCMAKE_CXX_COMPILER=cl -DRTEK_PRINT_CMAKE_INIT_VARS=ON
```