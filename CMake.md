All I know about CMake.

<br>
<br>

| Commnad | Description | Comment
|:--------|:------------|:------
| **`add_executable`**               | Should reference *all* source files required to produce this executable. | Can there be more than one?
| |
| **`add_library`**                  | Like `add_executable`, but generates a library instead
| |
| **`target_link_libraries`**        | Where (1) the first argument *must* be the project name and (2) libraries are specified without suffix, e.g. `.lib` on Windows, `.so` on Linux and `.a` on MacOS
| |
| **`target_include_directories`**   | Where paths are either absolute or relative the `CMakeLists.txt` file
| |
| **`set`**                          | Set any arbitrary key/value pair | Useful as options to nested CMake projects?
| |
| **`set_property`**                 | ... | What is a "property" and what is the difference?
| |
| **`find_package`**                 | ... | What is a "package"?
| |
| **`add_subdirectory`**             | Add a *subproject*, with it's own CMakeLists.txt file | How do variables work across projects?
| |
| [**`option`**](https://cmake.org/cmake/help/latest/command/option.html) | Provide end-user variable
| |
| [**`include`**](https://cmake.org/cmake/help/latest/command/include.html) | Copy/paste another CMakeLists.txt file into the calling one
| |
| [**`add_definitions`**](https://cmake.org/cmake/help/latest/command/add_definitions.html) | ... | What is a "definition"?

<br>
<br>

### Example 1 - Hello World

The Hello World of CMake.

<details><summary>TLDR</summary>

```bash
invoke-webrequest -outfile example1.zip https://github.com/alanjfs/alliknow/files/4870906/example1.zip
expand-archive ./example1.zip
cd example1/build
cmake -G Ninja ..
cmake --build .
hello_world
# Hello World
```

</details>

<table>
<tr>
  <th>main.cpp</th><th>CMakeLists.txt</th>
</tr>
<tr>
<td>

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World" << std::endl;
    return 0;
}



```

</td>
<td>

```cmake
# circa 2013+
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)

# Required
project(hello_world)

add_executable(hello_world
    main.cpp
)
```

</td>
</tr>
<tr></tr>
<tr>
<td colspan=2>

```bash
mkdir build
cd build
cmake -G Ninja ..
cmake --build .
hello_world
# Hello World
```

</td>
</tr>
</table>

<br>
<br>

### Example 2 - Subprojects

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
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
project (rootproject)

# Set some variables
set(CMAKE_BINARY_DIR ${CMAKE_SOURCE_DIR}/build)
set(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR})
set(LIBRARY_OUTPUT_PATH ${CMAKE_BINARY_DIR})
set(PROJECT_INCLUDE_DIR ${PROJECT_SOURCE_DIR}/include)

target_include_directories(rootproject PRIVATE
                           ${PROJECT_INCLUDE_DIR})
target_include_directories(rootproject PRIVATE
                           ${PROJECT_SOURCE_DIR})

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
