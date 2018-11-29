# Getting the code

This project uses submodules:
https://github.com/Unity-Technologies/vscode-mono-debug
https://github.com/Unity-Technologies/MonoDevelop.Debugger.Soft.Unity

The branches used are for both submodules "usedForVSCodeRelease".

To pull the core including the submodules
```bash
git clone --recurse-submodules https://github.com/Unity-Technologies/vscode-unity-debug
```

# Building

## Prequisite
- [CSharp runtime environment](https://dotnet.microsoft.com/download)
- [Node.js and npm](https://nodejs.org/en/)

## CSharp debugger
Do either of the following:
1. Open the solution in a code editor such as Visual Studio, Rider, etc.
   * Then build from the code editor.
2. Build the sln project using msbuild or a similar csharp compiler.

## VSCode extension
```bash
cd vscode-unity-debug
npm install
npm install -g vsce
npm install -g typescript
vsce package
```
Notice that while packaging the vsix, it is using a Makefile calling @echo which may not work on the specific platform. Modify this locally when building, this could potentially also just be removed as it does nothing more than printing to the console.

# Inceptious Debugging

## CSharp
When the debugger is attached to Unity a process named UnityDebug.exe, or similar, is started.
Attach the debugger to this process to step through the C# parts of the debugger.

### Tip
To pause the process until a debugger has been attached, use this piece of code: 
```csharp
while (!Debugger.IsAttached)
{
    Thread.Sleep(100);
}
```

## TypeScript
1. Open the vscode-unity-debug using VSCode
2. Press F5 or start debugging. (This will open a new window in Extension Development Host mode)
3. Breakpoints can be set in both the generated javascript code. In addition to the original typescript. The reason for this working is that typescript are creating mapping files 
