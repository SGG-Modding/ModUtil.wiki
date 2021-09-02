This module contains a namespace of deprecated or refactored interfaces.

The members of this module are accessible from the ModUtil.Compat table directly, but also from the ModUtil table as well.
This way old mods using this outdated interface will not immediately break in most cases.

<table><tr><td>
	RegisterMod
</td><td>
	<code>modName</code>(string) ~ <code>parent</code>(nil|table)
</td><td>
	<code>mod</code>(Mod)
</td></tr><tr><td>
	ValueString
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	KeyString
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	TableKeysString
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToShallowString
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToDeepString
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToDeepNoNamespacesString
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	ToDeepNamespacesString
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	JoinStrings
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	ChunkText
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(Natural), <code>maxChunks</code>(Natural)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	ReplaceTable
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	IsUnKeyed
</td><td>
	<code>in</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	PrintToFile
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	DebugPrint
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	PrintTraceback
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	PrintNamespaces
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	PrintVariables
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	Slice
</td><td>
	<code>state</code>(Array), <code>start</code>(Integer|nil), <code>stop</code>(Integer|nil), <code>step</code>(Integer|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	NewTable
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	SafeGet
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	SafeSet
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	MapNilTable
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	MapSetTable
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	JoinIndexArrays
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	PathToIndexArray
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	PathGet
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	PathSet
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	WrapFunction
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>wrap</code>((<code>base</code>,...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	RewrapFunction
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	UnwrapFunction
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	WrapBaseFunction
</td><td>
	<code>path</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	RewrapBaseFunction
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	UnwrapBaseFunction
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	BaseOverride
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	GetOriginalValue
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	GetOriginalBaseValue
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	RawInterface
</td><td>
	<code>object</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	MapVars
</td><td>
	<code>map</code>((in)->(out)), ...
</td><td>
	...
</td></tr><tr><td>
	StackedUpValues
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	StackedLocals
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	LocalValues
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	LocalNames
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	GetBaseBottomUpValues
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	MapTable
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), <code>data</code>(table)
</td><td>
	<code>mapped</code>(table)
</td></tr><tr><td>
	WrapWithinFunction
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>env</code>(Array), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	WrapBaseWithinFunction
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	BaseOverrideWithinFunction
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>value</code>, <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr></table>