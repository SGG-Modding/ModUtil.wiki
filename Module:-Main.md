Members accessible via the ModUtil table

This module relates to operations that rely on being performed after Main.lua finishes.

<table><tr><td>
	Mod.Register
</td><td>
	<code>modName</code>(string) ~ <code>parent</code>(nil|table)
</td><td>
	<code>mod</code>(Mod)
</td></tr><tr><td>
	
</td><td colspan="2">
	Creates a new table <code>mod</code> with <code>ModUtil.Mod</code> as its fallback metamethod, and assigns it to the field [<code>modName</code>] in the <code>parent</code> (or global) table, and associates the path to the table in <code>ModUtil.Identifiers</code>
</td></tr><tr><td>
	Entangled.ModData
</td><td>
	<code>value</code>(table)
</td><td>
	<code>proxy</code>(*table)
</td></tr><tr><td>
	Mod.Data
</td><td>
	<code>mod</code>(Mod)
</td><td>
	<code>modData</code>(*table)
</td></tr><tr><td>
	LoadOnce
</td><td>
	<code>func</code>((...)->(...))
</td><td>
	
</td></tr><tr><td>
	CancelLoadOnce
</td><td>
	<code>func</code>((...)->(...))
</td><td>
	
</td></tr></table>