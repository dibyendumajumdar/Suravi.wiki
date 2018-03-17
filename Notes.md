## Internal Notes

### To create submodules
```
git submodule add -b ravi-distro <url>
```

### Switching branches in a submodule
```
git config -f .gitmodules submodule.ravi-torch7.branch ravi-distro-aten
```

### Updating submodules
```
git submodule update --remote
```

### CMake

```
cmake -DCMAKE_INSTALL_PREFIX=/Software/ravi -G "Visual Studio 15 2017 Win64" -DLLVM_JIT=ON -DLLVM_DIR=/Software/llvm501r/lib/cmake/llvm ..
```
