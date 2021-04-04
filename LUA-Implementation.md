Page on how to use this tool with LUA. Explains setting and getting proxy colors as well as some other neat functions.

***

**All functions are available on the CLIENT and SERVER**

`ProxyColor` can be checked to see if the addon is installed.  
`ent:GetProxyColor()` returns the entities applied proxy colors.  
`ent:SetProxyColor(ctable)` sets the entities applied proxy colors.  

`ProxyColor.Random(ent, bool)` sets random proxy colors onto the entity.  
`ProxyColor.RandFromTable(ent, ctable, bool)` picks a random entry in a list of proxy colors to apply.  