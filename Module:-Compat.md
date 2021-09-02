This module contains a namespace of deprecated or refactored interfaces.

The members of this module are accessible from the ModUtil.Compat table directly, but also from the ModUtil table as well.
This way old mods using this outdated interface will not immediately break in most cases.

<table><tr><td>
	<a id="user-content-registermod" href="#registermod" aria-hidden="true">RegisterMod</a>
</td><td>
	<code>modName</code>(string) ~ <code>parent</code>(nil|table)
</td><td>
	<code>mod</code>(Mod)
</td></tr><tr><td>
	<a id="user-content-valuestring" href="#valuestring" aria-hidden="true">ValueString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-keystring" href="#keystring" aria-hidden="true">KeyString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-tablekeysstring" href="#tablekeysstring" aria-hidden="true">TableKeysString</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-toshallowstring" href="#toshallowstring" aria-hidden="true">ToShallowString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-todeepstring" href="#todeepstring" aria-hidden="true">ToDeepString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-todeepnonamespacesstring" href="#todeepnonamespacesstring" aria-hidden="true">ToDeepNoNamespacesString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-todeepnamespacesstring" href="#todeepnamespacesstring" aria-hidden="true">ToDeepNamespacesString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-joinstrings" href="#joinstrings" aria-hidden="true">JoinStrings</a>
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	<a id="user-content-chunktext" href="#chunktext" aria-hidden="true">ChunkText</a>
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(Natural), <code>maxChunks</code>(Natural)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	<a id="user-content-replacetable" href="#replacetable" aria-hidden="true">ReplaceTable</a>
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-isunkeyed" href="#isunkeyed" aria-hidden="true">IsUnKeyed</a>
</td><td>
	<code>in</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-printtofile" href="#printtofile" aria-hidden="true">PrintToFile</a>
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-debugprint" href="#debugprint" aria-hidden="true">DebugPrint</a>
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printtraceback" href="#printtraceback" aria-hidden="true">PrintTraceback</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printnamespaces" href="#printnamespaces" aria-hidden="true">PrintNamespaces</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-printvariables" href="#printvariables" aria-hidden="true">PrintVariables</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-slice" href="#slice" aria-hidden="true">Slice</a>
</td><td>
	<code>state</code>(Array), <code>start</code>(Integer|nil), <code>stop</code>(Integer|nil), <code>step</code>(Integer|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	<a id="user-content-newtable" href="#newtable" aria-hidden="true">NewTable</a>
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	<a id="user-content-safeget" href="#safeget" aria-hidden="true">SafeGet</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-safeset" href="#safeset" aria-hidden="true">SafeSet</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-mapniltable" href="#mapniltable" aria-hidden="true">MapNilTable</a>
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-mapsettable" href="#mapsettable" aria-hidden="true">MapSetTable</a>
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-joinindexarrays" href="#joinindexarrays" aria-hidden="true">JoinIndexArrays</a>
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	<a id="user-content-pathtoindexarray" href="#pathtoindexarray" aria-hidden="true">PathToIndexArray</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	<a id="user-content-pathget" href="#pathget" aria-hidden="true">PathGet</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-pathset" href="#pathset" aria-hidden="true">PathSet</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-wrapfunction" href="#wrapfunction" aria-hidden="true">WrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>wrap</code>((<code>base</code>,...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-rewrapfunction" href="#rewrapfunction" aria-hidden="true">RewrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-unwrapfunction" href="#unwrapfunction" aria-hidden="true">UnwrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-wrapbasefunction" href="#wrapbasefunction" aria-hidden="true">WrapBaseFunction</a>
</td><td>
	<code>path</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-rewrapbasefunction" href="#rewrapbasefunction" aria-hidden="true">RewrapBaseFunction</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-unwrapbasefunction" href="#unwrapbasefunction" aria-hidden="true">UnwrapBaseFunction</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-baseoverride" href="#baseoverride" aria-hidden="true">BaseOverride</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-getoriginalvalue" href="#getoriginalvalue" aria-hidden="true">GetOriginalValue</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-getoriginalbasevalue" href="#getoriginalbasevalue" aria-hidden="true">GetOriginalBaseValue</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-rawinterface" href="#rawinterface" aria-hidden="true">RawInterface</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	<a id="user-content-mapvars" href="#mapvars" aria-hidden="true">MapVars</a>
</td><td>
	<code>map</code>((in)->(out)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-stackedupvalues" href="#stackedupvalues" aria-hidden="true">StackedUpValues</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-stackedlocals" href="#stackedlocals" aria-hidden="true">StackedLocals</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-localvalues" href="#localvalues" aria-hidden="true">LocalValues</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-localnames" href="#localnames" aria-hidden="true">LocalNames</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-getbasebottomupvalues" href="#getbasebottomupvalues" aria-hidden="true">GetBaseBottomUpValues</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-maptable" href="#maptable" aria-hidden="true">MapTable</a>
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), <code>data</code>(table)
</td><td>
	<code>mapped</code>(table)
</td></tr><tr><td>
	<a id="user-content-wrapwithinfunction" href="#wrapwithinfunction" aria-hidden="true">WrapWithinFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>env</code>(Array), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-wrapbasewithinfunction" href="#wrapbasewithinfunction" aria-hidden="true">WrapBaseWithinFunction</a>
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-baseoverridewithinfunction" href="#baseoverridewithinfunction" aria-hidden="true">BaseOverrideWithinFunction</a>
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>value</code>, <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr></table>