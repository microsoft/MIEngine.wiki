Let's dig into how OpenDebugAD7 works. To start, here is an architectural diagram for how the OpenDebugAD7 process works with MIEngine.

![Architecture diagram](images/opendebugad7-architecture.png)

The **Client** is expected to communicate to OpenDebugAD7 with the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/).
Current clients we support are [VS Code](https://code.visualstudio.com/) and [Visual Studio 2019](https://visualstudio.microsoft.com/) using the [VSDebugAdapterHost](https://github.com/Microsoft/VSDebugAdapterHost).

> **_NOTE:_** Visual Studio 2022 is not supported.

OpenDebugAD7 will convert the Debug Adapter Protocol (DAP) messages to AD7 interfaces MIEngine understands. 
MIEngine will also use the [DebugEngineHost](How-Microsoft.DebugEngineHost-works) for services it may need. 

Continue to [MIEngine's Architecture guide](Architecture-of-the-MIEngine) to see how it integrates with GDB/LLDB.