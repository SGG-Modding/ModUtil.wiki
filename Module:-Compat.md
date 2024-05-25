This module contains a namespace of deprecated or refactored interfaces. *In ModUtil 3, these have been removed*

The members of this module are accessible from the ModUtil.Compat table directly, but also from the ModUtil table as well.
This way old mods using this outdated interface will not immediately break in most cases.

<table><tr><td>
	<a id="user-content-func-registermod" href="#func-registermod" aria-hidden="true">RegisterMod</a>
</td><td>
	<code>modName</code>(string) ~ <code>parent</code>(nil|table)
</td><td>
	<code>mod</code>(Mod)
</td></tr><tr><td>
	<a id="user-content-func-valuestring" href="#func-valuestring" aria-hidden="true">ValueString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-keystring" href="#func-keystring" aria-hidden="true">KeyString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-tablekeysstring" href="#func-tablekeysstring" aria-hidden="true">TableKeysString</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-toshallowstring" href="#func-toshallowstring" aria-hidden="true">ToShallowString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-todeepstring" href="#func-todeepstring" aria-hidden="true">ToDeepString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-todeepnonamespacesstring" href="#func-todeepnonamespacesstring" aria-hidden="true">ToDeepNoNamespacesString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-todeepnamespacesstring" href="#func-todeepnamespacesstring" aria-hidden="true">ToDeepNamespacesString</a>
</td><td>
	<code>object</code>
</td><td>
	<code>repr</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-joinstrings" href="#func-joinstrings" aria-hidden="true">JoinStrings</a>
</td><td>
	<code>sep</code>(string), ...(string)
</td><td>
	<code>out</code>(string)
</td></tr><tr><td>
	<a id="user-content-func-chunktext" href="#func-chunktext" aria-hidden="true">ChunkText</a>
</td><td>
	<code>text</code>(string), <code>chunkSize</code>(+Int), <code>maxChunks</code>(+Int)
</td><td>
	<code>chunks</code>(Array{string})
</td></tr><tr><td>
	<a id="user-content-func-replacetable" href="#func-replacetable" aria-hidden="true">ReplaceTable</a>
</td><td>
	<code>target</code>(table), <code>data</code>(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-isunkeyed" href="#func-isunkeyed" aria-hidden="true">IsUnKeyed</a>
</td><td>
	<code>in</code>(table)
</td><td>
	<code>keyed</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-printtofile" href="#func-printtofile" aria-hidden="true">PrintToFile</a>
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-debugprint" href="#func-debugprint" aria-hidden="true">DebugPrint</a>
</td><td>
	...(string)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printtraceback" href="#func-printtraceback" aria-hidden="true">PrintTraceback</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printnamespaces" href="#func-printnamespaces" aria-hidden="true">PrintNamespaces</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-printvariables" href="#func-printvariables" aria-hidden="true">PrintVariables</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-slice" href="#func-slice" aria-hidden="true">Slice</a>
</td><td>
	<code>state</code>(Array), <code>start</code>(Int|nil), <code>stop</code>(Int|nil), <code>step</code>(Int|nil)
</td><td>
	<code>slice</code>(Array)
</td></tr><tr><td>
	<a id="user-content-func-newtable" href="#func-newtable" aria-hidden="true">NewTable</a>
</td><td>
	<code>parent</code>(table), <code>key</code>(~nil)
</td><td>
	<code>tbl</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-safeget" href="#func-safeget" aria-hidden="true">SafeGet</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>result</code>
</td></tr><tr><td>
	<a id="user-content-func-safeset" href="#func-safeset" aria-hidden="true">SafeSet</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-mapniltable" href="#func-mapniltable" aria-hidden="true">MapNilTable</a>
</td><td>
	<code>in</code>(table), <code>nil</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-mapsettable" href="#func-mapsettable" aria-hidden="true">MapSetTable</a>
</td><td>
	<code>in</code>(table), <code>set</code>(table)
</td><td>
	<code>in</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-joinindexarrays" href="#func-joinindexarrays" aria-hidden="true">JoinIndexArrays</a>
</td><td>
	...(Array)
</td><td>
	<code>out</code>(Array)
</td></tr><tr><td>
	<a id="user-content-func-pathtoindexarray" href="#func-pathtoindexarray" aria-hidden="true">PathToIndexArray</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>index</code>(Array)
</td></tr><tr><td>
	<a id="user-content-func-pathget" href="#func-pathget" aria-hidden="true">PathGet</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-pathset" href="#func-pathset" aria-hidden="true">PathSet</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-wrapfunction" href="#func-wrapfunction" aria-hidden="true">WrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>wrap</code>((<code>base</code>,...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-rewrapfunction" href="#func-rewrapfunction" aria-hidden="true">RewrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-unwrapfunction" href="#func-unwrapfunction" aria-hidden="true">UnwrapFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-wrapbasefunction" href="#func-wrapbasefunction" aria-hidden="true">WrapBaseFunction</a>
</td><td>
	<code>path</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-rewrapbasefunction" href="#func-rewrapbasefunction" aria-hidden="true">RewrapBaseFunction</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-unwrapbasefunction" href="#func-unwrapbasefunction" aria-hidden="true">UnwrapBaseFunction</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-baseoverride" href="#func-baseoverride" aria-hidden="true">BaseOverride</a>
</td><td>
	<code>path</code>(Path), <code>value</code>
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-getoriginalvalue" href="#func-getoriginalvalue" aria-hidden="true">GetOriginalValue</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-getoriginalbasevalue" href="#func-getoriginalbasevalue" aria-hidden="true">GetOriginalBaseValue</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-rawinterface" href="#func-rawinterface" aria-hidden="true">RawInterface</a>
</td><td>
	<code>object</code>(table)
</td><td>
	<code>raw</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-mapvars" href="#func-mapvars" aria-hidden="true">MapVars</a>
</td><td>
	<code>map</code>((in)->(out)), ...
</td><td>
	...
</td></tr><tr><td>
	<a id="user-content-func-stackedupvalues" href="#func-stackedupvalues" aria-hidden="true">StackedUpValues</a>
</td><td>
	<code>func</code>((...)->(...)|+Int|nil)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-stackedlocals" href="#func-stackedlocals" aria-hidden="true">StackedLocals</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-localvalues" href="#func-localvalues" aria-hidden="true">LocalValues</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-localnames" href="#func-localnames" aria-hidden="true">LocalNames</a>
</td><td>
	<code>level</code>(+Int|nil)
</td><td>
	<code>locals</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-getbasebottomupvalues" href="#func-getbasebottomupvalues" aria-hidden="true">GetBaseBottomUpValues</a>
</td><td>
	<code>path</code>(Path)
</td><td>
	<code>ups</code>(*table)
</td></tr><tr><td>
	<a id="user-content-func-maptable" href="#func-maptable" aria-hidden="true">MapTable</a>
</td><td>
	<code>map</code>((<code>in</code>)->(<code>out</code>)), <code>data</code>(table)
</td><td>
	<code>mapped</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-wrapwithinfunction" href="#func-wrapwithinfunction" aria-hidden="true">WrapWithinFunction</a>
</td><td>
	<code>base</code>(table), <code>index</code>(Array), <code>env</code>(Array), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-wrapbasewithinfunction" href="#func-wrapbasewithinfunction" aria-hidden="true">WrapBaseWithinFunction</a>
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>wrap</code>((<code>base</code>, ...)->(...)), <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr><tr><td>
	<a id="user-content-func-baseoverridewithinfunction" href="#func-baseoverridewithinfunction" aria-hidden="true">BaseOverrideWithinFunction</a>
</td><td>
	<code>path</code>(Path), <code>env</code>(Path), <code>value</code>, <code>mod</code>(Mod)
</td><td>
	<code>success</code>(boolean)
</td></tr></table>