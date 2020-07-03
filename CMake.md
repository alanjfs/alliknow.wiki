All I know about CMake.

<br>
<br>

| Commnad | Description | Comment
|:--------|:------------|:------
| |
| **`add_executable`**               | Should reference *all* source files required to produce this executable. | Can there be more than one?
| |
| **`add_library`**                  | Like `add_executable`, but generates a library instead
| |
| **`target_link_libraries`**        | Where (1) the first argument *must* be the project name and (2) libraries are specified without suffix, e.g. `.lib` on Windows, `.so` on Linux and `.a` on MacOS
| |
| **`target_include_directories`**   | Where paths are either absolute or relative the `CMakeLists.txt` file
| |
| **`set`**                          | Set any arbitrary key/value pair | Useful as options to nested CMake projects?

<br>
<br>

### Example 1 - Hello World

The Hello World of CMake.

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
# 3.1 dates back to when Visual Studio 2015 was released
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)

# Required
project(hello_world)

add_executable(hello_world PRIVATE
    main.cpp
)
```

</td>
</tr>
</table>

<br>
<br>

### Example 2 - Subprojects

Sometimes you encounter projects with projects within projects, like [Magnum](), and want to know how to build upon that with your own code.

> ...