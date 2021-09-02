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

Base lua types:    
* nil, boolean, number, string, thread, userdata    
* table (with [KEYTYPES] and {VALUETYPES})     
* function (shown as type (ARGUMENTS)->(RETURNS))    

Extra types defined for greater specificity:
* ~nil: anything that isn't nil    
* *table: a table with a modified metatable
* Int: ...-2,-1,0,-1,2... (integers)
* +Int: 1,2,3... (positive integers)
* Array: tables with only Natural keys and all such keys between 1 and #table inclusive are not nil   
* Path: String keys joined by single periods to mimic the shape of nested table fields   
* Mod: A table registered as a mod, produced by ModUtil.Mod.Register   
* File: file userdata (used by the io package)
* Button, Obstacle, Screen, Screen.Component: Hades specific objects   

## Interface

<table><tr><td>
	<a id="user-content-tables-modsdata" href="#tables-modsdata" aria-hidden="true">Mods.Data</a>
</td><td colspan="2">
	Map from mod path to mod object for registered mods
</td></tr><tr><td>
	<a id="user-content-tables-modsinverse" href="#tables-modsinverse" aria-hidden="true">Mods.Inverse</a>
</td><td colspan="2">
	Map from mod object to mod path for registered mods
</td></tr></table><table><tr><td>
	<a id="user-content-functions-proxy" href="#functions-proxy" aria-hidden="true">Proxy</a>
</td><td>
	<code>data</code>(table), <code>meta</code>(nil|table)
</td><td>
	<code>proxy</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-raw" href="#functions-raw" aria-hidden="true">Raw</a>
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-callable" href="#functions-callable" aria-hidden="true">Callable</a>
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>callable</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-callableget" href="#functions-callableget" aria-hidden="true">Callable.Get</a>
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-callableset" href="#functions-callableset" aria-hidden="true">Callable.Set</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>parent</code>(nil|*table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-callablemap" href="#functions-callablemap" aria-hidden="true">Callable.Map</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>parent</code>(nil|*table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-callablefuncget" href="#functions-callablefuncget" aria-hidden="true">Callable.Func.Get</a>
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-callablefuncset" href="#functions-callablefuncset" aria-hidden="true">Callable.Func.Set</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-callablefuncmap" href="#functions-callablefuncmap" aria-hidden="true">Callable.Func.Map</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-argsmap" href="#functions-argsmap" aria-hidden="true">Args.Map</a>
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-functions-argstake" href="#functions-argstake" aria-hidden="true">Args.Take</a>
</td><td>
	<code>n</code>(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-functions-argsdrop" href="#functions-argsdrop" aria-hidden="true">Args.Drop</a>
</td><td>
	<code>n</code>(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-functions-tablemap" href="#functions-tablemap" aria-hidden="true">Table.Map</a>
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	<code>out</code>(tbl)
</td></tr><tr><td>
	<a id="user-content-functions-tablemutate" href="#functions-tablemutate" aria-hidden="true">Table.Mutate</a>
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-tablereplace" href="#functions-tablereplace" aria-hidden="true">Table.Replace</a>
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-tableunkeyed" href="#functions-tableunkeyed" aria-hidden="true">Table.UnKeyed</a>
</td><td>
	<code>in</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-stringjoin" href="#functions-stringjoin" aria-hidden="true">String.Join</a>
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-stringchunk" href="#functions-stringchunk" aria-hidden="true">String.Chunk</a>
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(Natural), <code>maxChunks</code>(Natural)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	<a id="user-content-functions-tostring" href="#functions-tostring" aria-hidden="true">ToString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringaddress" href="#functions-tostringaddress" aria-hidden="true">ToString.Address</a>
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringstatic" href="#functions-tostringstatic" aria-hidden="true">ToString.Static</a>
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringvalue" href="#functions-tostringvalue" aria-hidden="true">ToString.Value</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringkey" href="#functions-tostringkey" aria-hidden="true">ToString.Key</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringtablekeys" href="#functions-tostringtablekeys" aria-hidden="true">ToString.TableKeys</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringshallow" href="#functions-tostringshallow" aria-hidden="true">ToString.Shallow</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringdeep" href="#functions-tostringdeep" aria-hidden="true">ToString.Deep</a>
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringdeepnonamespaces" href="#functions-tostringdeepnonamespaces" aria-hidden="true">ToString.Deep.NoNamespaces</a>
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tostringdeepnamespaces" href="#functions-tostringdeepnamespaces" aria-hidden="true">ToString.Deep.Namespaces</a>
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-print" href="#functions-print" aria-hidden="true">Print</a>
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printtofile" href="#functions-printtofile" aria-hidden="true">Print.ToFile</a>
</td><td>
	<code>file</code>(string|File), ...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printdebug" href="#functions-printdebug" aria-hidden="true">Print.Debug</a>
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printtraceback" href="#functions-printtraceback" aria-hidden="true">Print.Traceback</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printdebuginfo" href="#functions-printdebuginfo" aria-hidden="true">Print.DebugInfo</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printnamespaces" href="#functions-printnamespaces" aria-hidden="true">Print.Namespaces</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printvariables" href="#functions-printvariables" aria-hidden="true">Print.Variables</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-debugcall" href="#functions-debugcall" aria-hidden="true">DebugCall</a>
</td><td>
	<code>func</code>((...)->(...)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-functions-arrayslice" href="#functions-arrayslice" aria-hidden="true">Array.Slice</a>
</td><td>
	<code>state</code>(Array), <code>start</code>(Integer|nil), <code>stop</code>(Integer|nil), <code>step</code>(Integer|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	<a id="user-content-functions-arraycopy" href="#functions-arraycopy" aria-hidden="true">Array.Copy</a>
</td><td>
	<code>data</code>(Array)
</td><td>
	<code>copy</code>(Array)
</td></tr><tr><td>
	<a id="user-content-functions-arrayjoin" href="#functions-arrayjoin" aria-hidden="true">Array.Join</a>
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	<a id="user-content-functions-tablecopy" href="#functions-tablecopy" aria-hidden="true">Table.Copy</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-tablecopydeep" href="#functions-tablecopydeep" aria-hidden="true">Table.Copy.Deep</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-tableclear" href="#functions-tableclear" aria-hidden="true">Table.Clear</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-tabletranspose" href="#functions-tabletranspose" aria-hidden="true">Table.Transpose</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>flipped</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-tableflip" href="#functions-tableflip" aria-hidden="true">Table.Flip</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-tablenilmerge" href="#functions-tablenilmerge" aria-hidden="true">Table.NilMerge</a>
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-tablemerge" href="#functions-tablemerge" aria-hidden="true">Table.Merge</a>
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-indexarrayget" href="#functions-indexarrayget" aria-hidden="true">IndexArray.Get</a>
</td><td>
	<code>base</code>(table), <code>index</code>(table)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-functions-indexarrayset" href="#functions-indexarrayset" aria-hidden="true">IndexArray.Set</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-indexarraymap" href="#functions-indexarraymap" aria-hidden="true">IndexArray.Map</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-pathjoin" href="#functions-pathjoin" aria-hidden="true">Path.Join</a>
</td><td>
	...(Path)
</td><td>
	<code>path</code>(Path)
</td></tr><tr><td>
	<a id="user-content-functions-pathmap" href="#functions-pathmap" aria-hidden="true">Path.Map</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-pathindexarray" href="#functions-pathindexarray" aria-hidden="true">Path.IndexArray</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	<a id="user-content-functions-pathget" href="#functions-pathget" aria-hidden="true">Path.Get</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-functions-pathset" href="#functions-pathset" aria-hidden="true">Path.Set</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-pathmap" href="#functions-pathmap" aria-hidden="true">Path.Map</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-stacklevel" href="#functions-stacklevel" aria-hidden="true">StackLevel</a>
</td><td>
	<code>level</code>(nil|Natural)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	<a id="user-content-functions-stacklevels" href="#functions-stacklevels" aria-hidden="true">StackLevels</a>
</td><td>
	<code>level</code>(nil|Natural)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	<a id="user-content-functions-upvalues" href="#functions-upvalues" aria-hidden="true">UpValues</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-upvaluesids" href="#functions-upvaluesids" aria-hidden="true">UpValues.Ids</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-upvaluesvalues" href="#functions-upvaluesvalues" aria-hidden="true">UpValues.Values</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-upvaluesnames" href="#functions-upvaluesnames" aria-hidden="true">UpValues.Names</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-upvaluesstacked" href="#functions-upvaluesstacked" aria-hidden="true">UpValues.Stacked</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-locals" href="#functions-locals" aria-hidden="true">Locals</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-localsvalues" href="#functions-localsvalues" aria-hidden="true">Locals.Values</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-localsnames" href="#functions-localsnames" aria-hidden="true">Locals.Names</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-localsstacked" href="#functions-localsstacked" aria-hidden="true">Locals.Stacked</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-entangledunion" href="#functions-entangledunion" aria-hidden="true">Entangled.Union</a>
</td><td>
	...(table)
</td><td>
	<code>union</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-entangledunionadd" href="#functions-entangledunionadd" aria-hidden="true">Entangled.Union.Add</a>
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-entangledunionsub" href="#functions-entangledunionsub" aria-hidden="true">Entangled.Union.Sub</a>
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-entangledmap" href="#functions-entangledmap" aria-hidden="true">Entangled.Map</a>
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	<a id="user-content-functions-entangledmapunique" href="#functions-entangledmapunique" aria-hidden="true">Entangled.Map.Unique</a>
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	<a id="user-content-functions-context" href="#functions-context" aria-hidden="true">Context</a>
</td><td>
	<code>prep</code>((<code>info</code>)->(...)), <code>post</code>((<code>info</code>)->(...))
</td><td>
	<code>context</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-contextdata" href="#functions-contextdata" aria-hidden="true">Context.Data</a>
</td><td>
	<code>data</code>(table), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-contextmeta" href="#functions-contextmeta" aria-hidden="true">Context.Meta</a>
</td><td>
	<code>object</code>, <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-contextcall" href="#functions-contextcall" aria-hidden="true">Context.Call</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-contextwrap" href="#functions-contextwrap" aria-hidden="true">Context.Wrap</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-contextwrapstatic" href="#functions-contextwrapstatic" aria-hidden="true">Context.Wrap.Static</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-nodenew" href="#functions-nodenew" aria-hidden="true">Node.New</a>
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-nodedatametanew" href="#functions-nodedatametanew" aria-hidden="true">Node.Data.Meta.New</a>
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-nodedatametaget" href="#functions-nodedatametaget" aria-hidden="true">Node.Data.Meta.Get</a>
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-nodedatametaset" href="#functions-nodedatametaset" aria-hidden="true">Node.Data.Meta.Set</a>
</td><td>
	<code>object</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-nodedatacallnew" href="#functions-nodedatacallnew" aria-hidden="true">Node.Data.Call.New</a>
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-nodedatacallget" href="#functions-nodedatacallget" aria-hidden="true">Node.Data.Call.Get</a>
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-nodedatacallset" href="#functions-nodedatacallset" aria-hidden="true">Node.Data.Call.Set</a>
</td><td>
	<code>object</code>(table|(...)->(...)), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-nodedataupvaluesnew" href="#functions-nodedataupvaluesnew" aria-hidden="true">Node.Data.UpValues.New</a>
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-nodedataupvaluesget" href="#functions-nodedataupvaluesget" aria-hidden="true">Node.Data.UpValues.Get</a>
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-nodedataupvaluesset" href="#functions-nodedataupvaluesset" aria-hidden="true">Node.Data.UpValues.Set</a>
</td><td>
	
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-decorate" href="#functions-decorate" aria-hidden="true">Decorate</a>
</td><td>
	<code>base</code>, <code>deco</code>((<code>base</code>)->(<code>post</code>)), <code>mod</code>(Mod)
</td><td>
	<code>post</code>
</td></tr><tr><td>
	<a id="user-content-functions-wrap" href="#functions-wrap" aria-hidden="true">Wrap</a>
</td><td>
	<code>base</code>, <code>wrap</code>((<code>base</code>,...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-decoratepop" href="#functions-decoratepop" aria-hidden="true">Decorate.Pop</a>
</td><td>
	<code>object</code>
</td><td>
	<code>base</code>
</td></tr><tr><td>
	<a id="user-content-functions-decoraterefresh" href="#functions-decoraterefresh" aria-hidden="true">Decorate.Refresh</a>
</td><td>
	<code>base</code>
</td><td>
	<code>refbase</code>
</td></tr><tr><td>
	<a id="user-content-functions-override" href="#functions-override" aria-hidden="true">Override</a>
</td><td>
	<code>base</code>, <code>value</code>, <code>mod</code>(Mod)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-functions-restore" href="#functions-restore" aria-hidden="true">Restore</a>
</td><td>
	<code>base</code>
</td><td>
	<code>refbase</code>
</td></tr><tr><td>
	<a id="user-content-functions-overriden" href="#functions-overriden" aria-hidden="true">Overriden</a>
</td><td>
	<code>object</code>
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-functions-original" href="#functions-original" aria-hidden="true">Original</a>
</td><td>
	<code>object</code>
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-functions-referfunction" href="#functions-referfunction" aria-hidden="true">ReferFunction</a>
</td><td>
	<code>get</code>((...)->(<code>obj</code>)), ...
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	<a id="user-content-functions-refertable" href="#functions-refertable" aria-hidden="true">ReferTable</a>
</td><td>
	<code>get</code>((...)->(<code>obj</code>)), ...
</td><td>
	<code>table</code>(*table)
</td></tr></table>