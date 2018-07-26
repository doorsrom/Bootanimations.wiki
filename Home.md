Welcome to the Bootanimations wiki!

The idea is that Windows Experience will detect the device model after first boot and asks in the setup whether to change the bootanimation to a device specific one. Currently there is only a folder called "Default", including "Treble" and "Powered by Android". One of them are going to be used as default for Windows Experience (maybe "Treble" only in Treble roms and "Powered by Android" for the rest, whatever). Over time, there will be folders added with brands names with sub-folders named with device models.
For example, a bootanimation for the Samsung Galaxy S9 will be stored in `/Samsung/Galaxy_S9/bootanimation.zip`

In order to keep the source easily visible in GitHub, all files of the bootanimations are stored in the same folder as each of the `bootanimation.zip`s.

# You want to contribute?
You can help us make bootanimations for (almost) every device existing. Here is a documentation of how the device model is supposed to be shown in the bootanimation.
Well, first of all, go to `/default/powered_by_android/` and download the whole content of it except for `bootanimation.zip`. Then we can start.

## Selecting and adjusting the logo
* Before doing anything, I would suggest you ask in [our telegram group](https://t.me/windowsexperience) if your selected device logo is fine.
* The logo has to be white (with grey accents if needed), everything except for it has to be transparent.
* The logo has to have a width or a height of 256px. The other side needs to be smaller than the 256px one (if it is a really small logo, you may make it smaller than that but please ask before deciding over that).
  - Example: Let's say your logo is 1300\*650. Then you would have to scale it down to 256*128.

## Adding the Logo in one of the images
We will use `/part0/019.png/` as our example.
1. Remove the "Powered by Android"-Logo.
2. Paste your device logo and add it as a layer.
3. Give it an offset of 96px from the bottom and center it horizontally.
4. You are done for this file.
You can export this to replace every file from `/part0/019.png` to `/part0/076.png`.

## Making the fade in and fade out.
This is happening by adding/removing 5% opacity for the device logo (**only** for the device logo) in each image file. Thus:
* 5% opacity in `/part0/000.png` and `/part0/095.png`
* 10% opacity in `/part0/001.png` and `/part0/094.png`
* 15% opacity in `/part0/002.png` and `/part0/093.png`
* ...
* 95% opacity in `/part0/018.png` and `/part0/077.png`

Just one thing that might help you for faster editing:
The Windows logo fades in in the same steps from `/part0/000.png` to `/part0/018.png` (but **does not** fade out).

## Finishing the bootanimation
Now that you are done with it, zip everything as "stored" (do **not** compress it), save that file as `bootanimation.zip` and you are done!

If you don't have Write access in this repository yet, you can share this bootanimation in [our telegram group](https://t.me/windowsexperience) or send it to me [privately](https://t.me/lucx1).