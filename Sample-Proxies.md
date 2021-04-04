###### [Proxies](https://developer.valvesoftware.com/wiki/Proxies) are .vmt code that allows manipulating the properties of a material.  
 
***

`ColorSlot1` is the proxy used, in this case, *Slot 1*.  
`name` is the string to be displayed ingame.  
`fcolor` the internal default vector color used on this material.  
`resultVar` is where the vector color will be used, most cases used to set `$color2`, but can also be used with `$phongtint` to tint phong or even `$envmaptint` to control the envmap reflections.  

***

Each .vmt needs it own Proxy from 1 to 7. As Examples:  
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

a .vmt that change a car bumper color using *_Slot 1_*:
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
***
On the same model, a different .vmt that changes the rims colors using *_Slot 2_*:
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