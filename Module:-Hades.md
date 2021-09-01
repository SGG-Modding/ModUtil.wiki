Members accessible from the ModUtil.Hades table

This module has not been refactored, the explicit functions in this module are generally made obsolete by capabilities from other mods

<table><tr><td>
	CloseMenu
</td><td>
	screen(Screen), button(Button)
</td><td>
	--
</td></tr><tr><td>
	OpenMenu
</td><td>
	group(string), close((screen(Screen), button(Button)->()), open((screen(Screen), button(Button)->())
</td><td>
	screen(Screen)
</td></tr><tr><td>
	DimMenu
</td><td>
	screen(Screen)
</td><td>
	--
</td></tr><tr><td>
	UndimMenu
</td><td>
	screen(Screen)
</td><td>
	--
</td></tr><tr><td>
	PostOpenMenu
</td><td>
	screen(Screen)
</td><td>
	screen(Screen)
</td></tr><tr><td>
	GetMenuScreen
</td><td>
	group(string)
</td><td>
	screen(Screen)
</td></tr><tr><td>
	PrintDisplay
</td><td>
	text, delay(nil|number), color(nil|Color)
</td><td>
	--
</td></tr><tr><td>
	PrintOverhead
</td><td>
	text, delay(nil|number), color(nil|Color), dest(Obstacle)
</td><td>
	--
</td></tr><tr><td>
	ClosePrintStack
</td><td>
	--
</td><td>
	--
</td></tr><tr><td>
	OrderPrintStack
</td><td>
	screen(Screen), components(Screen.Components)
</td><td>
	--
</td></tr><tr><td>
	PrintStack
</td><td>
	text, delay(nil|number), color(nil|Color), bgcol(nil|Color), fontsize(nil|Natural), font(nil|string), sound(nil|string)
</td><td>
	--
</td></tr><tr><td>
	PrintStackChunks
</td><td>
	text, linespan(nil|Natural), delay(nil|number), color(nil|Color), bgcol(nil|Color), fontsize(nil|Natural), font(nil|string), sound(nil|string)
</td><td>
	--
</td></tr><tr><td>
	NewMenuYesNo
</td><td>
	group(string), close((screen(Screen), button(Button)->()), open((screen(Screen), button(Button)->()), yes(nil|(screen(Screen), button(Button)->()), no(nil|(screen(Screen), button(Button)->()), title(nil|String), body(nil|String), yesText(nil|String), noText(nil|String), icon(nil|String), iconScale(nil|number)
</td><td>
	screen(Screen)
</td></tr><tr><td>
	CloseMenuYesNo
</td><td>
	screen(Screen), button(Button)
</td><td>
	--
</td></tr><tr><td>
	RandomElement
</td><td>
	data(table), rng(Rng)
</td><td>
	element
</td></tr></table>