<img width="902" height="732" alt="pythonw_Rt9ivGeAKH" src="https://github.com/user-attachments/assets/b69240f5-3f7b-411b-be69-6ad773b9b793" />

JERSEY DEVIL TOOLKIT
====================
Converts Jersey Devil (PS1) models, animations and textures to GLB or OBJ.
Use only game files from discs you own.

RUN
  jd_toolkit.py   : python jd_toolkit.py          (opens the window)
  .exe            : double-click build_exe.bat next to jd_toolkit.py, then run dist\JerseyDevilToolkit.exe

EXPORT TAB
  1. Model, .bzz archive, or folder : pick a .bzz file, a folder of .bzz files, or unpacked .jdmodel files.
  2. Animation file                 : leave as "auto" (the matching animation is found for you).
  3. Output folder                  : where the results go.
  4. Texture image or folder        : optional. Only needed for loose .jdmodel files whose .bzz is elsewhere,
                                      or to use your own image.
  5. Click Analyze (report only) or Export. The bar shows progress; the log shows details.

  Options
    Format           glb (model + skeleton + animations) or obj (one pose).
    Unit scale       0.01 by default.
    Hide parts       parts to leave out, e.g. 32-36 (effect rings on the main character).
    Batch            treat every .bzz and every sub-folder as its own archive; keeps your folder layout and
                     carries on after a bad file.
    Connect wing bones to the upper spine
                     moves wing bones under the upper spine bone. The pose is unchanged; the chest squash
                     in some animations can slightly shear the wings. Untick it to keep the game's hierarchy.
    Rotation order / Negate angles / Node offset : only for troubleshooting a skeleton that looks wrong.

PREVIEW TAB
  "Load input from Export tab" lists the models and textures. Drag = rotate, wheel = zoom,
  pick an animation and press Play. Faces show the average colour of their texture.

TEXTURES
  Textures come from the images inside the .bzz. Loose files named like LEVEL0.BZZ_0003_... are matched to
  LEVEL0.BZZ if it sits in the same folder, a parent folder, or the Texture folder. If the log says
  "no matching .bzz found", copy the .bzz next to your files. Some textures live in a different archive and
  will look wrong or empty.

COMMAND LINE
  python jd_toolkit.py analyze PATH -o OUT
  python jd_toolkit.py export PATH -o OUT [--format glb|obj] [--batch] [--hide-parts 32-36] [--no-reparent]
  PATH can be a .bzz, a folder of .bzz files, a .jdmodel, or a folder of them.

KNOWN LIMITS
  - About a quarter of animation clips use a frame encoding that is not decoded yet.
  - Bone rotation order is a best guess (ZYX).
  - Textures stored in another archive are not found automatically.
