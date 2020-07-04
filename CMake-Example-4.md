CMake as a package manager?

Whenever you install a software project - e.g. PhysX, Boost or Qt - the project distributes a `FindPhysX.cmake` file called a "package". This file is included in your project to either append include and library directories, or build instructions in case it is being built in conjunction with your project.

```cmake
find_package(PhysX 4.1 REQUIRED)
# ...
target_link_libraries(... PhysX::PhysX ...)
```

Which means you end up with a series of packages on disk along with their `.cmake` files like this.

```
/my/packages/
  PhysX/
    4.1/
      bin/
      include/
      FindPhysX.cmake
  Qt/
    5.11/
      bin/
      include/
      FindQt.cmake  
```

<br>

### `.cmake` Anatomy

- [Source](https://youtu.be/rLopVhns4Zs?t=1626)

```cmake
find_path(Foo_INCLUDE_DIR foo.h)
find_library(Foo_LIBRARY foo)
mark_as_advanced(Foo_INCLUDE_DIR Foo_LIBRARY) # So that they don't appear in the "cache editor"?

include(FindPackageHandleStandardArgs) # ?
find_package_handle_standard_args(Foo
  REQUIRED_VARS Foo_LIBRARY Foo_INCLUDE_DIR
)

if (Foo_FOUND AND NOT TARGE Foo:Foo)
  add_library(Foo::Foo UNKNOWN IMPORTED)
  set_target_properties(Foo::Foo PROPERTIES
    IMPORTED_LINK_INTERFACE_LANGUAGES "CXX"
    IMPORTED_LOCATION "${Foo_LIBRARY}"
    INTERFACE_INCLUDE_DIRECTORIES "${Foo_INCLUDE_DIR}"
  )
endif()
```

<br>

### When To Use `find_package()`?

Use `find_package()` for *third-party* libraries ~~that are not built with CMake~~ that do not want clients to use CMake. (Consider it a bug)

<br>

### A Better Way

> WIP

```cmake
find_package(Bar 2.0 REQUIRED)
add_library(Foo ...)
target_link_libraries(Foo PRIVATE Bar::Bar)

install(TARGETS Foo EXPORT FooTargets
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib
  RUNTIME DESTINATION bin
  INCLUDES DESTINATION include
)

install(EXPORT FooTargets
  FILE FooTargets.cmake
  NAMESPACE Foo::
  DESTINATION lib/cmake/Foot
)
```