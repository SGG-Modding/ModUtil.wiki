<table><tr><td>
	<a id="user-content-data-g" href="#data-g" aria-hidden="true">_G</a>
</td><td>
	*table
</td><td>
	Proxied environment table (_ENV), enabling contextual overrides
</td></tr><tr><td>
	<a id="user-content-data-globals" href="#data-globals" aria-hidden="true">GLOBALS</a>
</td><td>
	table
</td><td>
	Raw global table (original _G)
</td></tr></table><table><tr><td>
	<a id="user-content-func-rawnext" href="#func-rawnext" aria-hidden="true">rawnext</a>
</td><td>
	<code>obj</code>(table) <code>key</code>
</td><td>
	<code>key</code>, <code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-next" href="#func-next" aria-hidden="true">next</a>
</td><td>
	<code>obj</code>(table) <code>key</code>
</td><td>
	<code>key</code>, <code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-rawpairs" href="#func-rawpairs" aria-hidden="true">rawpairs</a>
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>key</code>)->(<code>key</code>,<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-qrawpairs" href="#func-qrawpairs" aria-hidden="true">qrawpairs</a>
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>key</code>)->(<code>key</code>,<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-rawinext" href="#func-rawinext" aria-hidden="true">rawinext</a>
</td><td>
	<code>obj</code>(table), <code>idx</code>(nil|+Int)
</td><td>
	<code>idx</code>(nil|+Int), <code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-inext" href="#func-inext" aria-hidden="true">inext</a>
</td><td>
	<code>obj</code>(table), <code>idx</code>(nil|+Int)
</td><td>
	<code>idx</code>(nil|+Int), <code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-rawipairs" href="#func-rawipairs" aria-hidden="true">rawipairs</a>
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>idx</code>(nil|+Int))->(<code>idx</code>(nil|+Int),<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-qrawipairs" href="#func-qrawipairs" aria-hidden="true">qrawipairs</a>
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>idx</code>(nil|+Int))->(<code>idx</code>(nil|+Int),<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	<a id="user-content-func-rawtostring" href="#func-rawtostring" aria-hidden="true">rawtostring</a>
</td><td>
	<code>obj</code>
</td><td>
	<code>repr(string)</code>
</td></tr><tr><td>
	<a id="user-content-func-tostring" href="#func-tostring" aria-hidden="true">tostring</a>
</td><td>
	<code>obj</code>
</td><td>
	<code>repr(string)</code>
</td></tr><tr><td>
	<a id="user-content-func-getfenv" href="#func-getfenv" aria-hidden="true">getfenv</a>
</td><td>
	<code>func</code>((...)->(...))
</td><td>
	<code>env</code>(nil|table)
</td></tr><tr><td>
	<a id="user-content-func-setfenv" href="#func-setfenv" aria-hidden="true">setfenv</a>
</td><td>
	<code>func</code>((...)->(...)) <code>env</code>(table)
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-tablerawinsert" href="#func-tablerawinsert" aria-hidden="true">table.rawinsert</a>
</td><td>
	<code>list</code>(Array), <code>pos</code>(nil|+Int) ~ value
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-tableinsert" href="#func-tableinsert" aria-hidden="true">table.insert</a>
</td><td>
	<code>list</code>(Array), <code>pos</code>(nil|+Int) ~ value
</td><td>
	
</td></tr><tr><td>
	<a id="user-content-func-tablerawremove" href="#func-tablerawremove" aria-hidden="true">table.rawremove</a>
</td><td>
	<code>list</code>(Array), <code>pos</code>(nil|+Int)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-tableremove" href="#func-tableremove" aria-hidden="true">table.remove</a>
</td><td>
	<code>list</code>(Array), <code>pos</code>(nil|+Int)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	<a id="user-content-func-tablerawunpack" href="#func-tablerawunpack" aria-hidden="true">table.rawunpack</a>
</td><td>
	<code>list</code>(Array), <code>i</code>(nil|Int), <code>j</code>(nil|Int)
</td><td>
	<code>...</code>
</td></tr><tr><td>
	<a id="user-content-func-tableunpack" href="#func-tableunpack" aria-hidden="true">table.unpack</a>
</td><td>
	<code>list</code>(Array), <code>i</code>(nil|Int), <code>j</code>(nil|Int)
</td><td>
	<code>...</code>
</td></tr><tr><td>
	<a id="user-content-func-tablerawconcat" href="#func-tablerawconcat" aria-hidden="true">table.rawconcat</a>
</td><td>
	<code>list</code>(Array), <code>sep</code>(nil|string), <code>i</code>(nil|Int), <code>j</code>(nil|Int)
</td><td>
	<code>joined(string)</code>
</td></tr><tr><td>
	<a id="user-content-func-tableqrawconcat" href="#func-tableqrawconcat" aria-hidden="true">table.qrawconcat</a>
</td><td>
	<code>list</code>(Array), <code>sep</code>(nil|string), <code>i</code>(nil|Int), <code>j</code>(nil|Int)
</td><td>
	<code>joined(string)</code>
</td></tr><tr><td>
	<a id="user-content-func-tableconcat" href="#func-tableconcat" aria-hidden="true">table.concat</a>
</td><td>
	<code>list</code>(Array), <code>sep</code>(nil|string), <code>i</code>(nil|Int), <code>j</code>(nil|Int)
</td><td>
	<code>joined(string)</code>
</td></tr></table>