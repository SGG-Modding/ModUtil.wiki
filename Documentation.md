# Mod Utility

Members accessible via the ModUtil table.

Note: functionality tied to special tables such as Identifiers, Node, Mod.Data, etc. is not yet documented.

---
## Components
* [Globals](Globals)
* [Module: Main](Module%3A%20Main)
* [Module: Extra](Module%3A%20Extra)
* [Module: Hades](Module%3A%20Hades)
* [Module: Compat](Module%3A%20Compat)

## Notation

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

## Functions
The following show the type signatures of the various functions.   

<table><tr><td>
	<a id="user-content-proxy" href="#proxy" aria-hidden="true">Proxy</a>
</td><td>
	<code>data</code>(table), <code>meta</code>(nil|table)
</td><td>
	<code>proxy</code>(*table)
</td></tr><tr><td>
	Raw
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	Callable
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>callable</code>(boolean)
</td></tr><tr><td>
	Callable.Get
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Callable.Set
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>parent</code>(nil|*table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Callable.Map
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>parent</code>(nil|*table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Callable.Func.Get
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Callable.Func.Set
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Callable.Func.Map
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Args.Map
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), ...
</td><td>
	...
</td></tr><tr><td>
	Args.Take
</td><td>
	<code>n</code>(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	Args.Drop
</td><td>
	<code>n</code>(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	Table.Map
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	<code>out</code>(tbl)
</td></tr><tr><td>
	Table.Mutate
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	
</td></tr><tr><td>
	Table.Replace
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	Table.UnKeyed
</td><td>
	<code>in</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	String.Join
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	String.Chunk
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(Natural), <code>maxChunks</code>(Natural)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	ToString
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Address
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Static
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Value
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Key
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.TableKeys
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Shallow
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Deep
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Deep.NoNamespaces
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToString.Deep.Namespaces
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	Print
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	Print.ToFile
</td><td>
	<code>file</code>(string|File), ...
</td><td>
	
</td></tr><tr><td>
	Print.Debug
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	Print.Traceback
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	Print.DebugInfo
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	Print.Namespaces
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	Print.Variables
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	DebugCall
</td><td>
	<code>func</code>((...)->(...)), ...
</td><td>
	...
</td></tr><tr><td>
	Array.Slice
</td><td>
	<code>state</code>(Array), <code>start</code>(Integer|nil), <code>stop</code>(Integer|nil), <code>step</code>(Integer|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	Array.Copy
</td><td>
	<code>data</code>(Array)
</td><td>
	<code>copy</code>(Array)
</td></tr><tr><td>
	Array.Join
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	Table.Copy
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	Table.Copy.Deep
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	Table.Clear
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	Table.Transpose
</td><td>
	<code>data</code>(table)
</td><td>
	<code>flipped</code>(table)
</td></tr><tr><td>
	Table.Flip
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	Table.NilMerge
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	Table.Merge
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	IndexArray.Get
</td><td>
	<code>base</code>(table), <code>index</code>(table)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	IndexArray.Set
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	IndexArray.Map
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	Path.Join
</td><td>
	...(Path)
</td><td>
	<code>path</code>(Path)
</td></tr><tr><td>
	Path.Map
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	Path.IndexArray
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	Path.Get
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	Path.Set
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	Path.Map
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	StackLevel
</td><td>
	<code>level</code>(nil|Natural)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	StackLevels
</td><td>
	<code>level</code>(nil|Natural)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	UpValues
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	UpValues.Ids
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	UpValues.Values
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	UpValues.Names
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	UpValues.Stacked
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	Locals
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	Locals.Values
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	Locals.Names
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	Locals.Stacked
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	Entangled.Union
</td><td>
	...(table)
</td><td>
	<code>union</code>(*table)
</td></tr><tr><td>
	Entangled.Union.Add
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	Entangled.Union.Sub
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	Entangled.Map
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	Entangled.Map.Unique
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	Context
</td><td>
	<code>prep</code>((<code>info</code>)->(...)), <code>post</code>((<code>info</code>)->(...))
</td><td>
	<code>context</code>(*table)
</td></tr><tr><td>
	Context.Data
</td><td>
	<code>data</code>(table), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	Context.Meta
</td><td>
	<code>object</code>, <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	Context.Call
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	Context.Wrap
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	Context.Wrap.Static
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	Node.New
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	Node.Data.Meta.New
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	Node.Data.Meta.Get
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	Node.Data.Meta.Set
</td><td>
	<code>object</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	Node.Data.Call.New
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Node.Data.Call.Get
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	Node.Data.Call.Set
</td><td>
	<code>object</code>(table|(...)->(...)), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	Node.Data.UpValues.New
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	Node.Data.UpValues.Get
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	Node.Data.UpValues.Set
</td><td>
	
</td><td>
	
</td></tr><tr><td>
	Decorate
</td><td>
	<code>base</code>, <code>deco</code>((<code>base</code>)->(<code>post</code>)), <code>mod</code>(Mod)
</td><td>
	<code>post</code>
</td></tr><tr><td>
	Wrap
</td><td>
	<code>base</code>, <code>wrap</code>((<code>base</code>,...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	Decorate.Pop
</td><td>
	<code>object</code>
</td><td>
	<code>base</code>
</td></tr><tr><td>
	Decorate.Refresh
</td><td>
	<code>base</code>
</td><td>
	<code>refbase</code>
</td></tr><tr><td>
	Override
</td><td>
	<code>base</code>, <code>value</code>, <code>mod</code>(Mod)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	Restore
</td><td>
	<code>base</code>
</td><td>
	<code>refbase</code>
</td></tr><tr><td>
	Overriden
</td><td>
	<code>object</code>
</td><td>
	<code>value</code>
</td></tr><tr><td>
	Original
</td><td>
	<code>object</code>
</td><td>
	<code>value</code>
</td></tr><tr><td>
	ReferFunction
</td><td>
	<code>get</code>((...)->(<code>obj</code>)), ...
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	ReferTable
</td><td>
	<code>get</code>((...)->(<code>obj</code>)), ...
</td><td>
	<code>table</code>(*table)
</td></tr></table>