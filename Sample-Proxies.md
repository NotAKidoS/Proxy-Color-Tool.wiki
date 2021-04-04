[Proxies](https://developer.valvesoftware.com/wiki/Proxies) are .vmt code that allow manipulate the properties of a material.  
 
`ColorSlot1` is the proxy used, in this case, *Slot 1*.  
`name` is a string to be displayed ingame.  
`fcolor` the internal default vector color used in this material.  
`resultVar` is where the vector color will be used, most cases at `$color2`, but can also be used with `$phongtint` to tint phong or even with `$envmaptint` to control the envmap reflections.  
  
Each .vmt need it own Proxy with a number of 1 to 7. As Examples:  
```c
Proxies 
{
	"ColorSlot6" // use the 6th color sloth
		{
		name "Color Name" // ID Name
		fcolor "0.111 0.512 0.337" // default color vector (RGB) to use
		resultVar $color2 // tint $color2 vmt parameter
		}
}
```
***

a .vmt that change a car bumper color using the *_Slot 1_*:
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
And at the same model have a different .vmt that change the rims colors using the *_Slot 2_*:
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