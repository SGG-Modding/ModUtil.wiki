Members accessible via the ModUtil table

<table><tr><td>
	IndexArray.Wrap
</td><td>
	base(table), index(Array), wrap((base,...)->(...)), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Context.Wrap
</td><td>
	base(table), index(Array), context(()->()), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Context.Wrap.Static
</td><td>
	base(table), index(Array), context(()->()), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Decorate
</td><td>
	base(table), index(Array), func((base)->((...)->(...))), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Decorate.Pop
</td><td>
	base(table), index(Array)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Decorate.Refresh
</td><td>
	base(table), index(Array)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Override
</td><td>
	base(table), index(Array), value, mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Restore
</td><td>
	base(table), index(Array)
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Overriden
</td><td>
	base(table), index(Array)
</td><td>
	value
</td></tr><tr><td>
	IndexArray.Original
</td><td>
	base(table), index(Array)
</td><td>
	value
</td></tr><tr><td>
	IndexArray.ReferFunction
</td><td>
	base(table), index(Array)
</td><td>
	func((...)->(...))
</td></tr><tr><td>
	IndexArray.ReferTable
</td><td>
	base(table), index(Array)
</td><td>
	table(*table)
</td></tr><tr><td>
	Path.Wrap
</td><td>
	path(Path), wrap((base,...)->(...)), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Context.Wrap
</td><td>
	path(Path), context(()->()), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Context.Wrap.Static
</td><td>
	path(Path), context(()->()), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Decorate
</td><td>
	path(Path), func((base)->((...)->(...))), mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Decorate.Pop
</td><td>
	path(Path)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Decorate.Refresh
</td><td>
	path(Path)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Override
</td><td>
	path(Path), value, mod(Mod)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Restore
</td><td>
	path(Path)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Overriden
</td><td>
	path(Path)
</td><td>
	value
</td></tr><tr><td>
	Path.Original
</td><td>
	path(Path)
</td><td>
	value
</td></tr><tr><td>
	Path.ReferFunction
</td><td>
	path(Path)
</td><td>
	func((...)->(...))
</td></tr><tr><td>
	Path.ReferTable
</td><td>
	path(Path)
</td><td>
	table(*table)
</td></tr></table>