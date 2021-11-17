For the lack of a better term, Standalone animations, are animations which rely on other swf files to function, which means that they can't be loaded in flash-toy-sync through the animations folder. Instead you need to copy flash-toy-sync-as2/3.exe and paste it into the same folder as the animation.

The folder also need to include a file with the name: flash-toy-sync-standalone.json. Which should include the following text: 

`
{
	"swf": "the-flash-animation.swf"
}
`

You just need to replace: the-flash-animation.swf with the actual name of the swf file in the root of the folder. If the file is called something like index, which is likely to be used by other animations as well, then it's better to rename the file to avoid your saved script data from getting overwritten by another standalone animation.