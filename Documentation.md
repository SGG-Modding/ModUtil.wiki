Members accessible via the ModUtil table.

Note: functionality tied to special tables such as Identifiers, Node, Mod.Data, etc. is not yet documented.

Base lua types: nil, boolean, number, string, table, thread, userdata, function (shown as type (ARGUMENTS)->(RETURNS))   
Extra types defined for greater specificity:
* ~nil: anything that isn't nil    
* *table: a table with a modified metatable
* Natural: 1,2,3... (positive integers)   
* Integer: ...-2,-1,0,-1,2... (integers)   
* Array: tables with only Natural keys and all such keys between 1 and #table inclusive are not nil   
* Path: String keys joined by single periods to mimic the shape of nested table fields   
* Mod: A table registered as a mod, produced by ModUtil.Mod.Register   
* File: file userdata (used by the io package)
* Button, Obstacle, Screen, Screen.Component: Hades specific objects   

The following show the type signatures of the various functions.   

<table><tr><td>
	Proxy
</td><td>
	data(table), meta(nil|table)
</td><td>
	proxy(*table)
</td></tr><tr><td>
	Raw
</td><td>
	obj(table)
</td><td>
	raw(*table)
</td></tr><tr><td>
	Callable
</td><td>
	obj(table|((...)->(...)))
</td><td>
	callable(boolean)
</td></tr><tr><td>
	Callable.Get
</td><td>
	obj(table|((...)->(...)))
</td><td>
	parent(nil|table), func(nil|(self,...)->(...))
</td></tr><tr><td>
	Callable.Set
</td><td>
	obj(table), func(nil|(self,...)->(...))
</td><td>
	parent(nil|*table), func(nil|(self,...)->(...))
</td></tr><tr><td>
	Callable.Map
</td><td>
	obj(table), func(nil|(self,...)->(...))
</td><td>
	parent(nil|*table), func(nil|(self,...)->(...))
</td></tr><tr><td>
	Callable.Func.Get
</td><td>
	obj(table|((...)->(...)))
</td><td>
	func(nil|(self,...)->(...))
</td></tr><tr><td>
	Callable.Func.Set
</td><td>
	obj(table), func(nil|(self,...)->(...))
</td><td>
	func(nil|(self,...)->(...))
</td></tr><tr><td>
	Callable.Func.Map
</td><td>
	obj(table), func(nil|(self,...)->(...))
</td><td>
	func(nil|(self,...)->(...))
</td></tr><tr><td>
	Args.Map
</td><td>
	map((in)->(out)), ...
</td><td>
	...
</td></tr><tr><td>
	Args.Take
</td><td>
	n(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	Args.Drop
</td><td>
	n(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	Table.Map
</td><td>
	tbl(table), map((in)->(out))
</td><td>
	out(tbl)
</td></tr><tr><td>
	Table.Mutate
</td><td>
	tbl(table), map((in)->(out))
</td><td>
	--
</td></tr><tr><td>
	Table.Replace
</td><td>
	target(table), data(table)
</td><td>
	--
</td></tr><tr><td>
	Table.UnKeyed
</td><td>
	in(table)
</td><td>
	keyed(boolean)
</td></tr><tr><td>
	String.Join
</td><td>
	sep(string), ...(string)
</td><td>
	out(string)
</td></tr><tr><td>
	String.Chunk
</td><td>
	text(string), chunkSize(Natural), maxChunks(Natural)
</td><td>
	chunks(Array{string})
</td></tr><tr><td>
	ToString
</td><td>
	object
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Address
</td><td>
	object(table|(...)->(...)|thread|userdata)
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Static
</td><td>
	object(table|(...)->(...)|thread|userdata)
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Value
</td><td>
	object
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Key
</td><td>
	object
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.TableKeys
</td><td>
	object(table)
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Shallow
</td><td>
	object
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Deep
</td><td>
	object, seen(nil|table)
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Deep.NoNamespaces
</td><td>
	object, seen(nil|table)
</td><td>
	repr(string)
</td></tr><tr><td>
	ToString.Deep.Namespaces
</td><td>
	object, seen(nil|table)
</td><td>
	repr(string)
</td></tr><tr><td>
	Print
</td><td>
	...
</td><td>
	--
</td></tr><tr><td>
	Print.ToFile
</td><td>
	file(string|File), ...
</td><td>
	--
</td></tr><tr><td>
	Print.Debug
</td><td>
	...
</td><td>
	--
</td></tr><tr><td>
	Print.Traceback
</td><td>
	level(Natural|nil)
</td><td>
	--
</td></tr><tr><td>
	Print.DebugInfo
</td><td>
	level(Natural|nil)
</td><td>
	--
</td></tr><tr><td>
	Print.Namespaces
</td><td>
	level(Natural|nil)
</td><td>
	--
</td></tr><tr><td>
	Print.Variables
</td><td>
	level(Natural|nil)
</td><td>
	--
</td></tr><tr><td>
	DebugCall
</td><td>
	func((...)->(...)), ...
</td><td>
	...
</td></tr><tr><td>
	Array.Slice
</td><td>
	state(Array), start(Integer|nil), stop(Integer|nil), step(Integer|nil)
</td><td>
	slice(Array)
</td></tr><tr><td>
	Array.Copy
</td><td>
	data(Array)
</td><td>
	copy(Array)
</td></tr><tr><td>
	Array.Join
</td><td>
	...(Array)
</td><td>
	out(Array)
</td></tr><tr><td>
	Table.Copy
</td><td>
	data(table)
</td><td>
	copy(table)
</td></tr><tr><td>
	Table.Copy.Deep
</td><td>
	data(table)
</td><td>
	copy(table)
</td></tr><tr><td>
	Table.Clear
</td><td>
	data(table)
</td><td>
	data(table)
</td></tr><tr><td>
	Table.Transpose
</td><td>
	data(table)
</td><td>
	flipped(table)
</td></tr><tr><td>
	Table.Flip
</td><td>
	data(table)
</td><td>
	data(table)
</td></tr><tr><td>
	Table.NilMerge
</td><td>
	in(table), nil(table)
</td><td>
	in(table)
</td></tr><tr><td>
	Table.Merge
</td><td>
	in(table), set(table)
</td><td>
	in(table)
</td></tr><tr><td>
	IndexArray.Get
</td><td>
	base(table), index(table)
</td><td>
	result
</td></tr><tr><td>
	IndexArray.Set
</td><td>
	base(table), index(Array), value
</td><td>
	success(boolean)
</td></tr><tr><td>
	IndexArray.Map
</td><td>
	base(table), index(Array)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Join
</td><td>
	...(Path)
</td><td>
	path(Path)
</td></tr><tr><td>
	Path.Map
</td><td>
	path(Path)
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.IndexArray
</td><td>
	path(Path)
</td><td>
	index(Array)
</td></tr><tr><td>
	Path.Get
</td><td>
	path(Path)
</td><td>
	result
</td></tr><tr><td>
	Path.Set
</td><td>
	path(Path), value
</td><td>
	success(boolean)
</td></tr><tr><td>
	Path.Map
</td><td>
	path(Path)
</td><td>
	success(boolean)
</td></tr><tr><td>
	StackLevel
</td><td>
	level(nil|Natural)
</td><td>
	info(nil|*table)
</td></tr><tr><td>
	StackLevels
</td><td>
	level(nil|Natural)
</td><td>
	info(nil|*table)
</td></tr><tr><td>
	UpValues
</td><td>
	func((...)->(...)|Natural|nil)
</td><td>
	ups(*table)
</td></tr><tr><td>
	UpValues.Ids
</td><td>
	func((...)->(...)|Natural|nil)
</td><td>
	ups(*table)
</td></tr><tr><td>
	UpValues.Values
</td><td>
	func((...)->(...)|Natural|nil)
</td><td>
	ups(*table)
</td></tr><tr><td>
	UpValues.Names
</td><td>
	func((...)->(...)|Natural|nil)
</td><td>
	ups(*table)
</td></tr><tr><td>
	UpValues.Stacked
</td><td>
	func((...)->(...)|Natural|nil)
</td><td>
	ups(*table)
</td></tr><tr><td>
	Locals
</td><td>
	level(Natural|nil)
</td><td>
	locals(*table)
</td></tr><tr><td>
	Locals.Values
</td><td>
	level(Natural|nil)
</td><td>
	locals(*table)
</td></tr><tr><td>
	Locals.Names
</td><td>
	level(Natural|nil)
</td><td>
	locals(*table)
</td></tr><tr><td>
	Locals.Stacked
</td><td>
	level(Natural|nil)
</td><td>
	locals(*table)
</td></tr><tr><td>
	Entangled.Union
</td><td>
	...(table)
</td><td>
	union(*table)
</td></tr><tr><td>
	Entangled.Union.Add
</td><td>
	union(*table), ...(table)
</td><td>
	--
</td></tr><tr><td>
	Entangled.Union.Sub
</td><td>
	union(*table), ...(table)
</td><td>
	--
</td></tr><tr><td>
	Entangled.Map
</td><td>
	--
</td><td>
	pair(table{*table})
</td></tr><tr><td>
	Entangled.Map.Unique
</td><td>
	--
</td><td>
	pair(table{*table})
</td></tr><tr><td>
	Context
</td><td>
	prep((info)->(...)), post((info)->(...))
</td><td>
	context(*table)
</td></tr><tr><td>
	Context.Data
</td><td>
	data(table), context(()->())
</td><td>
	--
</td></tr><tr><td>
	Context.Meta
</td><td>
	object, context(()->())
</td><td>
	--
</td></tr><tr><td>
	Context.Call
</td><td>
	func((...)->(...)), context(()->())
</td><td>
	--
</td></tr><tr><td>
	Context.Wrap
</td><td>
	func((...)->(...)), context(()->()), mod(Mod)
</td><td>
	--
</td></tr><tr><td>
	Context.Wrap.Static
</td><td>
	func((...)->(...)), context(()->()), mod(Mod)
</td><td>
	--
</td></tr><tr><td>
	Node.New
</td><td>
	parent(table), key(~nil)
</td><td>
	tbl(table)
</td></tr><tr><td>
	Node.Data.Meta.New
</td><td>
	object
</td><td>
	meta(table)
</td></tr><tr><td>
	Node.Data.Meta.Get
</td><td>
	object
</td><td>
	meta(table)
</td></tr><tr><td>
	Node.Data.Meta.Set
</td><td>
	object
</td><td>
	success(boolean)
</td></tr><tr><td>
	Node.Data.Call.New
</td><td>
	object(table|(...)->(...))
</td><td>
	parent(nil|table), func(nil|(self,...)->(...))
</td></tr><tr><td>
	Node.Data.Call.Get
</td><td>
	object(table|(...)->(...))
</td><td>
	parent(nil|table), func(nil|(self,...)->(...))
</td></tr><tr><td>
	Node.Data.Call.Set
</td><td>
	object(table|(...)->(...)), func(nil|(self,...)->(...))
</td><td>
	success(boolean)
</td></tr><tr><td>
	Node.Data.UpValues.New
</td><td>
	func((...)->(...)
</td><td>
	ups(*table)
</td></tr><tr><td>
	Node.Data.UpValues.Get
</td><td>
	func((...)->(...)
</td><td>
	ups(*table)
</td></tr><tr><td>
	Node.Data.UpValues.Set
</td><td>
	--
</td><td>
	--
</td></tr><tr><td>
	Decorate
</td><td>
	base, deco((base)->(post)), mod(Mod)
</td><td>
	post
</td></tr><tr><td>
	Wrap
</td><td>
	base, wrap((base,...)->(...)), mod(Mod)
</td><td>
	func((...)->(...))
</td></tr><tr><td>
	Decorate.Pop
</td><td>
	object
</td><td>
	base
</td></tr><tr><td>
	Decorate.Refresh
</td><td>
	base
</td><td>
	refbase
</td></tr><tr><td>
	Override
</td><td>
	base, value, mod(Mod)
</td><td>
	value
</td></tr><tr><td>
	Restore
</td><td>
	base
</td><td>
	refbase
</td></tr><tr><td>
	Overriden
</td><td>
	object
</td><td>
	value
</td></tr><tr><td>
	Original
</td><td>
	object
</td><td>
	value
</td></tr><tr><td>
	ReferFunction
</td><td>
	get((...)->(obj)), ...
</td><td>
	func((...)->(...))
</td></tr><tr><td>
	ReferTable
</td><td>
	get((...)->(obj)), ...
</td><td>
	table(*table)
</td></tr></table>