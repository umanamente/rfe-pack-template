# Template for a retexture pack

A pack changes the look of machines in [RimFactory Evolved](https://github.com/umanamente/rimfactory-evolved). This template keeps its files and their history on GitHub, and checks the pack after every change.

You do not need GitHub to make a pack. The game creates one too: open the mod settings of RimFactory Evolved and select **Machine looks** > **Create a pack**.

## Start

1. Select **Use this template** > **Create a new repository** at the top of this page, and clone your repository.
2. Open `Mod/About/About.xml` and enter your name, the name of the pack and its `packageId`. The ID must be unique, for example `yourname.rfe.copperworks`.
3. Open `Mod/Defs/Pack.xml` and replace `YourPackName` with a name in one word.
4. Get the original pictures: in the game, select **Machine looks** > **Create a pack**, choose your machines, and copy the samples to the folder `Samples` of your repository. Git ignores this folder.
5. Save each changed picture in `Mod/Skin/Machines/<machine>` under the name of the sample. The [guide](https://github.com/umanamente/rimfactory-evolved/blob/main/RetexturePacks/Guide.md) lists the rules and explains moving layers and texts.

| Folder | Content |
|---|---|
| `Mod/` | The pack. Only this folder goes to Steam |
| `Art/` | Your sources, such as SVG, PSD or Blender files |
| `Samples/` | The original pictures. They stay on your computer |

The [license of the mod](https://github.com/umanamente/rimfactory-evolved/blob/main/LICENSE), section 2.1, allows its pictures, changed or not, in a free pack for the mod, but not in other mods or projects. A pack needs only the files that you change, so Git leaves the samples out.

## Add an icon

Every pack has an icon: `Mod/About/ModIcon.png`, a PNG picture of 128 × 128 pixels, best with a transparent ground. Players see it in the mod list of the game and on the website, often only 32 pixels wide, so choose a simple picture. The [Pack Studio](https://github.com/umanamente/rfe-pack-studio/releases/latest) makes the file from any picture: open the pack and select **Add an icon** at the top.

## Look at the machines

Download the [Pack Studio](https://github.com/umanamente/rfe-pack-studio/releases/latest) and drop the folder `Mod` on its `Start.cmd`. It shows your machines at work without the game.

GitHub runs the same code in the tab **Actions** after every push and names the files with mistakes.

## Publish

1. Copy the folder `Mod` to the `Mods` folder of RimWorld, and rename the copy.
2. Put a `Preview.png` below 1 MB in its `About` folder.
3. Open the mod list in the game, select your pack and upload it to the Steam Workshop.
4. [Add the pack to the list](https://github.com/umanamente/rimfactory-evolved/tree/main/RetexturePacks#add-a-pack-to-the-list) that players see in the game.

## License

The files of this template are under the [MIT License](LICENSE). Your pack does not have to be: replace or delete the file `LICENSE`.
