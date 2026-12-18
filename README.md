# GTS VI — Grand Theft Srar VI

**A third-person 3D school adventure for Windows and Android, built with Unity 6.**

This is the dedicated repository for GTS VI. The older `ghadam-ta-azar` repository is a separate project and should not receive further GTS VI changes.

## Project status

<small>Early development — foundation only. No playable build has been released yet.</small>

### First playable milestone
- Spawn inside the sixth-grade classroom as the player character.
- Third-person movement and camera.
- Collect snack offerings ("اصرار") and offer them to Mr. Rae'i.
- Mr. Rae'i prevents leaving before the first bell; the bell rings after 60 seconds.
- Leave the classroom after the bell.

### Target platforms
- **Windows:** WASD, mouse camera, E interact.
- **Android:** on-screen movement joystick, touch camera look and interact button.

## Open in Unity

1. Install Unity Hub and a Unity 6 LTS editor.
2. Install Windows Build Support (IL2CPP) and Android Build Support (SDK/NDK + OpenJDK).
3. Clone this repository.
4. In Unity Hub choose **Add > Add project from disk** and select this repository folder.
5. Open the project and allow Unity to import assets.
6. Open `Assets/Scenes/GTS6_Prototype.unity` when the initial scene has been generated/committed.

## Repository structure

```
Assets/
  Art/
    Posters/
    References/
    Materials/
  Audio/
  Prefabs/
  Scenes/
  Scripts/
    Core/
    Player/
    UI/
    World/
Docs/
Packages/
ProjectSettings/
```

## Art and likeness

Reference photos and posters shared in chat are not automatically copied into GitHub. Put approved reference images in `Assets/Art/References/` and posters in `Assets/Art/Posters/`. Obtain permission before publicly distributing a real person's likeness.

## Naming / inspiration

GTS VI uses an original pink-and-white title identity and a school-life comedy/adventure premise. It is not affiliated with Rockstar Games and does not use GTA assets.
