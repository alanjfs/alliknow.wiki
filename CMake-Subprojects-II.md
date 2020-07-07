### Subprojects II

In [[CMake Subprojects I]] you may have noticed we referenced the `include/` directory from `project2` in `project1` with a *relative path*.

```cmake
target_include_directories(project2 PRIVATE
    ../project1/include
)
```

That creates an unnecessary coupling between the two projects, requiring them to both be in a pre-determined hierarchy. Which isn't always the case, when for example projects aren't developed together or share a single Git repository.

> So how can projects share an `include/` with another project?