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