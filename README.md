# Click Joints

![Render: the free VRoid sample avatar (CC0) as a poseable figure, made with Click Joints Pro. Free: place each joint yourself. Pro: tries the whole figure in one click.](media/droom.jpg)

**Your character, as a poseable figure on your desk.** Click where it should bend, and Click Joints cuts a printable ball joint that fits, and shows how far it bends before you print.

![Click Joints: place a ball joint on a wooden figure, bend the arm, and see the fit ring and the exploded parts](media/click-joints.gif)

Free on the [Blender Extensions platform](https://extensions.blender.org/add-ons/click-joints/). Blender 4.2 LTS, 5.2 LTS and 5.3.

Or drag [this link](https://extensions.blender.org/download/sha256:daca3e723f8ff5503b5ea000db3484d0cd48efd5a2dfbd0fe10a13b658600dbf/add-on-click-joints-v0.1.15.zip?repository=%2Fapi%2Fv1%2Fextensions%2F&blender_version_min=4.2.0) into Blender 4.2 or newer: it installs Click Joints in one step, and Blender tells you when there is an update.

Want a whole figure that moves? **[Click Joints Pro](https://duinhouwer8.gumroad.com/l/click-joints-pro?utm_source=web-github-readme)** reads your rig and tries to place up to nine joints: a hinge with an end stop at every elbow and knee, a ball joint at shoulders and neck, and at each hip a ball joint or, where none fits, a hinge that swings forward. $19 once, [details below](#pro-in-addition-to-everything-above).

## Free

- Ball and socket, or pin and hole, cut into two watertight parts
- Measured bend range of every ball joint, in degrees; past the limit it turns red
- Fit ring on the cut: green good, yellow tight, red too thin
- Auto size: the largest ball with a good fit, or a clear message when none fits
- Clearance in mm (0.1 to 0.3 mm is typical)
- Exploded view, and "Make watertight" for messy meshes (on a copy)
- Export as STL or 3MF, one file per part, in millimetres

## Pro, in addition to everything above

- Figure from rig: one button reads your armature and tries to place up to nine joints: hinges with an end stop at elbows and knees, ball joints at shoulders and neck, and at each hip a ball joint or, where none fits, a hinge that swings forward. Results vary by model.
- The end stop comes from Limit Rotation in your rig (30° to 150°). A side without a limit takes the other side; no limit at all gives a preset per body part.
- A degree arc and number at every joint, and a joint list with where each range came from.
- Recognises Rigify, Mixamo, Auto-Rig Pro, Unreal, Character Creator, VRoid and Daz bone names. 3ds Max Biped skeletons do not work well yet: Pro 1.2.34 can cut through the chest or place no joints at all.
- No rig? Six body-part presets: place the 3D cursor and click Shoulder, Hip, Neck, Elbow, Knee or Ankle.
- Hinge with end stop and pose slider, red where parts hit past the stop, and spacing checks between joints.

Measured in Blender. Print the [Fit test strip](https://dortus.com/click-joints/?utm_source=web-github-readme#fit-test) first: every printer is different. Works best on figures with separate arms and legs. Slim anime figures work best at about 250 mm (10 in) tall or more. For Pro we recommend Blender 4.5 or newer. It also runs in 4.2, but there it can skip many joints. A newer Blender is free and installs next to your old one. Results vary by model: some joints may be skipped, so check every joint before you print, even if you see no warning. The free Click Joints and Pro can not be enabled at the same time: enabling Pro turns the free one off for you.

New to Blender? [Beginner guide and every setting](https://dortus.com/click-joints/docs/?utm_source=github-readme&utm_medium=docs#first-figure)

On Gumroad: personal license $19, studio license (up to 5 people) $49, all Pro 1.x updates included: https://duinhouwer8.gumroad.com/l/click-joints-pro?utm_source=web-github-readme

Also sold on [Superhive](https://superhivemarket.com/products/click-joints-pro?utm_source=web-github-readme), with its own price and update terms.

The free Click Joints stays free and keeps getting fixes. What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Install

Drag the link at the top into Blender, or open Edit > Preferences > Get Extensions and search "Click Joints". Or download the zip from [dortus.com](https://dortus.com/click-joints/?utm_source=github-readme&utm_medium=install#install) and use Install from Disk.

Using Click Joints? A short review on [Blender Extensions](https://extensions.blender.org/add-ons/click-joints/reviews/) helps other people find it.

## Guides

- [Export a posed character as an STL](https://dortus.com/click-joints/gids/export-posed-character-stl/?utm_source=github-readme&utm_medium=guides): what the STL exporter keeps, and how to get the size right
- [Make Manifold deletes your object](https://dortus.com/click-joints/gids/make-manifold-deletes-object/?utm_source=github-readme&utm_medium=guides): why it happens and what to do first
- [Mixamo character to a poseable figure](https://dortus.com/click-joints/gids/mixamo-character-3d-print/?utm_source=github-readme&utm_medium=guides)
- [VRM or VRoid avatar to STL](https://dortus.com/avatar/gids/vrm-to-stl/?utm_source=github-readme&utm_medium=guides)

## Report a problem

Open an issue here: https://github.com/thijsduinhouwer2002-coder/click-joints/issues

Please include your Blender version, what you clicked, and the message the panel showed. A small .blend file helps a lot.

Email: thijs@dortus.com

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
