Members accessible from the ModUtil.Hades table

This module has not been refactored, the explicit functions in this module are generally made obsolete by capabilities from other mods

<table><tr><td>
	<a id="user-content-closemenu" href="#closemenu" aria-hidden="true">CloseMenu</a>
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-openmenu" href="#openmenu" aria-hidden="true">OpenMenu</a>
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->())
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-dimmenu" href="#dimmenu" aria-hidden="true">DimMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-undimmenu" href="#undimmenu" aria-hidden="true">UndimMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-postopenmenu" href="#postopenmenu" aria-hidden="true">PostOpenMenu</a>
</td><td>
	<code>screen</code>(Screen)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-getmenuscreen" href="#getmenuscreen" aria-hidden="true">GetMenuScreen</a>
</td><td>
	<code>group</code>(string)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-printdisplay" href="#printdisplay" aria-hidden="true">PrintDisplay</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printoverhead" href="#printoverhead" aria-hidden="true">PrintOverhead</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>dest</code>(Obstacle)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-closeprintstack" href="#closeprintstack" aria-hidden="true">ClosePrintStack</a>
</td><td>
	
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-orderprintstack" href="#orderprintstack" aria-hidden="true">OrderPrintStack</a>
</td><td>
	<code>screen</code>(Screen), <code>components</code>(Screen.Components)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printstack" href="#printstack" aria-hidden="true">PrintStack</a>
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|Natural), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printstackchunks" href="#printstackchunks" aria-hidden="true">PrintStackChunks</a>
</td><td>
	<code>text</code>, <code>linespan</code>(nil|Natural), <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|Natural), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-newmenuyesno" href="#newmenuyesno" aria-hidden="true">NewMenuYesNo</a>
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>yes</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>no</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>title</code>(nil|string), <code>body</code>(nil|string), <code>yesText</code>(nil|string), <code>noText</code>(nil|string), <code>icon</code>(nil|string), <code>iconScale</code>(nil|number)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	<a id="user-content-closemenuyesno" href="#closemenuyesno" aria-hidden="true">CloseMenuYesNo</a>
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-randomelement" href="#randomelement" aria-hidden="true">RandomElement</a>
</td><td>
	<code>data</code>(table), <code>rng</code>(Rng)
</td><td>
	<code>element</code>
</td></tr></table>