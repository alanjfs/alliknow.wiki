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