# Introduction
Fancy Toasts supports large variety of textures, which is basically an infinitely big amount due to support for custom textures.

Textures are the main way of customization for an advancement toast for now. It can provide just generally better experience and immersion during the playthrough. Can enhance the modpack's vibe. Or just make you smile a bit more, when you accomplish a goal (task and challenge too).

### Basic concept
All textures has their `texture` and `data`. `texture` is responsible for its own texture and has an established layout for every element. `data` has... well, data about texture, basic information like its name, description and author.

# Built-in Textures
There are textures, that are built-in for every version. To change a texture, all you need to do is to open a Config menu (through a keybind, which is by default is `k` or through a mod viewer. There would be a Visual Settings button which is main purpose to change visual (or audio) preferences), and there would be a list with all the available options. You can click on the texture to preview its description, or double-click to select.

## Possible Questions

### How to get a new texture on the older version?
Sadly, I don't update my mod to every Minecraft version every release, so some Minecraft versions have slightly older versions of mod. There is no official way to port new textures from newer versions to older ones. However, if you really want them, you could download them from GitHub and make them as [custom textures](https://github.com/Bivrik/FancyToasts/wiki/Textures#custom-textures).

### Are textures constant?
Textures that make their way to release tend to be constant. If you see a built-in texture, then it would be in the mod forever (I hope so). However, they can be tinted, slightly enhanced or even redraw, but with the same style.

# Custom Textures
There are textures that can be loaded outside of the mod. All custom textures are stored inside Config folder:
```
/.minecraft/config/fancytoasts/textures/
```
However, it requires two files to load, `.png` texture file and `.json` data file.

### Advanced concept
As we know, there are two main components of the texture: `texture` and `data`. To "link" `texture` and `data` together, the files have to be named the same. For example: `tirik.png` and `tirik.json`. If one of the files is missing, then it won't be available in the mod at all. `texture` has to be 256x256 pixels.

### Example
You can download an "official" `.zip` file example with custom texture: [sticky_stick.zip](https://github.com/user-attachments/files/21987272/sticky_stick.zip).

## Creating

### Texture itself
First of all, you'll need a `texture` file itself. You can get this [template](https://github.com/user-attachments/assets/6b8cd399-2272-43cd-910e-32b22a65e308) for easier drawing, it also contains small titles. Then put it in any drawing app you have, that supports alpha channel. Let's break down every area:

<img width="324" height="244" alt="template_example" src="https://github.com/user-attachments/assets/2e6c13f9-25a1-4cb6-af30-3ad6acbf3ea3"/>

* **Background** is main part of the toast, where text is displayed. Doesn't have variations for advancement types. It should be quite dark, because the text is mainly white.
* **Banners** are the main part of difference among advancement types. Has no text or items over it, displayed only for more decoration.
  * "Banner 1" represents `TASK`
  * "Banner 2" represents `GOAL`
  * "Banner 3" represents `CHALLENGE`
* **Icons** are the item's backgrounds, which support advancement types as well as banners. It shouldn't be a bright or dark color, because it renders an item over it.
  * "Icon 1" represents `TASK`
  * "Icon 2" represents `GOAL`
  * "Icon 3" represents `CHALLENGE`
* **Plaque** is the smallest part of the texture. Exists only for more uniqueness, and serves as the icing on the cake.

Rename your `texture` with descriptive name. For example: `dark_fantasy.png`

### Json data
Now, as you have a `texture`, you need `data` for it. It helps to identify your work. Create `.json` file with the name of texture, for example: `dark_fantasy.json`. Now let's break down everything, that can be used as `data`:

```json
{
  "name": "Omega",
  "author": "MEnjoyer",
  "description": "An interesting descriptive description for players"
}
```

* `name` used for displaying name of texture and for search in textures list
* `author` displayed in the info list about texture
* `description` displayed in the info list about texture

## Community Textures

### Where to download
For now, there is no official place to download or upload custom textures. Though, you can:
* Share textures directly with friends
* Include them in modpacks
* Post them on community forums

### How to install
All custom textures are stored in the Config folder of the mod:
```
/.minecraft/config/fancytoasts/textures/
```
So, after creating or downloading custom texture, you should put `texture` and `data` inside that folder. They will appear as soon as you re-open Visual Settings screen, or just click a button to reload all the custom textures.