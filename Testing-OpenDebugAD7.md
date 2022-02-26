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

Note: You will want to publish at `<MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/extension/debugAdapter` for the tests to discover `OpenDebugAD7`

### Windows
Windows is a bit complicated since you will either need to obtain Cygwin, MinGW or MSYS. 

1. Ensure you have installed the C++ toolchain and GDB and include where their path is to your environment `PATH`.

1. You will want to use [config_msys_gdb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_msys_gdb.xml) as a template for your `config.xml`.

1. You will want to create `config.xml` at `<MIEngine_Root>\bin\DebugAdapterProtocolTests\Debug\CppTests`.

1. Then you should be able to run `dotnet test <MIEngine_Root>\bin\DebugAdapterProtocolTests\Debug\CppTests\CppTests.dll`

### macOS
1. Make sure you have the xcode tools installed.

1. You will want to use [config_lldb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_lldb.xml) as a template for your `config.xml`.

1. You will want to create `config.xml` at `<MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests`.

1. Then you should be able to run `dotnet test <MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests/CppTests.dll`

### Linux
1. Make sure you have g++ and gdb installed.

1. You will want to use [config_gdb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_gdb.xml) as a template for your `config_gdb.xml.

1. You will want to create `config.xml` at `<MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests`.

1. Then you should be able to run `dotnet test <MIEngine_Root>/bin/DebugAdapterProtocolTests/Debug/CppTests/CppTests.dll`

## Common Failures
- AttachTests failing
    - Take a look at [Troubleshoot attaching to processes using GDB](Troubleshoot-attaching-to-processes-using-GDB)