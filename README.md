# GODS VS EVIL — Character Assets

This public repository hosts the two animated GLB character assets for the GODS VS EVIL Google Playground game.

## Required binary files

Upload these two files to the repository root using **Add file → Upload files**:

- `athena.glb` — Athena character, embedded materials/textures, skeleton and 9 animation clips.
- `ares.glb` — Ares character, embedded materials/textures, skeleton and 12 animation clips.

> The text deployment files are committed separately. The GLB binaries still need to be uploaded through GitHub's web upload interface because the connected GitHub action supports text/Git blob operations but not direct local-file binary upload.

## Raw HTTPS asset URLs

Once the two GLBs are present on the `main` branch, use:

- Athena: https://raw.githubusercontent.com/rohitnarkar27-max/gods-vs-evil-character-assets/main/athena.glb
- Ares: https://raw.githubusercontent.com/rohitnarkar27-max/gods-vs-evil-character-assets/main/ares.glb

These links become valid only after the corresponding files are committed.

## Animation inventory

### Athena (9 clips)
Agree_Gesture, Attack, Dead, Run_03, Running, Skill_03, Triple_Combo_Attack, Walking, Walking_Woman.

Athena has no dedicated Idle clip in this export; use a neutral rest/idle pose until an idle clip is authored.

### Ares (12 clips)
Arise, Attack, BeHit_FlyUp, Boxing_Practice, Casual_Walk, Dead, Idle, Running, Run_03, Skill_01, Skill_03, Triple_Combo_Attack, Walking.

Exclude `Boxing_Practice` from gameplay animation selection.

## Integration notes

- Both GLBs contain their own mesh, skeleton, embedded textures/materials and animation clips.
- Load each GLB once; do not recreate the characters procedurally or add duplicate weapons.
- Keep one AnimationMixer per character.
- Preserve the sword attachments embedded in each GLB.
