<table><tr><td>
	rawnext
</td><td>
	obj(table) key
</td><td>
	key, value
</td></tr><tr><td>
	next
</td><td>
	obj(table) key
</td><td>
	key, value
</td></tr><tr><td>
	rawpairs
</td><td>
	obj(table)
</td><td>
	iter((obj(table),key)->(key,value)), obj(table)
</td></tr><tr><td>
	qrawpairs
</td><td>
	obj(table)
</td><td>
	iter((obj(table),key)->(key,value)), obj(table)
</td></tr><tr><td>
	rawinext
</td><td>
	obj(table) idx(nil|Natural)
</td><td>
	idx(nil|Natural), value
</td></tr><tr><td>
	inext
</td><td>
	obj(table) idx(nil|Natural)
</td><td>
	idx(nil|Natural), value
</td></tr><tr><td>
	rawipairs
</td><td>
	obj(table)
</td><td>
	iter((obj(table),idx(nil|Natural))->(idx(nil|Natural),value)), obj(table)
</td></tr><tr><td>
	qrawipairs
</td><td>
	obj(table)
</td><td>
	iter((obj(table),idx(nil|Natural))->(idx(nil|Natural),value)), obj(table)
</td></tr><tr><td>
	getfenv
</td><td>
	func((...)->(...))
</td><td>
	env(nil|table)
</td></tr><tr><td>
	setfenv
</td><td>
	func((...)->(...)) env(table)
</td><td>
	--
</td></tr><tr><td>
	table.rawinsert
</td><td>
	data(Array), pos(nil|Natural) ~ value
</td><td>
	--
</td></tr><tr><td>
	table.insert
</td><td>
	data(Array), pos(nil|Natural) ~ value
</td><td>
	--
</td></tr><tr><td>
	table.rawremove
</td><td>
	data(Array), pos(nil|Natural)
</td><td>
	value
</td></tr><tr><td>
	table.remove
</td><td>
	data(Array), pos(nil|Natural)
</td><td>
	value
</td><td>
	
</td></tr></table>