
| Top: [[Installation]] |
| --------------------- |

It is recommended that you use [VS Code](https://code.visualstudio.com/) for your IDE.

## Recommended extensions
- [Black Formatter](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter)
- [Clang-Format](https://marketplace.visualstudio.com/items?itemName=xaver.clang-format)
- [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
- [GitLens](https://gitlens.amod.io/)
- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- [ROS](https://marketplace.visualstudio.com/items?itemName=ms-iot.vscode-ros)

## IntelliSense (code completion)

By default, code completion doesn't work well for C++ with ROS, especially with custom messages, and you will likely see many red squiggles. To fix this, first run `colcon build` again with an extra flag:

```
colcon build --symlink-install --cmake-args -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

The extra flag generates a `compile_commands.json` inside your `build` folder which can be used to configure IntelliSense.

Then, add the following line to `configurations` of `c_cpp_properties.json`, which should be located inside your `.vscode` folder.

```
"compileCommands": "~/arcturus/dev_ws/build/compile_commands.json"
```

Here is an example `c_cpp_properties.json`:

```
{
    "configurations": [
        {
            "browse": {
                "databaseFilename": "${default}",
                "limitSymbolsToIncludedHeaders": false
            },
            "name": "all_seaing_vehicle",
            "intelliSenseMode": "gcc-x64",
            "cStandard": "gnu11",
            "cppStandard": "c++14",
            "compileCommands": "~/arcturus/dev_ws/build/compile_commands.json"
        }
    ],
    "version": 4
}
```

## Docker Installation: Python Missing Imports
By default, when you open VSCode outside the docker container in your host machine, the Pylance VSCode extension will be unable to find the ROS packages since ROS is not installed in your host machine. To fix this, install the Dev Containers VSCode extension from Microsoft. To edit files using VSCode in a Docker container, click the right arrow next to `arcturus_docker` under Remote Explorer->Dev Containers. 


<img width="493" height="491" alt="Screenshot 2025-10-12 at 5 06 38 PM" src="https://github.com/user-attachments/assets/4e3150da-f4c0-47b7-926f-37ebe04e8533" />


After attaching to the Docker container, install the Python VSCode extension. You should now be able to fully use Python code completion features.



| Back: [Native Installation](Native-Installation) or [Docker Installation](Docker-Installation) | Top: [[Installation]] |
| :--------------------------------------------------------------------------------------------- | --------------------: |
