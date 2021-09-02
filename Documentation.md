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
	<a id="user-content-raw" href="#raw" aria-hidden="true">Raw</a>
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	<a id="user-content-callable" href="#callable" aria-hidden="true">Callable</a>
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>callable</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-callableget" href="#callableget" aria-hidden="true">Callable.Get</a>
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-callableset" href="#callableset" aria-hidden="true">Callable.Set</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>parent</code>(nil|*table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-callablemap" href="#callablemap" aria-hidden="true">Callable.Map</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>parent</code>(nil|*table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-callablefuncget" href="#callablefuncget" aria-hidden="true">Callable.Func.Get</a>
</td><td>
	<code>obj</code>(table|((...)->(...)))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-callablefuncset" href="#callablefuncset" aria-hidden="true">Callable.Func.Set</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-callablefuncmap" href="#callablefuncmap" aria-hidden="true">Callable.Func.Map</a>
</td><td>
	<code>obj</code>(table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-argsmap" href="#argsmap" aria-hidden="true">Args.Map</a>
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-argstake" href="#argstake" aria-hidden="true">Args.Take</a>
</td><td>
	<code>n</code>(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-argsdrop" href="#argsdrop" aria-hidden="true">Args.Drop</a>
</td><td>
	<code>n</code>(Natural), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-tablemap" href="#tablemap" aria-hidden="true">Table.Map</a>
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	<code>out</code>(tbl)
</td></tr><tr><td>
	<a id="user-content-tablemutate" href="#tablemutate" aria-hidden="true">Table.Mutate</a>
</td><td>
	<code>tbl</code>(table), <code>map</code>((in)->(out))
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-tablereplace" href="#tablereplace" aria-hidden="true">Table.Replace</a>
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-tableunkeyed" href="#tableunkeyed" aria-hidden="true">Table.UnKeyed</a>
</td><td>
	<code>in</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-stringjoin" href="#stringjoin" aria-hidden="true">String.Join</a>
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	<a id="user-content-stringchunk" href="#stringchunk" aria-hidden="true">String.Chunk</a>
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(Natural), <code>maxChunks</code>(Natural)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	<a id="user-content-tostring" href="#tostring" aria-hidden="true">ToString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringaddress" href="#tostringaddress" aria-hidden="true">ToString.Address</a>
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringstatic" href="#tostringstatic" aria-hidden="true">ToString.Static</a>
</td><td>
	<code>object</code>(table|(...)->(...)|thread|userdata)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringvalue" href="#tostringvalue" aria-hidden="true">ToString.Value</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringkey" href="#tostringkey" aria-hidden="true">ToString.Key</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringtablekeys" href="#tostringtablekeys" aria-hidden="true">ToString.TableKeys</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringshallow" href="#tostringshallow" aria-hidden="true">ToString.Shallow</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringdeep" href="#tostringdeep" aria-hidden="true">ToString.Deep</a>
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringdeepnonamespaces" href="#tostringdeepnonamespaces" aria-hidden="true">ToString.Deep.NoNamespaces</a>
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tostringdeepnamespaces" href="#tostringdeepnamespaces" aria-hidden="true">ToString.Deep.Namespaces</a>
</td><td>
	<code>object</code>, <code>seen</code>(nil|table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-print" href="#print" aria-hidden="true">Print</a>
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printtofile" href="#printtofile" aria-hidden="true">Print.ToFile</a>
</td><td>
	<code>file</code>(string|File), ...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printdebug" href="#printdebug" aria-hidden="true">Print.Debug</a>
</td><td>
	...
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printtraceback" href="#printtraceback" aria-hidden="true">Print.Traceback</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printdebuginfo" href="#printdebuginfo" aria-hidden="true">Print.DebugInfo</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printnamespaces" href="#printnamespaces" aria-hidden="true">Print.Namespaces</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printvariables" href="#printvariables" aria-hidden="true">Print.Variables</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-debugcall" href="#debugcall" aria-hidden="true">DebugCall</a>
</td><td>
	<code>func</code>((...)->(...)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-arrayslice" href="#arrayslice" aria-hidden="true">Array.Slice</a>
</td><td>
	<code>state</code>(Array), <code>start</code>(Integer|nil), <code>stop</code>(Integer|nil), <code>step</code>(Integer|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	<a id="user-content-arraycopy" href="#arraycopy" aria-hidden="true">Array.Copy</a>
</td><td>
	<code>data</code>(Array)
</td><td>
	<code>copy</code>(Array)
</td></tr><tr><td>
	<a id="user-content-arrayjoin" href="#arrayjoin" aria-hidden="true">Array.Join</a>
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	<a id="user-content-tablecopy" href="#tablecopy" aria-hidden="true">Table.Copy</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	<a id="user-content-tablecopydeep" href="#tablecopydeep" aria-hidden="true">Table.Copy.Deep</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>copy</code>(table)
</td></tr><tr><td>
	<a id="user-content-tableclear" href="#tableclear" aria-hidden="true">Table.Clear</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	<a id="user-content-tabletranspose" href="#tabletranspose" aria-hidden="true">Table.Transpose</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>flipped</code>(table)
</td></tr><tr><td>
	<a id="user-content-tableflip" href="#tableflip" aria-hidden="true">Table.Flip</a>
</td><td>
	<code>data</code>(table)
</td><td>
	<code>data</code>(table)
</td></tr><tr><td>
	<a id="user-content-tablenilmerge" href="#tablenilmerge" aria-hidden="true">Table.NilMerge</a>
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-tablemerge" href="#tablemerge" aria-hidden="true">Table.Merge</a>
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-indexarrayget" href="#indexarrayget" aria-hidden="true">IndexArray.Get</a>
</td><td>
	<code>base</code>(table), <code>index</code>(table)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-indexarrayset" href="#indexarrayset" aria-hidden="true">IndexArray.Set</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-indexarraymap" href="#indexarraymap" aria-hidden="true">IndexArray.Map</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-pathjoin" href="#pathjoin" aria-hidden="true">Path.Join</a>
</td><td>
	...(Path)
</td><td>
	<code>path</code>(Path)
</td></tr><tr><td>
	<a id="user-content-pathmap" href="#pathmap" aria-hidden="true">Path.Map</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-pathindexarray" href="#pathindexarray" aria-hidden="true">Path.IndexArray</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	<a id="user-content-pathget" href="#pathget" aria-hidden="true">Path.Get</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-pathset" href="#pathset" aria-hidden="true">Path.Set</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-pathmap" href="#pathmap" aria-hidden="true">Path.Map</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-stacklevel" href="#stacklevel" aria-hidden="true">StackLevel</a>
</td><td>
	<code>level</code>(nil|Natural)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	<a id="user-content-stacklevels" href="#stacklevels" aria-hidden="true">StackLevels</a>
</td><td>
	<code>level</code>(nil|Natural)
</td><td>
	<code>info</code>(nil|*table)
</td></tr><tr><td>
	<a id="user-content-upvalues" href="#upvalues" aria-hidden="true">UpValues</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-upvaluesids" href="#upvaluesids" aria-hidden="true">UpValues.Ids</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-upvaluesvalues" href="#upvaluesvalues" aria-hidden="true">UpValues.Values</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-upvaluesnames" href="#upvaluesnames" aria-hidden="true">UpValues.Names</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-upvaluesstacked" href="#upvaluesstacked" aria-hidden="true">UpValues.Stacked</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-locals" href="#locals" aria-hidden="true">Locals</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-localsvalues" href="#localsvalues" aria-hidden="true">Locals.Values</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-localsnames" href="#localsnames" aria-hidden="true">Locals.Names</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-localsstacked" href="#localsstacked" aria-hidden="true">Locals.Stacked</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-entangledunion" href="#entangledunion" aria-hidden="true">Entangled.Union</a>
</td><td>
	...(table)
</td><td>
	<code>union</code>(*table)
</td></tr><tr><td>
	<a id="user-content-entangledunionadd" href="#entangledunionadd" aria-hidden="true">Entangled.Union.Add</a>
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-entangledunionsub" href="#entangledunionsub" aria-hidden="true">Entangled.Union.Sub</a>
</td><td>
	<code>union</code>(*table), ...(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-entangledmap" href="#entangledmap" aria-hidden="true">Entangled.Map</a>
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	<a id="user-content-entangledmapunique" href="#entangledmapunique" aria-hidden="true">Entangled.Map.Unique</a>
</td><td>
	
</td><td>
	<code>pair</code>(table{*table})
</td></tr><tr><td>
	<a id="user-content-context" href="#context" aria-hidden="true">Context</a>
</td><td>
	<code>prep</code>((<code>info</code>)->(...)), <code>post</code>((<code>info</code>)->(...))
</td><td>
	<code>context</code>(*table)
</td></tr><tr><td>
	<a id="user-content-contextdata" href="#contextdata" aria-hidden="true">Context.Data</a>
</td><td>
	<code>data</code>(table), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-contextmeta" href="#contextmeta" aria-hidden="true">Context.Meta</a>
</td><td>
	<code>object</code>, <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-contextcall" href="#contextcall" aria-hidden="true">Context.Call</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->())
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-contextwrap" href="#contextwrap" aria-hidden="true">Context.Wrap</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-contextwrapstatic" href="#contextwrapstatic" aria-hidden="true">Context.Wrap.Static</a>
</td><td>
	<code>func</code>((...)->(...)), <code>context</code>(()->()), <code>mod</code>(Mod)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-nodenew" href="#nodenew" aria-hidden="true">Node.New</a>
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	<a id="user-content-nodedatametanew" href="#nodedatametanew" aria-hidden="true">Node.Data.Meta.New</a>
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	<a id="user-content-nodedatametaget" href="#nodedatametaget" aria-hidden="true">Node.Data.Meta.Get</a>
</td><td>
	<code>object</code>
</td><td>
	<code>meta</code>(table)
</td></tr><tr><td>
	<a id="user-content-nodedatametaset" href="#nodedatametaset" aria-hidden="true">Node.Data.Meta.Set</a>
</td><td>
	<code>object</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-nodedatacallnew" href="#nodedatacallnew" aria-hidden="true">Node.Data.Call.New</a>
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-nodedatacallget" href="#nodedatacallget" aria-hidden="true">Node.Data.Call.Get</a>
</td><td>
	<code>object</code>(table|(...)->(...))
</td><td>
	<code>parent</code>(nil|table), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td></tr><tr><td>
	<a id="user-content-nodedatacallset" href="#nodedatacallset" aria-hidden="true">Node.Data.Call.Set</a>
</td><td>
	<code>object</code>(table|(...)->(...)), <code>func</code>(nil|(<code>self</code>,...)->(...))
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-nodedataupvaluesnew" href="#nodedataupvaluesnew" aria-hidden="true">Node.Data.UpValues.New</a>
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-nodedataupvaluesget" href="#nodedataupvaluesget" aria-hidden="true">Node.Data.UpValues.Get</a>
</td><td>
	<code>func</code>((...)->(...)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-nodedataupvaluesset" href="#nodedataupvaluesset" aria-hidden="true">Node.Data.UpValues.Set</a>
</td><td>
	
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-decorate" href="#decorate" aria-hidden="true">Decorate</a>
</td><td>
	<code>base</code>, <code>deco</code>((<code>base</code>)->(<code>post</code>)), <code>mod</code>(Mod)
</td><td>
	<code>post</code>
</td></tr><tr><td>
	<a id="user-content-wrap" href="#wrap" aria-hidden="true">Wrap</a>
</td><td>
	<code>base</code>, <code>wrap</code>((<code>base</code>,...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	<a id="user-content-decoratepop" href="#decoratepop" aria-hidden="true">Decorate.Pop</a>
</td><td>
	<code>object</code>
</td><td>
	<code>base</code>
</td></tr><tr><td>
	<a id="user-content-decoraterefresh" href="#decoraterefresh" aria-hidden="true">Decorate.Refresh</a>
</td><td>
	<code>base</code>
</td><td>
	<code>refbase</code>
</td></tr><tr><td>
	<a id="user-content-override" href="#override" aria-hidden="true">Override</a>
</td><td>
	<code>base</code>, <code>value</code>, <code>mod</code>(Mod)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-restore" href="#restore" aria-hidden="true">Restore</a>
</td><td>
	<code>base</code>
</td><td>
	<code>refbase</code>
</td></tr><tr><td>
	<a id="user-content-overriden" href="#overriden" aria-hidden="true">Overriden</a>
</td><td>
	<code>object</code>
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-original" href="#original" aria-hidden="true">Original</a>
</td><td>
	<code>object</code>
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-referfunction" href="#referfunction" aria-hidden="true">ReferFunction</a>
</td><td>
	<code>get</code>((...)->(<code>obj</code>)), ...
</td><td>
	<code>func</code>((...)->(...))
</td></tr><tr><td>
	<a id="user-content-refertable" href="#refertable" aria-hidden="true">ReferTable</a>
</td><td>
	<code>get</code>((...)->(<code>obj</code>)), ...
</td><td>
	<code>table</code>(*table)
</td></tr></table>