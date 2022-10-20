### Formatting for chapter.json
Each `chapter.json` is possible to have these fields below:

Field Name | Value Type | Is it Required? | Default Value    |  Notes
---------- | ---------- | --------------- | ---------------- | ---------------
`CreatureAmount` | `int` | Yes | - | This has to match with how many creature subfolders you have in your chapter. If it's not, Creaturebook will show a warning and your chapter will be ignored.
`ChapterTitle` | `string` | Yes | - | This will be displayed on your chapter's header page in the book's own menu.
`ChapterFolder` | `string` | Yes | - | Your chapter subfolder near the `chapter.json` and `manifest.json` need to be named after this field and it has to be unique among all of your chapters in a pack.
`CreatureNamePrefix` | `string` | Yes | - | This has to be unique among all of your chapters in your pack, since the mod does its data storing using this, `ID`(see creature.json formatting below) and the packs's unique ID.
`Author` | `string` | No | `"Example Author name for Header Page"` | This will be displayed on your chapter's header page in the mod's book menu.
`EnableSets` | `bool` | No | `false` | This chooses whether if your chapter should be opted in to the mod's Sets feature.