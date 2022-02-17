# Installation
In this section we will go through installing compilers and several chosen IDE.

## Compiler
[Compiler](https://www.britannica.com/technology/compiler) translates (compiles) source code written in a high-level language (e.g., C++) into a set of machine-language instructions that can be understood by a digital computer’s CPU. Compilers are very large programs, with error-checking and other abilities. Only high-level-languages requires a compiler. i.e. C++, C, Java and etc. Languages such as HTML, CSS, Python and JavaScript will not require a compiler.

### Windows
#### C++
**Installing**
1. Install [MSYS2](https://github.com/msys2/msys2-installer/releases/download/2022-01-28/msys2-x86_64-20220128.exe)
2. Run the installer and download to your desired *Installation Folder*. Run MSYS2.
3. After the terminal has opened, enter the following command. Press "Y" to proceed in the installation, right after the installation is done quit the terminal.
> pacman -Syu
4. Open MSYS2 from the Start menu. Then, update all packages by entering the command below. Press "Y" to proceed in updating.
> pacman - Su 
5. Now that MSYS2 is ready, you can install some compiler. Enter the following command. Press "Y" to proceed in the installation.
> pacman -S mingw-w64-x86_64-gcc
6. Then, we need to install the debugger. Enter the following command. Press "Y" to proceed in the installation.
> pacman -S mingw-w64-x86_64-gdb
7. Run the following commands to ensure your installations had completed. If the terminal writes back the version of your compiler then it is completed.
> gcc --version <br>
> g++ --version <br>
> gdb --version

**Setting Path Variable** <br>
Now we've installed the compilers, but your device haven't recognized it yet.
This can be seen by running these command in your Windows' command prompt [Window Key + R, execute "cmd"]. 
> gcc --version <br>
> g++ --version <br>
> gdb --version <br>

To fix this issue we need to set the path variable in your device.
1. Open your folder. This PC -> Device [Acer(C:) for me] -> msys64 -> mingw64 -> bin
2. Move your pointer to the arrow upside down next to the reload icon and right click. Copy the path. E.g. (C:\msys64\mingw64\bin)
3. From the Start button, search for "Edit environment variables for your account" and click.
4. Find PATH or Path then right click.
5. Click "New" then paste your copied path. Press Ok. 
6. Recheck if your device recognize the compilers by the following commands. If the terminal writes back the version of your compiler then you're good to go!
> gcc --version <br>
> g++ --version <br>
> gdb --version <br>

If some of these steps are confusing for you, here's a [video](https://www.youtube.com/watch?v=0HD0pqVtsmw) as reference. 
Feel free to contact any of the High Committee for help!

#### Java
Coming soon...

### MacOS
Coming soon...

## Integrated Development Environment (IDE)
An [integrated-development-environment](https://www.redhat.com/en/topics/middleware/what-is-ide) (IDE) is software for building applications that combines common developer tools into a single graphical user interface (GUI). 
### Visual Studio Code
**Recommended Languages: HTML, CSS, JavaScript, C++, Python**
#### Installing
1. Install [Visual Studio Code](https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user)
2. After fully installing the IDE, run it.
3. Go to Extension (Ctrl + Shift + X) then, install CodeRunner. Restart the IDE.
4. You're good to go!
#### Setting Up
Adjustment is required to utilize C++
1. Go to Extension (Ctrl + Shift + X)
2. Install C/C++ Extension and restart the IDE.
3. Now, hover over top-left "Run" button and click "Open Configuration"
4. A new tab named "launch.json" will appear. Copy and paste the following script.
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            "program": "enter program name, for example ${workspaceFolder}/a.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/path/to/gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```
4. Restart your IDE and start coding!

If some of these steps are confusing for you, here's a [video](https://www.youtube.com/watch?v=0HD0pqVtsmw) as reference. 
Feel free to contact any of the High Committee for help!
### CodeBlocks
**Recommended Languages: C++** <br>
Coming soon...
### IntelliJ
**Recommended Languages: Java** <br>
Coming soon...