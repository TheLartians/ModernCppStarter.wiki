# Troubleshooting

Some help to frequent problems that may arise.

## How to create a header-only library

The library type has to be changed to an interface library and all operations on the library must have `INTERFACE` scope.
See [here](https://github.com/TheLartians/StaticTypeInfo/blob/master/CMakeLists.txt) for an example.

## I cannot see headers of my header-only library in the IDE

Then you might want to create an extra target only for the headers.

```cmake
add_library(MyLibraryHeaders EXCLUDE_FROM_ALL ${headers})
set_target_properties(MyLibraryHeaders PROPERTIES LINKER_LANGUAGE CXX)
``` 

## The install test fails because of missing dependencies

Always pass all dependencies to [PackageProject.cmake](https://github.com/TheLartians/PackageProject.cmake) so CMake will look for them when adding the library.
See [here](https://github.com/TheLartians/IndexSet/blob/cfa10aa4f31eb2fc3e8fc4732eb2fa3494f00f61/CMakeLists.txt#L69) for an example.

## My test coverage is not accurate

For template heavy libraries the default settings of codecov might not not work accurately.
In that case it can make sense to manually collect the coverage data.
Note that the versions of gcc and gcov must be compatible.
See [here](https://github.com/TheLartians/Revisited/blob/master/.github/workflows/ubuntu.yml) for an example workflow.