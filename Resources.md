## Godot
### Download / setup
* https://godotengine.org/download
* Preview builds: https://godotengine.org/download/preview/
* For .NET versjon krever den .NET 7.0/8.0 SDK - inkludert i VS2022, evt. https://dotnet.microsoft.com/en-us/download)
  * Kan endre editor til VSCode / VS2022 / Rider i settings: `Editor Settings → General → Dotnet → Editor → External Editor`

### Tutorials
* Brackeys Godot "intro" - https://www.youtube.com/watch?v=LOhfqjmasi0
* Brackeys Godot GDScript "intro" - https://www.youtube.com/watch?v=e1zJS31tr88
* Brackeys Godot 3D tutorial - https://www.youtube.com/watch?v=ke5KpqcoiIU
* Godot learn sidene
* https://docs.godotengine.org/en/stable/getting_started/introduction/index.html
* https://docs.godotengine.org/en/stable/getting_started/step_by_step/index.html
* https://docs.godotengine.org/en/stable/getting_started/first_3d_game/index.html

## Teksturer
* https://polyhaven.com/textures
* https://ambientcg.com/

## Modeller
* https://sketchfab.com/
  * Masse 3D modeller (både gratis og ting ein kan kjøpe - sjekk lisens!)
* https://kenney.nl/assets
  * Masse gratis 2D og 3D assets (CC0 lisens)

## Music / SFC
* https://sfxr.me/

## Andre
* Oversikt over sider med assets (teksturer, modeller, etc.) - https://gamedevnexus.com/resources/assets/
* Epic Games Store har gratis assets kvar månad for Unreal Engine, men ein del av assets der er i åpne format som også vil fungere med Godot/three.js
* Humble Bundle har ofte bundles med diverse assets
* Blender - https://www.blender.org/
* https://kenney.nl/starter-kits
  * Litt diverse starter-kode for ulike prosjekt i Godot

## Git LFS
For modeller / større assets og andre "binærfiler" er det anbefalt å bruke Git LFS (maksstørrelse på 2GB per fil på GitHub (?), Azure DevOps kan ha større).

https://git-lfs.com/

Eksempel for gltf / obj / fbx filer:

```
git lfs track "*.obj"
git lfs track "*.fbx"
git lfs track "*.gltf"
```