CodeHelp is an extension framework for Visual Studio 6, initally developed by @luthv.

It consists of a Core and Helper project as well as plugins.

Currently, there are the following plugins:

#### CHCoder
  * Autocomplete templates with Shift+Space
  * Use &lt;sel&gt;&lt;/&gt; to delimit the text that should be selected after the expansion

#### CHCodeComplexity
  * The panel displays maximum nesting level,
    [cyclomatic complexity](http://en.wikipedia.org/wiki/Cyclomatic_complexity), and
    [code flow complexity](http://dx.doi.org/10.1109/SCAM.2012.17)
  * The panel should update when switching between components, however Ctrl+M will force an update;
    useful after making some code changes to see if they reduce complexity greatly

#### CHTabMDI
  * When component windows are maximized they are displayed in a rudementary tab interface
  * Ctrl+1-9 will switch between the first 9 windows
  * Ctrl+Enter will maximize the current window

#### CHFullScreen
  * Shift+Enter will remove almost all the window chrome (similiar to zen mode in many other editors)

#### CHMouseWheel
  * Like the solution from Microsoft this plugin enables the mouse wheel in VS6, however this version
    allows the number of lines that are scrolled to be configured
