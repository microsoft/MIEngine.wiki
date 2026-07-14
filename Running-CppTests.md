# Running CppTests

The primary tests in this repository are the [CppTests](https://github.com/microsoft/MIEngine/tree/main/test/CppTests). These are xUnit tests that exercise the MIEngine and OpenDebugAD7 code by debugging a real process through GDB/lldb-mi. This document explains how to set up and run the tests.

## Where is the code?

Here are the test projects that make the CppTests work:
- [CppTests](https://github.com/microsoft/MIEngine/tree/main/test/CppTests) -- contains [native debuggee projects](https://github.com/microsoft/MIEngine/tree/main/test/CppTests/debuggees), the [test scripts](https://github.com/microsoft/MIEngine/tree/main/test/CppTests/Tests) and [test configurations](https://github.com/microsoft/MIEngine/tree/main/test/CppTests/TestConfigurations).
- [DebugAdapterRunner](https://github.com/microsoft/MIEngine/tree/main/test/DebugAdapterRunner) ([architecture](Architecture-of-DebugAdapterRunner)) -- a C# test framework for driving DAP-based debuggers.
- [Debugger Testing](https://github.com/microsoft/MIEngine/tree/main/test/DebuggerTesting) -- handles compiling, linking, and deploying test projects for specific platforms. Defines requests (commands), responses, and events. Built on top of the DebugAdapterRunner test library.

## How to run/debug the tests

### 1. Ensure a .NET 8 SDK is installed

The tests require a .NET 8 SDK. Verify it is installed by running:

```bash
dotnet --list-sdks
```

If no 8.x SDK is listed, install one from https://dotnet.microsoft.com/download/dotnet/8.0.

### 2. Install dependencies and add config.xml

#### Windows

1. Install MSYS2 (`winget install --id MSYS2.MSYS2 --silent` or the [installer](https://www.msys2.org/)).

1. From `C:\msys64\usr\bin\bash.exe -lc "..."` (or an `msys2_shell.cmd -mingw64` window), install the toolchain:
    ```bash
    pacman -Syu --noconfirm
    pacman -S --needed --noconfirm mingw-w64-x86_64-toolchain
    ```
    This provides `g++` and `gdb` under `C:\msys64\mingw64\bin`.

1. Copy [test\CppTests\TestConfigurations\config_msys_gdb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_msys_gdb.xml) to `test\CppTests\config.xml`, and edit it for your environment:
    - Update any CI-hardcoded paths (e.g., change `D:\a\_temp\msys64\mingw64\bin\…` to match your install, such as `C:\msys64\mingw64\bin\g++.exe` and `C:\msys64\mingw64\bin\gdb.exe`).
    - If you want to run the tests from a non-MSYS shell (such as Visual Studio or Visual Studio Code UI), uncomment and edit the `Environment` section to add the MSYS bin directories to the `Path`, based on your install directory.

#### macOS

1. Make sure you have the Xcode command-line tools installed (`xcode-select --install`).

1. Copy [test/CppTests/TestConfigurations/config_lldb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_lldb.xml) to `test/CppTests/config.xml` and verify the paths are correct.

#### Linux

1. Make sure you have g++ and gdb installed (example: `sudo apt-get install -y gdb g++`).

1. Allow the tests to attach to debuggees and (for tests that exercise core dumps) write cores to the working directory:
    ```bash
    echo 0    | sudo tee /proc/sys/kernel/yama/ptrace_scope
    echo core | sudo tee /proc/sys/kernel/core_pattern
    ```

1. Copy [test/CppTests/TestConfigurations/config_gdb.xml](https://github.com/microsoft/MIEngine/blob/main/test/CppTests/TestConfigurations/config_gdb.xml) to `test/CppTests/config.xml`.

### 3. Run the test

Building the `CppTests` project automatically builds and deploys the debug adapter to the test output directory. There is no need to run separate build or publish scripts -- just make your product code change, then run the tests.

> **Note on test dependencies:** Many tests have a `[DependsOnTest]` attribute indicating they require another test to run first (typically a compilation test). For example, `BreakpointBinding` depends on `CompileKitchenSinkForBreakpointTests`. When running individual tests, always run the dependent test first. When running all tests in a class, the test orderer handles this automatically.

#### From Visual Studio (Windows)

1. Open `src\MIDebugEngine-Unix.sln` (or `src\MIDebugEngine.sln`).
1. Use **Test Explorer** to run or debug individual tests.
    - The project references ensure that building CppTests automatically builds and deploys the debug adapter.

#### From Visual Studio Code

1. Install the [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension.
1. Open the repository root folder.
1. Use the **Testing** panel to discover and run tests from `test/CppTests`.
    - Building happens automatically when you run a test.

![Running a test in VS Code](images/VSCodeDebugTest.png)

#### From the Command Line

Run tests using `dotnet test` on the CppTests project:

```bash
# Run a specific test (use --filter)
dotnet test test/CppTests/CppTests.csproj --filter "FullyQualifiedName~CompileKitchenSinkForBreakpointTests"
dotnet test test/CppTests/CppTests.csproj --filter "FullyQualifiedName~BreakpointBinding"
```

Since the project references handle building and deploying, you do **not** need to build the solution separately -- `dotnet test` will build everything needed.

### 4. Optional: How to debug

Code for the test itself runs in the test worker process, which will be automatically debugged when you launch from Visual Studio or VS Code. However, the MIEngine/MICode/OpenDebugAD7 code runs in a separate **OpenDebugAD7** process, so you need to attach to it separately.

#### Manually attach (VS or VS Code)

1. Set a breakpoint in your test **after** the `CreateDebugAdapterRunner(settings)` line.
1. Run the test in the debugger -- when the breakpoint hits, the OpenDebugAD7 process will be running.
1. Use **Debug → Attach to Process** (VS) or the **Attach** launch configuration (VS Code) to attach a debugger to the `OpenDebugAD7` process.
1. Once attached, continue execution in both debugger sessions.

#### Automatically attach in Visual Studio

1. Install the [Microsoft Child Process Debugging Power Tool](https://marketplace.visualstudio.com/items?itemName=vsdbgplat.MicrosoftChildProcessDebuggingPowerTool2022) (or whatever version matches your version of Visual Studio).
1. Configure the **CppTests** project to enable mixed-mode debugging:
    - In Solution Explorer, go to 'Debug Adapter Protocol Tests\\CppTests'
    - Right-click and select **Properties**.
    - From the **Debug** tab, select **Open debug launch profiles UI**.
    - Change **Debug engines** to **Managed (automatic) with native** (exact wording may vary by VS version).
1. Open **Debug → Other Debug Targets → Child Process Debugging Settings…** and configure as follows:
    - Check **Enable child process debugging**.
    - Set **\<All other processes\>** to **Do not debug**.
    - Add a new row for `OpenDebugAD7.exe` with action **Attach Debugger** and **Debugger Type** of **Managed (.NET Core, .NET 5+)**.
    - Save the options

### Common Failures
- AttachTests failing
    - Take a look at [Troubleshoot attaching to processes using GDB](Troubleshoot-attaching-to-processes-using-GDB)
