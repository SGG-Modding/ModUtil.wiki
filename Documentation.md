## Components
* [Interface](#interface)
* [Globals](Globals)
* [Module: Main](Module%3A%20Main)
* [Module: Extra](Module%3A%20Extra)
* [Module: Hades](Module%3A%20Hades)
* [Module: Compat](Module%3A%20Compat)

## Documentation Notation

Types can be joined by | to indicate multiple suitable types

Base lua types:    
* nil, boolean, number, string, thread, userdata    
* table (with [KEYTYPES] and {VALUETYPES} if relevant)     
* function (shown as type (ARGUMENTS)->(RETURNS))    

Extra types defined for greater specificity:
* ~nil: anything that isn't nil    
* *table: a table with a modified metatable
* Val: nil|boolean|number|string
* Ref: table|*table|thread|userdata|(...)->(...)
* Int: ...-2,-1,0,-1,2... (integers)
* +Int: 1,2,3... (positive integers)
* Array: tables with only +Int keys and all such keys between 1 and #table inclusive are not nil   
* Path: String keys joined by single periods to mimic the shape of nested table fields   
* Mod: A table registered as a mod, produced by ModUtil.Mod.Register   
* File: file userdata (used by the io package)
* Button, Obstacle, Screen, Screen.Component: Hades specific objects   

## Interface

Members accessible via the ModUtil table.

<table><tr><td>
	<a id="user-content-data-modsdata" href="#data-modsdata" aria-hidden="true">Mods.Data</a>
</td><td>
	*table[Path]{Mod}
</td><td>
	Collection of all the registered mods by their canonical path
</td></tr><tr><td>
	<a id="user-content-data-modsinverse" href="#data-modsinverse" aria-hidden="true">Mods.Inverse</a>
</td><td>
	*table[Mod]{Path}
</td><td>
	Lookup of the canonical path by mod object
</td></tr><tr><td>
	<a id="user-content-data-identifiersdata" href="#data-identifiersdata" aria-hidden="true">Identifiers.Data</a>
</td><td>
	*table[Ref]{string}
</td><td>
	Map from object to associated name (name is part of the object's string representation)
</td></tr><tr><td>
	<a id="user-content-data-identifiersinverse" href="#data-identifiersinverse" aria-hidden="true">Identifiers.Inverse</a>
</td><td>
	*table[string]{Ref}
</td><td>
	Map from name to associated object (name is part of the object's string representation)
</td></tr><tr><td>
	<a id="user-content-data-nodedata" href="#data-nodedata" aria-hidden="true">Node.Data</a>
</td><td>
	*table[string]{*table}
</td><td>
	Collection of traversal nodes for use as special keys in index arrays
</td></tr><tr><td>
	<a id="user-content-data-nodeinverse" href="#data-nodeinverse" aria-hidden="true">Node.Inverse</a>
</td><td>
	*table{*table}[string]
</td><td>
	Lookup table of traversal nodes to distinguish them from regular keys
</td></tr></table><table><tr><td>
	<a id="user-content-func-proxy" href="#func-proxy" aria-hidden="true">Proxy</a>
</td><td>
	<code>data</code>(table), <code>meta</code>(nil|table)
</td><td>
	<code>proxy</code>(*table)
</td></tr><tr><td>
	
</td><td colspan="2">
	Creates a <code>proxy</code> of <code>data</code> using <code>meta</code> to define the interface (<code>meta</code> can keep a reference to <code>data</code> beforehand or can get it from <code>ModUtil.Internal.objectData</code>[<code>proxy</code>])
</td></tr><tr><td>
	<a id="user-content-func-raw" href="#func-raw" aria-hidden="true">Raw</a>
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	
</td><td colspan="2">
	Creates a proxy <code>raw</code> of <code>obj</code>, where table operations ignore the metatable of <code>obj</code>
</td></tr><tr><td>
	<a id="user-content-func-callable" href="#func-callable" aria-hidden="true">Callable</a>
</td><td>
	<code>obj</code>(table|(...)->(...))
</td><td>
	<code>callable</code>(boolean)
</td></tr><tr><td>
	
</td><td colspan="2">
	Checks if <code>obj</code> is callable (either a function or has the __call metamethod mapped to a callable).
</td></tr><tr><td>
	<a id="user-content-func-callableget" href="#func-callableget" aria-hidden="true">Callable.Get</a>
</td><td>
	<code>obj</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	
</td><td colspan="2">
	Gets the function <code>func</code> that the callable <code>obj</code> uses, along with the mutable <code>parent</code> non-function callable if it exists.
</td></tr><tr><td>
	<a id="user-content-func-callableset" href="#func-callableset" aria-hidden="true">Callable.Set</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>parent</code>(nil|*table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	
</td><td colspan="2">
	Sets the __call metamethod of <code>obj</code> to <code>func</code> (<code>obj</code> becomes the <code>parent</code> to <code>func</code> in this sense)
</td></tr><tr><td>
	<a id="user-content-func-callablemap" href="#func-callablemap" aria-hidden="true">Callable.Map</a>
</td><td>
	<code>obj</code>(table), <code>map</code>((<code>func</code>,...)->(<code>newfunc</code>)), ...
</td><td>
	<code>parent</code>(nil|*table), <code>newfunc</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	
</td><td colspan="2">
	Changes the function <code>func</code> the callable <code>obj</code> uses into <code>newfunc</code> by applying <code>map</code> and mutating <code>parent</code>
</td></tr><tr><td>
	<a id="user-content-func-callablefuncget" href="#func-callablefuncget" aria-hidden="true">Callable.Func.Get</a>
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	
</td><td colspan="2">
	Gets the function <code>func</code> that the callable <code>obj</code> uses
</td></tr><tr><td>
	<a id="user-content-func-callablefuncset" href="#func-callablefuncset" aria-hidden="true">Callable.Func.Set</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	
</td><td colspan="2">
	Sets the __call metamethod of <code>obj</code> to <code>func</code>
</td></tr><tr><td>
	<a id="user-content-func-callablefuncmap" href="#func-callablefuncmap" aria-hidden="true">Callable.Func.Map</a>
</td><td>
	<code>obj</code>(table), <code>map</code>((<code>func</code>,...)->(<code>newfunc</code>)), ...
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	
</td><td colspan="2">
	Changes the function <code>func</code> the callable <code>obj</code> uses into <code>newfunc</code> by applying <code>map</code>
</td></tr><tr><td>
	<a id="user-content-func-argsmap" href="#func-argsmap" aria-hidden="true">Args.Map</a>
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), ...
</td><td>
	...
</td></tr><tr><td>
	
</td><td colspan="2">
	Applies <code>map</code> to each argument and returns the results
</td></tr><tr><td>
	<a id="user-content-func-argstake" href="#func-argstake" aria-hidden="true">Args.Take</a>
</td><td>
	<code>n</code>(+Int), ...
</td><td>
	...
</td></tr><tr><td>
	
</td><td colspan="2">
	Returns only the first <code>n</code> arguments
</td></tr><tr><td>
	<a id="user-content-func-argsdrop" href="#func-argsdrop" aria-hidden="true">Args.Drop</a>
</td><td>
	<code>n</code>(+Int), ...
</td><td>
	...
</td></tr><tr><td>
	
</td><td colspan="2">
	Skips over the first <code>n</code> arguments and returns the rest
</td></tr><tr><td>
	<a id="user-content-func-tablemap" href="#func-tablemap" aria-hidden="true">Table.Map</a>
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	<code>out</code>(tbl)
</td></tr><tr><td>
	
</td><td colspan="2">
	Creates a new table <code>out</code> comprised of applying <code>map</code> to each value of <code>tbl</code> 
</td></tr><tr><td>
	<a id="user-content-func-tablemutate" href="#func-tablemutate" aria-hidden="true">Table.Mutate</a>
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Modifies <code>tbl</code> by setting each value to its result after applying <code>map</code>
</td></tr><tr><td>
	<a id="user-content-func-tablereplace" href="#func-tablereplace" aria-hidden="true">Table.Replace</a>
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	
</td><td colspan="2">
	Modifies <code>target</code> by replacing all its entries with those from <code>data</code>
</td></tr><tr><td>
	<a id="user-content-func-tableunkeyed" href="#func-tableunkeyed" aria-hidden="true">Table.UnKeyed</a>
</td><td>
	<code>tbl</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	
</td><td colspan="2">
	Determines if <code>tbl</code> is suitable to use with functions designed for Arrays (the keys are all successive indices)
</td></tr><tr><td>
	<a id="user-content-func-stringjoin" href="#func-stringjoin" aria-hidden="true">String.Join</a>
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-stringchunk" href="#func-stringchunk" aria-hidden="true">String.Chunk</a>
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(+Int), <code>maxChunks</code>(+Int)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	<a id="user-content-func-tostring" href="#func-tostring" aria-hidden="true">ToString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringaddress" href="#func-tostringaddress" aria-hidden="true">ToString.Address</a>
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringstatic" href="#func-tostringstatic" aria-hidden="true">ToString.Static</a>
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringvalue" href="#func-tostringvalue" aria-hidden="true">ToString.Value</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringkey" href="#func-tostringkey" aria-hidden="true">ToString.Key</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringtablekeys" href="#func-tostringtablekeys" aria-hidden="true">ToString.TableKeys</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringshallow" href="#func-tostringshallow" aria-hidden="true">ToString.Shallow</a>
</td><td>
	<code>object</code>, <code>limit</code>(nil|Nat), <code>indent</code>(nil|string)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringdeep" href="#func-tostringdeep" aria-hidden="true">ToString.Deep</a>
</td><td>
	<code>object</code>, <code>limit</code>(nil|Nat), <code>depth</code>(nil|Nat), <code>indent</code>(nil|string)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringdeepnonamespaces" href="#func-tostringdeepnonamespaces" aria-hidden="true">ToString.Deep.NoNamespaces</a>
</td><td>
	<code>object</code>, <code>limit</code>(nil|Nat), <code>depth</code>(nil|Nat), <code>indent</code>(nil|string)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tostringdeepnamespaces" href="#func-tostringdeepnamespaces" aria-hidden="true">ToString.Deep.Namespaces</a>
</td><td>
	<code>object</code>, <code>limit</code>(nil|Nat), <code>depth</code>(nil|Nat), <code>indent</code>(nil|string)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-print" href="#func-print" aria-hidden="true">Print</a>
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printtofile" href="#func-printtofile" aria-hidden="true">Print.ToFile</a>
</td><td>
	<code>file</code>(string|File), ...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printdebug" href="#func-printdebug" aria-hidden="true">Print.Debug</a>
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printtraceback" href="#func-printtraceback" aria-hidden="true">Print.Traceback</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printdebuginfo" href="#func-printdebuginfo" aria-hidden="true">Print.DebugInfo</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printnamespaces" href="#func-printnamespaces" aria-hidden="true">Print.Namespaces</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printvariables" href="#func-printvariables" aria-hidden="true">Print.Variables</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-debugcall" href="#func-debugcall" aria-hidden="true">DebugCall</a>
</td><td>
	<code>func</code>((...)->(...)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-func-arrayslice" href="#func-arrayslice" aria-hidden="true">Array.Slice</a>
</td><td>
	<code>state</code>(Array), <code>start</code>(Int|nil), <code>stop</code>(Int|nil), <code>step</code>(Int|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	<a id="user-content-func-arraycopy" href="#func-arraycopy" aria-hidden="true">Array.Copy</a>
</td><td>
	<code>data</code>(Array)
</td><td>
	<code>copy</code>(Array)
</td></tr><tr><td>
	<a id="user-content-func-arrayjoin" href="#func-arrayjoin" aria-hidden="true">Array.Join</a>
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	<a id="user-content-func-tablecopy" href="#func-tablecopy" aria-hidden="true">Table.Copy</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-tablecopydeep" href="#func-tablecopydeep" aria-hidden="true">Table.Copy.Deep</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-tableclear" href="#func-tableclear" aria-hidden="true">Table.Clear</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-tabletranspose" href="#func-tabletranspose" aria-hidden="true">Table.Transpose</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>flipped</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-tableflip" href="#func-tableflip" aria-hidden="true">Table.Flip</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-tablenilmerge" href="#func-tablenilmerge" aria-hidden="true">Table.NilMerge</a>
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-tablemerge" href="#func-tablemerge" aria-hidden="true">Table.Merge</a>
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-tablemergekeyed" href="#func-tablemergekeyed" aria-hidden="true">Table.MergeKeyed</a>
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-indexarrayget" href="#func-indexarrayget" aria-hidden="true">IndexArray.Get</a>
</td><td>
	<code>base</code>(table), <code>index</code>(table)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-func-indexarrayset" href="#func-indexarrayset" aria-hidden="true">IndexArray.Set</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-indexarraymap" href="#func-indexarraymap" aria-hidden="true">IndexArray.Map</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-pathjoin" href="#func-pathjoin" aria-hidden="true">Path.Join</a>
</td><td>
	...(Path)
</td><td>
	<code>path</code>(Path)
</td></tr><tr><td>
	<a id="user-content-func-pathmap" href="#func-pathmap" aria-hidden="true">Path.Map</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-pathindexarray" href="#func-pathindexarray" aria-hidden="true">Path.IndexArray</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	<a id="user-content-func-pathget" href="#func-pathget" aria-hidden="true">Path.Get</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-func-pathset" href="#func-pathset" aria-hidden="true">Path.Set</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-pathmap" href="#func-pathmap" aria-hidden="true">Path.Map</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-stacklevel" href="#func-stacklevel" aria-hidden="true">StackLevel</a>
</td><td>
	<code>level</code>(nil|+Int)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	<a id="user-content-func-stacklevels" href="#func-stacklevels" aria-hidden="true">StackLevels</a>
</td><td>
	<code>level</code>(nil|+Int)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	<a id="user-content-func-upvalues" href="#func-upvalues" aria-hidden="true">UpValues</a>
</td><td>
	<code>func</code>((...)->(...)|+Int|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-upvaluesids" href="#func-upvaluesids" aria-hidden="true">UpValues.Ids</a>
</td><td>
	<code>func</code>((...)->(...)|+Int|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-upvaluesvalues" href="#func-upvaluesvalues" aria-hidden="true">UpValues.Values</a>
</td><td>
	<code>func</code>((...)->(...)|+Int|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-upvaluesnames" href="#func-upvaluesnames" aria-hidden="true">UpValues.Names</a>
</td><td>
	<code>func</code>((...)->(...)|+Int|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-upvaluesstacked" href="#func-upvaluesstacked" aria-hidden="true">UpValues.Stacked</a>
</td><td>
	<code>func</code>((...)->(...)|+Int|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-locals" href="#func-locals" aria-hidden="true">Locals</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-localsvalues" href="#func-localsvalues" aria-hidden="true">Locals.Values</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-localsnames" href="#func-localsnames" aria-hidden="true">Locals.Names</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-localsstacked" href="#func-localsstacked" aria-hidden="true">Locals.Stacked</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-entangledunion" href="#func-entangledunion" aria-hidden="true">Entangled.Union</a>
</td><td>
	...(table)
</td><td>
	<code>union</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-entangledunionadd" href="#func-entangledunionadd" aria-hidden="true">Entangled.Union.Add</a>
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-entangledunionsub" href="#func-entangledunionsub" aria-hidden="true">Entangled.Union.Sub</a>
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-entangledmap" href="#func-entangledmap" aria-hidden="true">Entangled.Map</a>
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	<a id="user-content-func-entangledmapunique" href="#func-entangledmapunique" aria-hidden="true">Entangled.Map.Unique</a>
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	<a id="user-content-func-context" href="#func-context" aria-hidden="true">Context</a>
</td><td>
	<code>prep</code>((<code>info</code>)->(...)), <code>post</code>((<code>info</code>)->(...))
</td><td>
	<code>context</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-contextdata" href="#func-contextdata" aria-hidden="true">Context.Data</a>
</td><td>
	<code>data</code>(table), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-contextmeta" href="#func-contextmeta" aria-hidden="true">Context.Meta</a>
</td><td>
	<code>object</code>, <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-contextcall" href="#func-contextcall" aria-hidden="true">Context.Call</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-func-contextenv" href="#func-contextenv" aria-hidden="true">Context.Env</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-contextwrap" href="#func-contextwrap" aria-hidden="true">Context.Wrap</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-contextwrapstatic" href="#func-contextwrapstatic" aria-hidden="true">Context.Wrap.Static</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-nodenew" href="#func-nodenew" aria-hidden="true">Node.New</a>
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-nodedatametanew" href="#func-nodedatametanew" aria-hidden="true">Node.Data.Meta.New</a>
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-nodedatametaget" href="#func-nodedatametaget" aria-hidden="true">Node.Data.Meta.Get</a>
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-nodedatametaset" href="#func-nodedatametaset" aria-hidden="true">Node.Data.Meta.Set</a>
</td><td>
	<code>object</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-nodedatacallnew" href="#func-nodedatacallnew" aria-hidden="true">Node.Data.Call.New</a>
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-func-nodedatacallget" href="#func-nodedatacallget" aria-hidden="true">Node.Data.Call.Get</a>
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-func-nodedatacallset" href="#func-nodedatacallset" aria-hidden="true">Node.Data.Call.Set</a>
</td><td>
	<code>object</code>(table|(...)->(...)), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-nodedataupvaluesnew" href="#func-nodedataupvaluesnew" aria-hidden="true">Node.Data.UpValues.New</a>
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-nodedataupvaluesget" href="#func-nodedataupvaluesget" aria-hidden="true">Node.Data.UpValues.Get</a>
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-nodedataupvaluesset" href="#func-nodedataupvaluesset" aria-hidden="true">Node.Data.UpValues.Set</a>
</td><td>
	
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-decorate" href="#func-decorate" aria-hidden="true">Decorate</a>
</td><td>
	<code>base</code>(Ref), <code>deco</code>((<code>base</code>(Ref))->(<code>post</code>(Ref))), <code>mod</code>(Mod)
</td><td>
	<code>post</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-decoratepop" href="#func-decoratepop" aria-hidden="true">Decorate.Pop</a>
</td><td>
	<code>object</code>(Ref)
</td><td>
	<code>base</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-decorateinject" href="#func-decorateinject" aria-hidden="true">Decorate.Inject</a>
</td><td>
	<code>base</code>(Ref), <code>deco</code>((<code>base</code>(Ref))->(<code>post</code>(Ref))), <code>mod</code>(Mod)
</td><td>
	<code>post</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-decorateeject" href="#func-decorateeject" aria-hidden="true">Decorate.Eject</a>
</td><td>
	<code>object</code>(Ref)
</td><td>
	<code>base</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-decoraterefresh" href="#func-decoraterefresh" aria-hidden="true">Decorate.Refresh</a>
</td><td>
	<code>base</code>(Ref)
</td><td>
	<code>refbase</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-wrap" href="#func-wrap" aria-hidden="true">Wrap</a>
</td><td>
	<code>base</code>((...)->(...)), <code>wrap</code>((<code>base</code>((...)->(...)),...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	<a id="user-content-func-override" href="#func-override" aria-hidden="true">Override</a>
</td><td>
	<code>base</code>(Ref), <code>value</code>(Ref), <code>mod</code>(Mod)
</td><td>
	<code>value</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-restore" href="#func-restore" aria-hidden="true">Restore</a>
</td><td>
	<code>base</code>(Ref)
</td><td>
	<code>refbase</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-overriden" href="#func-overriden" aria-hidden="true">Overriden</a>
</td><td>
	<code>object</code>(Ref)
</td><td>
	<code>value</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-original" href="#func-original" aria-hidden="true">Original</a>
</td><td>
	<code>object</code>(Ref)
</td><td>
	<code>value</code>(Ref)
</td></tr><tr><td>
	<a id="user-content-func-referfunction" href="#func-referfunction" aria-hidden="true">ReferFunction</a>
</td><td>
	<code>get</code>(()->(<code>obj</code>))
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	<a id="user-content-func-refertable" href="#func-refertable" aria-hidden="true">ReferTable</a>
</td><td>
	<code>get</code>(()->(<code>obj</code>))
</td><td>
	<code>table</code>(*table)
</td></tr></table>