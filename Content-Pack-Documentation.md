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
`Sets` | `Set[]` | - | Data required for sets feature is specified here. You'll need to use the new formatting for it, specified below.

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


## Formatting for creature.json
Each `creature.json` is possible to have these fields below:

Field Name | Value Type | Default Value    |  Notes
---------- | ---------- | ---------------- | ---------------
`ID` | `int` | - | This is where your creature is in the chapter (This means the smaller ID a creature has, the earlier its page will be). It has to be unique for each creature that are in the same chapter. It always should begin with the first one having `0` as its ID, next one `1`, then `2`, and so goes on.
`NameKey` | `string` | (see translations section) | Used for pulling translatable Creature name from translation files.
`DescKey` | `string` | (see translations section) | Used for pulling translatable Creature desc/fun fact from translation files.
`HasExtraImages` | `bool` | `false` | This sets if your creature owns one or two extra images to display on the Creaturebook menu. If enabled, it'll require the said creature to have a ``book-image_2.png`` under its subfolder. You can also have a ``book-image_3.png``, but it's optional even with this option enabled.
`HasFunFact` | `bool` | No | `true` | This sets if your creature has a fact to be shared when its discovered on Creaturebook menu's right side. If enabled, would require you to add an ``i18n`` folder (See translations), inside the translation files, your fact should be stored like `"<CreatureNameprefix>_<CreatureID>_name" : "My creature fact"`
`HasScientificName` | `bool` | `true` | This sets if your creature should have a scientific name. Enabling this will require `ScientificName` to be filled.
`ScientificName` | `string` | Only if `HasScientificName` is enabled. | - | This is your creature's Latin scientific name. It will be displayed on the mod menu once your creature is discovered.
`ImageOffsets` | `Vector2[]` | - | Required. This offsets your creature's `book-image.png` files' placement. (1st element of array offsets the first, 2nd offsets the second and third offsets the third. Same of this goes for `ImageScales`)
`ImageScales` | `float[]` | - | Required. Does the same thing as `ImageOffsets` but as scaling.
`UseThisItem;` | `int` | - | Optional. Used when an item is attached to the notebook tool and clicked. Doesn't support JA and DGA items.
`OverrideDefaultNaming` | `string` | - | This is used if you want your creature to be found by clicking an NPC-in-game-code that has a different internal name than how does Creaturebook name creatures' pages internally.



## Image Dimension Restrictions
- No restrictions put by Creaturebook itself! However, it should be smaller than 4096x4096, because that this is a game limitation.


