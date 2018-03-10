## Internal Notes

### To create submodules
```
git submodule add -b ravi-distro <url>
```

### Switching branches in a submodule
```
git config -f .gitmodules submodule.ravi-torch7.branch ravi-distro-aten
```

### Updatng submodules
```
git submodule update --remote
```