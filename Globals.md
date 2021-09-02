<table><tr><td>
	rawnext
</td><td>
	<code>obj</code>(table) <code>key</code>
</td><td>
	<code>key</code>, <code>value</code>
</td></tr><tr><td>
	next
</td><td>
	<code>obj</code>(table) <code>key</code>
</td><td>
	<code>key</code>, <code>value</code>
</td></tr><tr><td>
	rawpairs
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>key</code>)->(<code>key</code>,<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	qrawpairs
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>key</code>)->(<code>key</code>,<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	rawinext
</td><td>
	<code>obj</code>(table), <code>idx</code>(nil|Natural)
</td><td>
	<code>idx</code>(nil|Natural), <code>value</code>
</td></tr><tr><td>
	inext
</td><td>
	<code>obj</code>(table), <code>idx</code>(nil|Natural)
</td><td>
	<code>idx</code>(nil|Natural), <code>value</code>
</td></tr><tr><td>
	rawipairs
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>idx</code>(nil|Natural))->(<code>idx</code>(nil|Natural),<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	qrawipairs
</td><td>
	<code>obj</code>(table)
</td><td>
	<code>iter</code>((<code>obj</code>(table),<code>idx</code>(nil|Natural))->(<code>idx</code>(nil|Natural),<code>value</code>)), <code>obj</code>(table)
</td></tr><tr><td>
	getfenv
</td><td>
	<code>func</code>((...)->(...))
</td><td>
	<code>env</code>(nil|table)
</td></tr><tr><td>
	setfenv
</td><td>
	<code>func</code>((...)->(...)) <code>env</code>(table)
</td><td>
	
</td></tr><tr><td>
	table.rawinsert
</td><td>
	<code>data</code>(Array), <code>pos</code>(nil|Natural) ~ value
</td><td>
	
</td></tr><tr><td>
	table.insert
</td><td>
	<code>data</code>(Array), <code>pos</code>(nil|Natural) ~ value
</td><td>
	
</td></tr><tr><td>
	table.rawremove
</td><td>
	<code>data</code>(Array), <code>pos</code>(nil|Natural)
</td><td>
	<code>value</code>
</td></tr><tr><td>
	table.remove
</td><td>
	<code>data</code>(Array), <code>pos</code>(nil|Natural)
</td><td>
	<code>value</code>
</td></tr></table>