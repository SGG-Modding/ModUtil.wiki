Members accessible via the `ModUtil` table

This module relates to operations that rely on being performed after "Content/Scripts/Main.lua" finishes.

<table><tr><td>
	<a id="user-content-tables-moddata" href="#tables-moddata" aria-hidden="true">Mod.Data</a>
</td><td colspan="2">
	Special proxy for the <code>ModData</code> global table as a save-safety preserving interface
</td></tr></table><table><tr><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-modregister" href="#functions-modregister" aria-hidden="true">Mod.Register</a>
</td><td>
	<code>modName</code>(string) ~ <code>parent</code>(nil|table)
</td><td>
	<code>mod</code>(Mod)
</td></tr><tr><td>
	
</td><td colspan="2">
	Creates a new table <code>mod</code> with <code>ModUtil.Mod</code> as its fallback metamethod, and assigns it to the field [<code>modName</code>] in the <code>parent</code> (or global) table, and associates the path to the table in <code>ModUtil.Identifiers</code>
</td></tr><tr><td>
	<a id="user-content-functions-entangledmoddata" href="#functions-entangledmoddata" aria-hidden="true">Entangled.ModData</a>
</td><td>
	<code>value</code>(table)
</td><td>
	<code>proxy</code>(*table)
</td></tr><tr><td>
	
</td><td colspan="2">
	Returns a <code>proxy</code> for the <code>value</code> such that any operations on the <code>proxy</code> preserve the save-safety (in Hades) of the <code>value</code> table
</td></tr><tr><td>
	<a id="user-content-functions-moddata" href="#functions-moddata" aria-hidden="true">Mod.Data</a>
</td><td>
	<code>mod</code>(Mod)
</td><td>
	<code>proxy</code>(*table)
</td></tr><tr><td>
	
</td><td colspan="2">
	Retrieves a <code>proxy</code> for the saved data table (value in the <code>ModData</code> global table) corresponding to the <code>mod</code> (creates the data table (and <code>ModData</code>) if it doesn't yet exist) via <code>ModUtil.Entangled.ModData</code>
</td></tr><tr><td>
	<a id="user-content-functions-loadonce" href="#functions-loadonce" aria-hidden="true">LoadOnce</a>
</td><td>
	<code>func</code>((<code>args</code>)->())
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Enlists <code>func</code> to be called once on the next <code>OnAnyLoad</code> trigger
</td></tr><tr><td>
	<a id="user-content-functions-cancelloadonce" href="#functions-cancelloadonce" aria-hidden="true">CancelLoadOnce</a>
</td><td>
	<code>func</code>((<code>args</code>)->())
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Cancels the enlistment of <code>func</code> by <code>ModUtil.LoadOnce</code>
</td></tr></table>