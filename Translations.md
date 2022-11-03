Hello there! I believe you're here to see either how to do translations for a content packs, or Creaturebook itself. If you aren't familiar with i18n files, see this wiki page first: https://stardewvalleywiki.com/Modding:Translations

## Translations for a content pack
A content pack shouldn't have a variety of things in their i18n files, mostly their creatures' translatable display names and descriptions/fun facts; and set names if the pack adds any (Set name translation keys are specified in `Sets` field in `chapter.json`). Which are formatted like below if your creature doesn't specify `NameKey` and `DescKey` in its json. If they are specified, the mod will pull that from the translation file instead:

```
{
  //Default translation keys if Namekey and DescKey aren't specified
  "<Chapter's CreatureNamePrefix>.<Creature's ID>_name": "Creature name",
  "<Chapter's CreatureNamePrefix>.<Creature's ID>_desc": "Creature description/fun fact",

  //Translation keys based on NameKey and DescKey
  "<Creature's NameKey>": "Creature name",
  "<Creature's DescKey>": "Creature's description/fun fact",

  //Set translation key
  "<Set's DisplayNameKey>": "Set name",
}
```

If we would like to have a live example...


```
{
  //Default translation keys if Namekey and DescKey aren't specified
  "Flutter_32_name": "Anomalous Bluetail",
  "Flutter_32_desc": "Fact about this blue, yellow and brown beautiful moth",

  "AnomalousBlutetailName": "Anomalous Bluetail", //Keys are just examples, it'll depend on what you write in the creature.json
  "AnomalousBlutetailDesc": "Fact about this blue, yellow and brown beautiful moth",

  "SetNameEstrella": "Estrella", //Just an example, will depend on what you write in chapter.json
}
```


**Note that this only goes for creature names and descriptions, not set names!**


## Translations for Creaturebook itself
Opposite to a content pack's, Creaturebook has more than just names and descriptions in translation files.
See the file here:

Translate it to any language, then either reach to me from Discord (`KediDili#4678`) or send a PR here on GitHub. Any translators will be credited in Nexus/ModDrop page, patch notes and this readme file.