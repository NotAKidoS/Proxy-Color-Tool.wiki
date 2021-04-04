###### [Proxies](https://developer.valvesoftware.com/wiki/Proxies) are .vmt code that allows manipulating the properties of a material.  
 
***

`ColorSlot1` is the proxy used, in this case, *Slot 1*.  
`name` is the string to be displayed ingame.  
`fcolor` the internal default vector color used on this material.  
`resultVar` is where the vector color will be used, most cases used to set `$color2`, but can also be used with `$phongtint` to tint phong or even `$envmaptint` to control the envmap reflections.  

***

**Each .vmt can have its own proxy from 1 to 7:**
There are 7 total proxies included with this tool. 
* ColorSlot1
* ColorSlot2
* ColorSlot3
* ColorSlot4
* ColorSlot5
* ColorSlot6
* ColorSlot7  
  
Treat each one like a "slot". You **can have** two or more of the same proxy on one model, but the _name_ argument will be overridden by the last loaded one.  
You may also have **two or more** proxies in one vmt. Example: **ColorSlot1** sets `$color2` and **ColorSlot2** sets `$envmaptint`.
```c
Proxies 
{
	"ColorSlot6" // use the 6th color slot
		{
		name "Color Name" // ID Name (displayed in the proxy color swep)
		fcolor "0.111 0.512 0.337" // default color vector (RGB)
		resultVar $color2 // tint $color2 parameter
		}
}
```

***

**A .vmt that change a car bumper color using *_Slot 1_*:**
```c
Proxies 
{
	"ColorSlot1"
		{
		name "Bumper"
		fcolor "1.0 1.0 1.0"
		resultVar $color2
		}
}
```

**On the same model, a different .vmt that changes the rims colors using *_Slot 2_*:**
```c
Proxies 
{
	"ColorSlot2"
		{
		name "Rims"
		fcolor "0.7 0.7 0.7"
		resultVar $color2
		}
}
```