### Build steps

1. Start a new copy of VB6, then register `CHCore\Interfaces\CHLib.tlb` and `CHCore\WinAPIForVB.tlb` by using "Browse" to browse to the two files&mdash;alternatively, you can use `%WinDir%\regtlib.exe`. This will register these type libraries in the system.
2. If it exists, delete `Connect.DCA` file in `CHCore` folder. It's a cache of sorts and might interfere with your compilation.
3. Generally, check for any missing references before you compile. In particular, `CodeHelp Global Object` will probably be missing because the GUID changed.
4. Compile `CHGlobal.vbp` to `CHCore\bin`.
5. Go to Project &rarr; Properties &rarr; Component and select Binary Compatibility. (This insures that after recompiling after having changed pieces of code everything works smoothly).
6. Compile `CHCore.vbp` to `CHCore\bin`. Repeat step #5.
7. For each of the plugins&mdash;except BlankTemplate&mdash;repeat the process above (steps 3,4, and 5) but with one significant change: Compile to `CHCore\bin\plugins`. The framework expects plugins in that directory.

If everything was done correctly, the Add-in should be available in VB6's Add-in Manager.