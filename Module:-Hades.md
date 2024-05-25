Members accessible from the ModUtil.Hades table. *In ModUtil 3, anything with a name that contains 'Menu' has been removed, and the PrintStack config has been moved to ModUtil.Config.Hades*

This module has not been refactored, the explicit functions in this module are generally made obsolete by capabilities from other mods

<table><tr><td>
	<a id="user-content-data-printstackheight" href="#data-printstackheight" aria-hidden="true">PrintStackHeight</a>
</td><td>
	+Int
</td><td>
	Number of lines of text visible the next time a fresh print stack is created
</td></tr><tr><td>
	<a id="user-content-data-printstackcapacity" href="#data-printstackcapacity" aria-hidden="true">PrintStackCapacity</a>
</td><td>
	+Int
</td><td>
	Number of lines of text stored in the buffer of the next fresh print stack created
</td></tr><tr><td>
	<a id="user-content-data-triggers" href="#data-triggers" aria-hidden="true">Triggers</a>
</td><td>
	*table
</td><td>
	Triggers refer to these tables instead of being purely anonymous, for example: "ModUtil.Hades.Triggers.OnHit.Combat.1.Call" is a path you could wrap.
</td></tr></table><table><tr><td>
	<a id="user-content-func-closemenu" href="#func-closemenu" aria-hidden="true">CloseMenu</a>
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Safely closes a Menu without breaking input or other menus and calls the closeFunc.
</td></tr><tr><td>
	<a id="user-content-func-openmenu" href="#func-openmenu" aria-hidden="true">OpenMenu</a>
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->())
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	
</td><td colspan="2">
	Begins setup for opening a Menu of a unique group name, closeFunc is called after the menu is closed and after a room transition (which closes all menus forcibly)
</td></tr><tr><td>
	<a id="user-content-func-dimmenu" href="#func-dimmenu" aria-hidden="true">DimMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Adds a dim layer behind the screen, must be run before other elements so it is drawn behind them.
</td></tr><tr><td>
	<a id="user-content-func-undimmenu" href="#func-undimmenu" aria-hidden="true">UndimMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Makes the dim added by DimMenu completely transparent (to keep the layer order the same)
</td></tr><tr><td>
	<a id="user-content-func-postopenmenu" href="#func-postopenmenu" aria-hidden="true">PostOpenMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	
</td><td colspan="2">
	Ends setup for opening a ModUtil Menu, run after you have attached all the components you want to the menu.
</td></tr><tr><td>
	<a id="user-content-func-getmenuscreen" href="#func-getmenuscreen" aria-hidden="true">GetMenuScreen</a>
</td><td>
	<code>group</code>(string)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	
</td><td colspan="2">
	Returns the screen associated with the group (if it was created using this module)
</td></tr><tr><td>
	<a id="user-content-func-printdisplay" href="#func-printdisplay" aria-hidden="true">PrintDisplay</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Prints text to the top of the screen. (Can only display one at a time)
</td></tr><tr><td>
	<a id="user-content-func-printoverhead" href="#func-printoverhead" aria-hidden="true">PrintOverhead</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>dest</code>(Obstacle)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Prints text above dest (defaults to the player). (Can only display one at a time)
</td></tr><tr><td>
	<a id="user-content-func-printstack" href="#func-printstack" aria-hidden="true">PrintStack</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|+Int), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Prints text to a list visible on a panel at the base of the screen. (Displays multiple prints at once)
</td></tr><tr><td>
	<a id="user-content-func-printstackchunks" href="#func-printstackchunks" aria-hidden="true">PrintStackChunks</a>
</td><td>
	<code>text</code>, <code>linespan</code>(nil|+Int), <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|+Int), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Prints block/paragraph text to a list visible on a panel at the base of the screen. (Displays multiple prints at onc
</td></tr><tr><td>
	<a id="user-content-func-newmenuyesno" href="#func-newmenuyesno" aria-hidden="true">NewMenuYesNo</a>
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>yes</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>no</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>title</code>(nil|string), <code>body</code>(nil|string), <code>yesText</code>(nil|string), <code>noText</code>(nil|string), <code>icon</code>(nil|string), <code>iconScale</code>(nil|number)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	
</td><td colspan="2">
	Creates a stackable Yes/No dialog, use may require a tutorial unto itself.
</td></tr><tr><td>
	<a id="user-content-func-closemenuyesno" href="#func-closemenuyesno" aria-hidden="true">CloseMenuYesNo</a>
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Closes a Yes/No dialog, called after any of its three buttons are pressed.
</td><td>
	
</td></tr></table>