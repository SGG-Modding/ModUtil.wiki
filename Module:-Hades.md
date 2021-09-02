Members accessible from the ModUtil.Hades table

This module has not been refactored, the explicit functions in this module are generally made obsolete by capabilities from other mods

<table><tr><td>
	<a id="user-content-functions-closemenu" href="#functions-closemenu" aria-hidden="true">CloseMenu</a>
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-openmenu" href="#functions-openmenu" aria-hidden="true">OpenMenu</a>
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->())
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-functions-dimmenu" href="#functions-dimmenu" aria-hidden="true">DimMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-undimmenu" href="#functions-undimmenu" aria-hidden="true">UndimMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-postopenmenu" href="#functions-postopenmenu" aria-hidden="true">PostOpenMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-functions-getmenuscreen" href="#functions-getmenuscreen" aria-hidden="true">GetMenuScreen</a>
</td><td>
	<code>group</code>(string)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-functions-printdisplay" href="#functions-printdisplay" aria-hidden="true">PrintDisplay</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printoverhead" href="#functions-printoverhead" aria-hidden="true">PrintOverhead</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>dest</code>(Obstacle)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-closeprintstack" href="#functions-closeprintstack" aria-hidden="true">ClosePrintStack</a>
</td><td>
	
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-orderprintstack" href="#functions-orderprintstack" aria-hidden="true">OrderPrintStack</a>
</td><td>
	<code>screen</code>(Screen), <code>components</code>(Screen.Components)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printstack" href="#functions-printstack" aria-hidden="true">PrintStack</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|Natural), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printstackchunks" href="#functions-printstackchunks" aria-hidden="true">PrintStackChunks</a>
</td><td>
	<code>text</code>, <code>linespan</code>(nil|Natural), <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|Natural), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-newmenuyesno" href="#functions-newmenuyesno" aria-hidden="true">NewMenuYesNo</a>
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>yes</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>no</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>title</code>(nil|string), <code>body</code>(nil|string), <code>yesText</code>(nil|string), <code>noText</code>(nil|string), <code>icon</code>(nil|string), <code>iconScale</code>(nil|number)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-functions-closemenuyesno" href="#functions-closemenuyesno" aria-hidden="true">CloseMenuYesNo</a>
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-randomelement" href="#functions-randomelement" aria-hidden="true">RandomElement</a>
</td><td>
	<code>data</code>(table), <code>rng</code>(Rng)
</td><td>
	<code>element</code>
</td></tr></table>