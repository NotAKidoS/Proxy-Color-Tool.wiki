Page on how to use this tool with LUA. Explains setting and getting proxy colors as well as some other neat functions.

***

**All functions are available on the CLIENT and SERVER**

`ProxyColor` can be checked to see if the addon is installed.  
`ent:GetProxyColor()` returns the entities applied proxy colors.  
`ent:SetProxyColor(ctable)` sets the entities applied proxy colors.  

`ProxyColor.Random(ent, bool)` sets random proxy colors onto the entity.  
`ProxyColor.RandFromTable(ent, ctable, bool)` picks a random entry in a list of proxy colors to apply.  

***
# Examples:

**Checking if the addon exists**
```lua
--proxy color check
if ProxyColor then
   print("proxy color is installed!")
end
```
```lua
--If proxy color isnt installed, dont continue
print("did some stuff")
if !ProxyColor then return end
print("this code only runs if proxycolor is true!")
```

**Getting an entities proxy colors**
```lua
--print the entities color table in console
if ProxyColor then
   local CTable = ent:GetProxyColors()
   PrintTable(CTable)
end
```
```lua
--print the entities color table in console
if ProxyColor then
   if ent:GetProxyColors() then
      print("this model has proxy colors")
   end
end
```

not done- its easter so busy