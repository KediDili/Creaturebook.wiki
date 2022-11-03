## Anything else than creature.json and chapter.json
**You mentioned a second way to discover creatures and spesific tiles, where is it's documentation?**
- Here. You can have TileDatas to instantly discover a certain creature. You can do a patch like this to add one, but **note that this feature is untested.**:
```
{ 
  "Changes": [
      {
          "LogName": "Tiledata for instant discover",
          "Action": "EditMap",
	  "MapTiles":
	  [
	     {
	         "Position": {
		     "X": "5",
		     "Y": "10"
		 },
		 "Layer": "Back", //This has to be the Back layer!
		 "SetProperties":{
		     "KediDili.Creaturebook": "Discover <ContentPackID>.<CreatureNamePrefix>_<ID>" // example: KediDili.ProjectStarlight.CB.Flutter_32
		 }
	     }
	  ]
      }
]
```

**Are there any image size restrictions with any of `book-image.png`, `book-image_2.png` or `book-image_3.png` files?**
- No restrictions put by Creaturebook itself! However, it should be smaller than 4096x4096, because that this is a game limitation.

## Content Patcher Tokens
**Can I access any of the data Creaturebook keeps track of?**
- Sure, you can use it's Content Patcher intermod tokens! Here's what each one of them does:

Token Name | What input does it want? | Returns This Value Type | Nice but what's value is this?
----------- | ------------------- | ----------------------- | -----------------------------
`AllCreatures` | None | `int` | How many creatures has been successfully registered to Creaturebook.
`AllDiscoveredCreatures` | None | `int` | How many creatures has been discovered in the current save.
`DiscoveredCreaturesFromAChapter` | A chapter's `CreatureNamePrefix` and it's mod's UniqueID (Like `<exampleAuthor.ExampleModname>.<CreatureNamePrefix>`) | `int` | How many creatures has been discovered from a spesific chapter.
`IsCreatureDiscovered` | A chapter's `CreatureNamePrefix` and a creature's `ID` (Like `<CreatureNamePrefix>.<ID>`) | `bool` | If this certain creature is discovered.

**Don't forget to prefix this mod's UniqueID and a slash (`KediDili.Creaturebook/`) so that CP knows you want this mod's tokens.**

**I want to change X content pack's Y chapter's Z creature's one of `book-image.png` files, is this possible?**
- Absolutely! All you should do is do a CP patch like:
```
{
	"LogName": "Changing Z creature's image",
	"Action": "Load", //Can do EditImage too then completely replace the image
	"FromFile": "assets/creature.png",
          "Target": "KediDili.Creaturebook/<X content pack's UniqueID>.<Y chapter's `CreatureNamePrefix`>_<Z creature's ID>_Image1", //Do Image_2 or Image_3 if you want to change one of book-image_2.png or book-image_3.png files
}
```
- If this was an image from another mod/one of the game's own stuff you're patching, it obviously would be. I don't know if it'll be actually a trouble for Creaturebook, but in theory I don't think so since it doesn't care about dimensions. Though if it's too far from the original, original `Scale` and `Offset` values can make your image messed up.

# Retexturing Creaturebook's own assets
- Of course you can do it! All you should do is do any of these CP patches like:
```
{ 
  "Changes": [
      {
         "LogName": "Changing Creaturebook's notebook menu background",
         "Action": "Load", //Can do EditImage too then completely replace the imag
         "FromFile": "assets/notebook.png",
         "Target": "KediDili.Creaturebook/NotebookTexture" //Patches notebook background
      },
      {
         "LogName": "Changing Creaturebook's item",
         "Action": "Load", //Can do EditImage too then completely replace the imag
         "FromFile": "assets/item.png",
         "Target": "KediDili.Creaturebook/NoteItem" //Patches Creaturebook's item image
      },
      {
         "LogName": "Changing Creaturebook's searching button",
         "Action": "Load", //Can do EditImage too then completely replace the imag
         "FromFile": "assets/button.png",
         "Target": "KediDili.Creaturebook/SearchButton" //Patches Creaturebook's searching button on menu
      },
   ]
}
```