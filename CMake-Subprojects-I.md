### Subprojects I

Sometimes you encounter projects with projects within projects, like [Magnum](), and want to know how to build upon that with your own code.

> [Reference](http://techminded.net/blog/modular-c-projects-with-cmake.html)

<details><summary>TLDR</summary>

```bash
invoke-webrequest -outfile learncmake2.zip https://github.com/alanjfs/alliknow/files/4870875/learncmake2.zip
expand-archive ./learncmake2.zip
cd learncmake2/build
cmake -G Ninja ..
cmake --build .
../bin/project2
```

</details>

<table>
<tr>
<th>Structure</th><th>CMakeLists.txt</th>
</tr>

<tr>
<td>

```bash
project1/
    include
    src
    CmakeLists.txt
proejct2/
    include
    src
    CmakeLists.txt
....
include
CMakeLists.txt



```

</td>

<td>

```cmake
cmake_minimum_required(VERSION 3.0.0 FATAL_ERROR)
project(rootproject)

# Separate build stuff from useful stuff
set(CMAKE_BINARY_DIR ${CMAKE_SOURCE_DIR}/bin)
set(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR})
set(LIBRARY_OUTPUT_PATH ${CMAKE_BINARY_DIR})

add_subdirectory(project1)
add_subdirectory(project2)
```

</td>
</tr>
<tr>
  <th><b>project1/CMakeLists.txt</b></th>
  <th><b>project2/CMakeLists.txt</b></th>
</tr>
<tr>
<td>

```cmake
cmake_minimum_required(VERSION 3.0.0 FATAL_ERROR)
project(project1 CXX)

set(PROJECT1_VARIABLE "Accessible from project2")

add_library(project1
    ${PROJECT_SOURCE_DIR}/src/project1.cpp
)

target_include_directories(project1 PRIVATE
    ${PROJECT_SOURCE_DIR}/include
)



```

</td>
<td>

```cmake
cmake_minimum_required(VERSION 3.0.0 FATAL_ERROR)
project(project2 CXX)

add_executable(project2
    ${PROJECT_SOURCE_DIR}/src/main.cpp
)

target_include_directories(project2 PRIVATE
    ../project1/include
)

target_link_libraries(project2 PRIVATE
    project1
)
```

</td>
</tr>
<tr></tr>
<tr>
<td colspan="2">

```bash
mkdir build
cd build
cmake -G Ninja ..
cmake --build .
```

</td>
</tr>
</table>

Which would build the root project, along with any subproject(s).