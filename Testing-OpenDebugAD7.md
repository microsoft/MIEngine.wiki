# OpenDebugAD7 Testing

Testing OpenDebugAD7 uses the following test projects:
- [Debugger Testing](https://github.com/microsoft/MIEngine/tree/main/test/DebuggerTesting)
- [CppTests](https://github.com/microsoft/MIEngine/tree/main/test/CppTests)

## Debugger Testing

This project handles compiling, linking, and deploying test projects for specific platforms.

It also defines actual requests (commands), responses, and events. It is built on top of the [DebugAdapterRunner](Architecture-of-DebugAdapterRunner.md) test library. 

## CppTests

CppTests contains [native debuggee projects](https://github.com/microsoft/MIEngine/tree/main/test/CppTests/debuggees), the [test scripts](https://github.com/microsoft/MIEngine/tree/main/test/CppTests/Tests) and [test configurations](https://github.com/microsoft/MIEngine/tree/main/test/CppTests/TestConfigurations).

CppTests will run the tests using the configuration (`config.xml`) which is placed right next to `CppTests.dll`. Then it will run the test scripts.

## Setup Tests

Make sure you have built the solution. See [Building MIEngine for VSCode](Building-MIEngine-for-VSCode.md).

Note: You will want to publish at `<MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/extension/debugAdapters` for the tests to discover `OpenDebugAD7`

### Windows
On Windows, the test debuggees need a real `g++` and `gdb`. The supported toolchain — and the one CI uses — is **MSYS2 + MinGW64**. Cygwin is **not** supported (the test config expects MSYS2-style paths and binaries).

1. Install MSYS2 (`winget install --id MSYS2.MSYS2 --silent` or the [installer](https://www.msys2.org/)).

1. From `C:\msys64\usr\bin\bash.exe -lc "..."` (or an `msys2_shell.cmd -mingw64` window), install the toolchain:
    ```bash
    pacman -Syu --noconfirm
    pacman -S --needed --noconfirm mingw-w64-x86_64-toolchain
    ```
    This provides `g++` and `gdb` under `C:\msys64\mingw64\bin`.

1. Put `C:\msys64\mingw64\bin;C:\msys64\usr\bin` on `PATH` (or run `dotnet test` from the MinGW64 shell).

1. Use [config_msys_gdb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_msys_gdb.xml) as a template for your `config.xml`. ⚠️ The shipped file has CI-hardcoded paths (`D:\a\_temp\msys64\mingw64\bin\…`) — edit them to match your install (e.g. `C:\msys64\mingw64\bin\g++.exe` and `C:\msys64\mingw64\bin\gdb.exe`).

1. Place `config.xml` at `<MIEngine_Root>\bin\DebugAdapterProtocolTests\Debug\CppTests\config.xml`.

1. Run `dotnet test <MIEngine_Root>\bin\DebugAdapterProtocolTests\Debug\CppTests\CppTests.dll`.

### macOS
1. Make sure you have the xcode tools installed.

1. You will want to use [config_lldb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_lldb.xml) as a template for your `config.xml`.

1. You will want to create `config.xml` at `<MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests`.

1. Then you should be able to run `dotnet test <MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests/CppTests.dll`

### Linux
1. Make sure you have g++ and gdb installed (`sudo apt-get install -y gdb g++`).

1. Allow the tests to attach to debuggees and (for tests that exercise core dumps) write cores to the working directory:
    ```bash
    echo 0    | sudo tee /proc/sys/kernel/yama/ptrace_scope
    echo core | sudo tee /proc/sys/kernel/core_pattern
    ```

1. You will want to use [config_gdb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_gdb.xml) as a template for your `config.xml`.

1. You will want to create `config.xml` at `<MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests`.

1. Then you should be able to run `dotnet test <MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests/CppTests.dll`

## Common Failures
- AttachTests failing
    - Take a look at [Troubleshoot attaching to processes using GDB](Troubleshoot-attaching-to-processes-using-GDB)