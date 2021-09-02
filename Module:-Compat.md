This module contains a namespace of deprecated or refactored interfaces.

The members of this module are accessible from the ModUtil.Compat table directly, but also from the ModUtil table as well.
This way old mods using this outdated interface will not immediately break in most cases.

<table><tr><td>
	<a id="user-content-functions-registermod" href="#functions-registermod" aria-hidden="true">RegisterMod</a>
</td><td>
	<code>modName</code>(string) ~ <code>parent</code>(nil|table)
</td><td>
	<code>mod</code>(Mod)
</td></tr><tr><td>
	<a id="user-content-functions-valuestring" href="#functions-valuestring" aria-hidden="true">ValueString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-keystring" href="#functions-keystring" aria-hidden="true">KeyString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-tablekeysstring" href="#functions-tablekeysstring" aria-hidden="true">TableKeysString</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-toshallowstring" href="#functions-toshallowstring" aria-hidden="true">ToShallowString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-todeepstring" href="#functions-todeepstring" aria-hidden="true">ToDeepString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-todeepnonamespacesstring" href="#functions-todeepnonamespacesstring" aria-hidden="true">ToDeepNoNamespacesString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-todeepnamespacesstring" href="#functions-todeepnamespacesstring" aria-hidden="true">ToDeepNamespacesString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-joinstrings" href="#functions-joinstrings" aria-hidden="true">JoinStrings</a>
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	<a id="user-content-functions-chunktext" href="#functions-chunktext" aria-hidden="true">ChunkText</a>
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(Natural), <code>maxChunks</code>(Natural)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	<a id="user-content-functions-replacetable" href="#functions-replacetable" aria-hidden="true">ReplaceTable</a>
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-isunkeyed" href="#functions-isunkeyed" aria-hidden="true">IsUnKeyed</a>
</td><td>
	<code>in</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-printtofile" href="#functions-printtofile" aria-hidden="true">PrintToFile</a>
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-debugprint" href="#functions-debugprint" aria-hidden="true">DebugPrint</a>
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printtraceback" href="#functions-printtraceback" aria-hidden="true">PrintTraceback</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printnamespaces" href="#functions-printnamespaces" aria-hidden="true">PrintNamespaces</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-printvariables" href="#functions-printvariables" aria-hidden="true">PrintVariables</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-functions-slice" href="#functions-slice" aria-hidden="true">Slice</a>
</td><td>
	<code>state</code>(Array), <code>start</code>(Integer|nil), <code>stop</code>(Integer|nil), <code>step</code>(Integer|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	<a id="user-content-functions-newtable" href="#functions-newtable" aria-hidden="true">NewTable</a>
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-safeget" href="#functions-safeget" aria-hidden="true">SafeGet</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-functions-safeset" href="#functions-safeset" aria-hidden="true">SafeSet</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-mapniltable" href="#functions-mapniltable" aria-hidden="true">MapNilTable</a>
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-mapsettable" href="#functions-mapsettable" aria-hidden="true">MapSetTable</a>
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-joinindexarrays" href="#functions-joinindexarrays" aria-hidden="true">JoinIndexArrays</a>
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	<a id="user-content-functions-pathtoindexarray" href="#functions-pathtoindexarray" aria-hidden="true">PathToIndexArray</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	<a id="user-content-functions-pathget" href="#functions-pathget" aria-hidden="true">PathGet</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-functions-pathset" href="#functions-pathset" aria-hidden="true">PathSet</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-wrapfunction" href="#functions-wrapfunction" aria-hidden="true">WrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>wrap</code>((<code>base</code>,...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-rewrapfunction" href="#functions-rewrapfunction" aria-hidden="true">RewrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-unwrapfunction" href="#functions-unwrapfunction" aria-hidden="true">UnwrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-wrapbasefunction" href="#functions-wrapbasefunction" aria-hidden="true">WrapBaseFunction</a>
</td><td>
	<code>path</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-rewrapbasefunction" href="#functions-rewrapbasefunction" aria-hidden="true">RewrapBaseFunction</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-unwrapbasefunction" href="#functions-unwrapbasefunction" aria-hidden="true">UnwrapBaseFunction</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-baseoverride" href="#functions-baseoverride" aria-hidden="true">BaseOverride</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-getoriginalvalue" href="#functions-getoriginalvalue" aria-hidden="true">GetOriginalValue</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-functions-getoriginalbasevalue" href="#functions-getoriginalbasevalue" aria-hidden="true">GetOriginalBaseValue</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-functions-rawinterface" href="#functions-rawinterface" aria-hidden="true">RawInterface</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-mapvars" href="#functions-mapvars" aria-hidden="true">MapVars</a>
</td><td>
	<code>map</code>((in)->(out)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-functions-stackedupvalues" href="#functions-stackedupvalues" aria-hidden="true">StackedUpValues</a>
</td><td>
	<code>func</code>((...)->(...)|Natural|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-stackedlocals" href="#functions-stackedlocals" aria-hidden="true">StackedLocals</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-localvalues" href="#functions-localvalues" aria-hidden="true">LocalValues</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-localnames" href="#functions-localnames" aria-hidden="true">LocalNames</a>
</td><td>
	<code>level</code>(Natural|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-getbasebottomupvalues" href="#functions-getbasebottomupvalues" aria-hidden="true">GetBaseBottomUpValues</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-functions-maptable" href="#functions-maptable" aria-hidden="true">MapTable</a>
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), <code>data</code>(table)
</td><td>
	<code>mapped</code>(table)
</td></tr><tr><td>
	<a id="user-content-functions-wrapwithinfunction" href="#functions-wrapwithinfunction" aria-hidden="true">WrapWithinFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>env</code>(Array), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-wrapbasewithinfunction" href="#functions-wrapbasewithinfunction" aria-hidden="true">WrapBaseWithinFunction</a>
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-functions-baseoverridewithinfunction" href="#functions-baseoverridewithinfunction" aria-hidden="true">BaseOverrideWithinFunction</a>
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>value</code>, <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr></table>