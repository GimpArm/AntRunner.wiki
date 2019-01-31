*netstandard2.0 project is recommended.*

Execute the AntRunner.exe with the argument `debug` then attach to the process with the Visual Studio debugger. The `debug` argument waits for each ant to finish before continuing so you have time to debug. You can also press **F5** while AntRunner.exe is running to toggle debug mode on and off.

## Setting up one click debugging for a .NET Standard project

1. Right click on your solution file and choose `Add -> Exising Project...`.
2. Navigate to the `AntRunner.exe` file and open it.
3. Right click the `AntRunner`in solution explorer and choose `Properties`.
4. Under `Arguments` enter `debug "C:\path\to\your\AwesomeAnt.dll"`. Save and close properties.
5. Right click the `AntRunner`in solution explorer and choose `Set as StartUp Project`.
6. Click `Start Debugging` and you will see your and is loaded with the debugger attached. There will also be a red `Debug`in the upper right corner.

## Setting up one click debugging for a .NET Framework project

1. Right click your project file and go to `Properties` and open the `Debug` tab.
2. Select `Start external program`.
3. Navigate to the `AntRunner.exe` file and open it.
4. Under `Command line arguments` enter `debug "C:\path\to\your\AwesomeAnt.dll"`.
5. Under `Workind directory` enter the path to the `AntRunner.exe`.
6. Save and close properties.
7. Click `Start Debugging` and you will see your and is loaded with the debugger attached. There will also be a red `Debug`in the upper right corner.