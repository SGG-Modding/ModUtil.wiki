Members accessible via the ModUtil table

This module relates to operations that rely on being performed after Main.lua finishes.

<table><tr><td>
	Mod.Register
</td><td>
	modName(string) ~ parent(nil|table)
</td><td>
	mod(Mod)
</td></tr><tr><td>
	</td><td>
</td><td colspan="2">
	Creates a new table with ModUtil.Mod as its fallback metamethod, and assignes it to the field [modName] in the parent (or global) table, and associates the path to the table as an identifier of it.
</td></tr><tr><td>
	Entangled.ModData
</td><td>
	value(table)
</td><td>
	proxy(*table)
</td></tr><tr><td>
	Mod.Data
</td><td>
	mod(Mod)
</td><td>
	modData(*table)
</td></tr><tr><td>
	LoadOnce
</td><td>
	func((...)->(...))
</td><td>
	--
</td></tr><tr><td>
	CancelLoadOnce
</td><td>
	func((...)->(...))
</td><td>
	--
</td></tr></table>