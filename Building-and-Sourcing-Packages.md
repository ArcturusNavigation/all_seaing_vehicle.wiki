## Building Packages Using Colcon

Install [colcon](https://colcon.readthedocs.io/en/released/) using:

```
sudo apt install -y python3-colcon-common-extensions
```

Build `dev_ws` by running:

```
cd ~/arcturus/dev_ws
colcon build --symlink-install
```

And build `vrx_ws` by running:

```
cd ~/arcturus/vrx_ws
colcon build --merge-install
```

**Note:** One main reason we separated `dev_ws` and `vrx_ws` is because `vrx` needs to be built using the `--merge-install` flag. This means every time we modify something, we need to re-build the packages, which can take a long time! Luckily, `dev_ws` can be built using the `--symlink-install` flag, which tells colcon to use [symbolic links](https://en.wikipedia.org/wiki/Symbolic_link) rather than copying all the files when possible. This means changes to existing Python files will be automatically reflected *without* re-building all packages, which can be a huge time saver! C++ files will still need to be built, due to its nature of being a compiled language.

## Sourcing the Setup File

To use 