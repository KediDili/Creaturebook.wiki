Creaturebook is a framework that allows other modders to add their animals or plants to the mod's own book. 

**Warning! After this point, this documentation will assume that you have experience with creating content packs. If not, please see this wiki page**
**https://stardewvalleywiki.com/Modding:Content_packs#For_modders**

## File structure
All content packs require a `chapter.json` to have along with the `manifest.json`. Near these, it is also required a subfolder that's named after the `chapter.json`'s `ChapterFolder` string field. Under that subfolder, there should be finally subfolders that contain a `creature.json` and a `book-image.png` for each creature.
So it would look like this:
```
ModName > ChapterTitle > AnySubfolderName > creature.json
          manifest.json                     book-image.png
          chapter.json
```

If you would like this approach, let's make an example out of Project Starlight below:
```
[CB] Project Starlight > Moths > Anomalous Bluetail > creature.json
                         manifest.json                book-image.png
                         chapter.json
```
## Formatting for chapter.json
Each `chapter.json` is possible to have these fields below:

Field Name | Value Type | Default Value    |  Notes
---------- | ---------- | ---------------- | ---------------
`ChapterTitle` | `string` | - | This will be displayed on your chapter's header page in the book's own menu.
`ChapterFolder` | `string` | - | Your chapter subfolder near the `chapter.json` and `manifest.json` need to be named after this field and it has to be unique among all of your chapters in a pack.
`CreatureNamePrefix` | `string` | - | This has to be unique among all of your chapters in your pack, since the mod does its data storing using this, `ID`(see creature.json formatting below) and the packs's unique ID.
`Author` | `string` | - | This will be displayed on your chapter's header page in the mod's book menu.
`EnableSets` | `bool` | `false` | This chooses whether if your chapter should be opted in to the mod's Sets feature.
`Sets` | `List<Set>` | - | Data required for sets feature is specified here. You'll need to use the new formatting for it, specified below.

## Data for Sets 
Each `Set` is possible to have these fields below:
Field Name | Value Type | Default Value    |  Notes
---------- | ---------- | ---------------- | ---------------
`InternalName` | `string`| - | Required. Needs to be different from any other set's `InternalName` that are from the same chapter.
`DisplayNameKey` | `string` | - | Best to have it. Name key for displaying the set's name. Note that it'll be used to pull translated text from i18n folder.
`CreaturesBelongingToThisSet` | `int[]` | - | Required. You need to enter IDs of creatures **IN SEQUENCING ORDER**.
`DiscoverWithThisItem` | `int` | - | Optional. This is used when an item is attached to the notebook tool and clicked. Doesn't support DGA and JA items.
`OffsetsInMenu` | `Vector2[]` | - | Required. Used for offsetting said set's creatures' first images correctly in sets-only paging system. **Needs to be in sync with how `CreaturesBelongingToThisSet` is ordered.** Keep in mind that you don't have to account for placing creatures to the second half page if your `NeedsSecondPage` is false or omitted.
`ScalesInMenu` | `float[]` | - | Required. Used for scaling said set's creatures' first images correctly in sets-only paging system. **Same syncing rule with `CreaturesBelongingToThisSet` and `OffsetsInMenu` applies to this as well.**
`NeedsSecondPage` | `bool` | `false` | Decides whether if your set needs to use the second half in the menu. Useful for sets with many creatures.



## Formatting for creature.json
Each `creature.json` is possible to have these fields below:

Field Name | Value Type | Default Value    |  Notes
---------- | ---------- | ---------------- | ---------------
`ID` | `int` | - | This is where your creature is in the chapter (This means the smaller ID a creature has, the earlier its page will be). It has to be unique for each creature that are in the same chapter. It always should begin with the first one having `0` as its ID, next one `1`, then `2`, and so goes on.
`HasExtraImages` | `bool` | `false` | This sets if your creature owns one or two extra images to display on the Creaturebook menu. If enabled, it'll require the said creature to have a ``book-image_2.png`` under its subfolder. You can also have a ``book-image_3.png``, but it's optional even with this option enabled.
`HasFunFact` | `bool` | No | `true` | This sets if your creature has a fact to be shared when its discovered on Creaturebook menu's right side. If enabled, would require you to add an ``i18n`` folder (See translations), inside the translation files, your fact should be stored like `"<CreatureNameprefix>_<CreatureID>_name" : "My creature fact"`
`HasScientificName` | `bool` | `true` | This sets if your creature should have a scientific name. Enabling this will require `ScientificName` to be filled.
`ScientificName` | `string` | Only if `HasScientificName` is enabled. | - | This is your creature's Latin scientific name. It will be displayed on the mod menu once your creature is discovered.
`ImageOffsets` | `Vector2[]` | - | Required. This offsets your creature's `book-image.png` files' placement. (1st element of array offsets the first, 2nd offsets the second and third offsets the third. Same of this goes for `ImageScales`)
`ImageScales` | `float[]` | - | Required. Does the same thing as `ImageOffsets` but as scaling.
`UseThisItem;` | `int` | - | Optional. Used when an item is attached to the notebook tool and clicked. Doesn't support JA and DGA items.
`OverrideDefaultNaming` | `string` | - | This is used if you want your creature to be found by clicking an NPC-in-game-code that has a different internal name than how does Creaturebook name creatures' pages internally.

## Creatures' Translatable Names and Descriptions?

Yes you don't see it here. The answer is here!: https://github.com/KediDili/Creaturebook/blob/main/translation.md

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
		     "KediDili.Creaturebook": "Discover <ContentPackID>.<CreatureNamePrefix>_<ID>" // Like KediDili.ProjectStarlight.CB.Flutter_32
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

