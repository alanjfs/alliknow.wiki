All I know about CMake.

<br>

| Quick Facts
|:-----
| CMake 3.0.0+ is "modern CMake" which replaces variables for "targets"
| The only datatype in CMake is `string`
| Forget `add_compile_options`, `include_directories`, `link_directories`, `link_libraries`

<br>

These are the only commands you need.

| Command-line | Description
|:-------------|:----------
| `cmake .. -GNinja`              | Generates a build configuration
| | 
| `cmake --build .`                | Calls `ninja` for you
| | 
| `cmake --build . --target install` | Is not what you think, it's [CMake Jargon](https://cmake.org/cmake/help/v3.7/command/install.html)

> `cmake -G Ninja`, with an additional space, works with CMake 3.13+. That is, a too-new version, VS2017 ships with 3.12

<br>
<br>

### Reference

| Reference | Description
|------:|:-----
| [Quickbits CMake](https://www.youtube.com/channel/UCZWlddYGo0thjvXC2AGkpcQ) | The basics
| [More Modern CMake](https://www.youtube.com/watch?v=y7ndUhdQuU8) | Advanced
| [Effective CMake](https://www.youtube.com/watch?v=rLopVhns4Zs&feature=youtu.be) | Advanced
| [Magnum](https://github.com/mosra/magnum) | Advanced example
| [Ramblings](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/) | An opinionated view on "modern CMake"

<br>
<br>

### Jargon

| Jargon | Definition
|-------:|:----------
| **`directory`** | May contain a `CMakeLists.txt`
| |
| **`script`** | Any file with `.cmake` suffix
| |
| **`module`** | `.cmake` files on `CMAKE_MODULE_PATH`, similar to `PYTHONPATH`
| |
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
| | 
| **`${}`** | Variable expansion, for variables created with `set()`. Expanded immediately.
| | 
| **`$<>`** | Generator expression, not evaluated until build system is generated
| | 
| **`non-INTERFACE`** | "Build requirement of target"
| |
| **`INTERFACE`** | "Usage requirement of target" i.e. requirements for anything *linking against this target*

<br>
<br>

### Commands

| Command | Description | Comment
|--------:|:------------|:------
| **`command_name`** | Scripting commands change the state of the command processor<br>  - `set()` variables<br>  - Change behavior of other commands<br>Project commands<br>  - Create build targets<br>  - Modify build targets<br>Command invocations are not expressions (?)
| | 
| **`add_executable()`**               | Should reference *all* source files required to produce this executable. | Can there be more than one?
| |
| **`add_library()`**                  | Like `add_executable`, but generates a library instead
| |
| **`target_link_libraries()`**        | Where (1) the first argument *must* be the project name and (2) libraries are specified without suffix, e.g. `.lib` on Windows, `.so` on Linux and `.a` on MacOS
| |
| **`target_include_directories()`**   | Where paths are either absolute or relative the `CMakeLists.txt` file
| |
| **`set()`**                          | - Key/value pair<br>- Expand with `${}`<br>- Lists are `;`-separated strings<br>- CMake variables are not environment variables (unlike Makefile)<br>- Unset variables expands to an empty string | Useful as options to nested CMake projects?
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
| |
| **`function()`** | Encapsulate a series of commands in another command (like any programming language)
| |
| **`macro()`** | Same as function, except it doesn't have any scope. Text-replacement.
| |
| **`message()`** | Print something to the terminal
| |
| **`find_library()`** | Given a name, e.g. `Box2D`, find a `.lib` file matching it. Or `.bc` for Emscripten. And store it in the variable given.
| | 
| **`find_path()`** | Given a series of `NAMES`, find 1 absolute path whereof the pattern is a child, e.g. `Box2D/Box2D.h`

<br>

### Short Examples

```cmake
#
# find_library()
#
# Given `/some/dir/Box2D.lib`..
find_library(MY_VARIABLE NAMES Box2D)
# ..stores `/some/dir/Box2D.lib` in `MY_VARIABLE`

#
# find_path()
#
# Given `/some/dir/Box2D/Box2D.h`..
find_path(MY_VARIABLE NAMES Box2D/Box2D.h)
# ..stores `/some/dir` in `MY_VARIABLE`
# ..if found, else `-NOTFOUND`

#
# message()
#
message(DEPRECATION
  "Something has been deprecated!"
)

#
# function()
#
function(my_command input output)
  # ...
  set(${output} ... PARENT_SCOPE)
endfunction()
my_command(foo bar)

#
# macro()
#
macro(my_command input output)
  # ...
endmacro()
my_command(foo bar)

#
# $<>
#
target_compile_definitions(foo PRIVATE
  "VERBOSITY=$<IF:$<CONFIG:Debug>,30,10>"

#
# target_compile_features()
#
target_compile_features(Foo
  PUBLIC
    cxx_strong_enums
  PRIVATE
    cxx_lambdas
    cxx_range_for
)

#
# find_package
#
find_package(Foo 2.0 REQUIRED)
# ...
target_link_libraries(... Foo::Foo ...)  # Always use namespace::-syntax
```
