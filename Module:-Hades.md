Members accessible from the ModUtil.Hades table

This module has not been refactored, the explicit functions in this module are generally made obsolete by capabilities from other mods

<table><tr><td>
	CloseMenu
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	OpenMenu
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->())
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	DimMenu
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	UndimMenu
</td><td>
	<code>screen</code>(Screen)
</td><td>
	
</td></tr><tr><td>
	PostOpenMenu
</td><td>
	<code>screen</code>(Screen)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	GetMenuScreen
</td><td>
	<code>group</code>(string)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	PrintDisplay
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color)
</td><td>
	
</td></tr><tr><td>
	PrintOverhead
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>dest</code>(Obstacle)
</td><td>
	
</td></tr><tr><td>
	ClosePrintStack
</td><td>
	
</td><td>
	
</td></tr><tr><td>
	OrderPrintStack
</td><td>
	<code>screen</code>(Screen), <code>components</code>(Screen.Components)
</td><td>
	
</td></tr><tr><td>
	PrintStack
</td><td>
	<code>text</code>, <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|Natural), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	PrintStackChunks
</td><td>
	<code>text</code>, <code>linespan</code>(nil|Natural), <code>delay</code>(nil|number), <code>color</code>(nil|Color), <code>bgcol</code>(nil|Color), <code>fontsize</code>(nil|Natural), <code>font</code>(nil|string), <code>sound</code>(nil|string)
</td><td>
	
</td></tr><tr><td>
	NewMenuYesNo
</td><td>
	<code>group</code>(string), <code>close</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>open</code>((<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>yes</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>no</code>(nil|(<code>screen</code>(Screen), <code>button</code>(Button)->()), <code>title</code>(nil|string), <code>body</code>(nil|string), <code>yesText</code>(nil|string), <code>noText</code>(nil|string), <code>icon</code>(nil|string), <code>iconScale</code>(nil|number)
</td><td>
	<code>screen</code>(Screen)
</td></tr><tr><td>
	CloseMenuYesNo
</td><td>
	<code>screen</code>(Screen), <code>button</code>(Button)
</td><td>
	
</td></tr><tr><td>
	RandomElement
</td><td>
	<code>data</code>(table), <code>rng</code>(Rng)
</td><td>
	<code>element</code>
</td></tr></table>