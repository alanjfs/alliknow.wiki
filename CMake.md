All I know about CMake.

<br>

| Reference | Description
|------:|:-----
| [Quickbits CMake](https://www.youtube.com/channel/UCZWlddYGo0thjvXC2AGkpcQ) | The basics
| [More Modern CMake](https://www.youtube.com/watch?v=y7ndUhdQuU8) | Advanced
| [Magnum](https://github.com/mosra/magnum) | Advanced example

<br>

| Jargon | Definition
|-------:|:----------
| **`CMakeLists.txt`** | The `setup.py` of CMake
| | 
| **`target`** | The final output from a build
| | 
| **`library`** | Target is a `.lib/so/a`
| | 
| **`executable`** | Target is a `.exe`
| | 
| **`variable`** | Arbitrary key/value pair, like any programming language
| | 
| **`option`** | User-editable variable
| | 
| **`definition`** | ...
| | 
| **`package`** | ...
| | 
| **`property`** | ...
| | 
| **`subdirectory`** | Nested CMakeLists.txt file

<br>
<br>

| Command | Description | Comment
|--------:|:------------|:------
| **`add_executable()`**               | Should reference *all* source files required to produce this executable. | Can there be more than one?
| |
| **`add_library()`**                  | Like `add_executable`, but generates a library instead
| |
| **`target_link_libraries()`**        | Where (1) the first argument *must* be the project name and (2) libraries are specified without suffix, e.g. `.lib` on Windows, `.so` on Linux and `.a` on MacOS
| |
| **`target_include_directories()`**   | Where paths are either absolute or relative the `CMakeLists.txt` file
| |
| **`set()`**                          | Set any arbitrary key/value pair | Useful as options to nested CMake projects?
| |
| **`set_property()`**                 | ... | What is a "property" and what is the difference?
| |
| **`find_package()`**                 | ... | What is a "package"?
| |
| **`add_subdirectory()`**             | Add a *subproject*, with it's own CMakeLists.txt file | How do variables work across projects?
| |
| [**`option()`**](https://cmake.org/cmake/help/latest/command/option.html) | Provide end-user variable
| |
| [**`include()`**](https://cmake.org/cmake/help/latest/command/include.html) | Copy/paste another CMakeLists.txt file into the calling one
| |
| [**`add_definitions()`**](https://cmake.org/cmake/help/latest/command/add_definitions.html) | ... | What is a "definition"?
