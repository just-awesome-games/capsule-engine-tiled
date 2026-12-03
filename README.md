# Capsule Tiled

Capsule Tiled imports [Tiled](https://www.mapeditor.org/) maps into [Capsule Engine](https://github.com/just-awesome-games/capsule-engine) scenes at build time. Each map under a game's authoring tree becomes a scene document the game loads by name.

## Quick start

1. Reference the package from the game's build project, the console app that references `JAG.Capsule.Build` and whose `Program.cs` runs `CapsuleBuild`:

   ```xml
   <PackageReference Include="JAG.Capsule.Tiled" Version="[0.9.0]" />
   ```

   To build against a `capsule-engine-tiled` clone, name it in the game's ignored `Directory.Build.local.props` beside the engine clone, as Capsule's [source mode](https://github.com/just-awesome-games/capsule-engine/blob/main/docs/build-and-publish.md#consuming-capsule) shows:

   ```xml
   <CapsuleSourceOverrides>JAG.Capsule.Tiled=../capsule-engine-tiled</CapsuleSourceOverrides>
   ```

2. Add the importer in the build project's `Program.cs`:

   ```csharp
   using Capsule.Build;
   using JAG.Capsule.Tiled;

   return CapsuleBuild.Configure(args)
       .AddImporter(new TiledImporter())
       .WithTileSize(16)
       .Run();
   ```

3. Save maps as `.tmj` under the logic project's `Assets/` and tilesets as `.tsj`, then build. A map's key is its path under `Assets/`, normalized by Capsule's [asset rules](https://github.com/just-awesome-games/capsule-engine/blob/main/docs/assets.md#named-assets). `Scenes/Highway/Room02.tmj` is keyed `scenes/highway/room-02`.

`TiledImporter`'s one setting is `Project`, under [Property types](#property-types). A map whose tile size differs from the one `WithTileSize` sets fails the build, and a game that calls no `WithTileSize` takes each map's own. A tileset may live anywhere, and the map names it relative to itself. A missing tileset fails the build as a missing file.

## Tiled subset

Maps and tilesets are saved with Tiled 1.10 or later. Maps are orthogonal, finite, square-tiled and CSV-encoded. Their objects are points, rectangles, ellipses, polylines, polygons and unflipped tile objects, none of them a template instance. A rectangle or ellipse has both a width and a height or neither. A polyline or polygon has no Rotation. A tileset is a single image under `Assets/` whose tile size equals the map's, a layer paints from one tileset, an object layer has an Opacity of 1 and no Tint Color, and a wang set is an edge or mixed set of one color. Anything else fails the build.

| Tiled | Scene document |
| --- | --- |
| Map Background Color | scene `clearColor` |
| Map `baseScene` string property | `baseScene`, the abstract `Scene` subclass key |
| Map `camera` string property | `camera` object `type`, the `Camera` subclass key |
| Map Parallax Origin | `camera` object `scrollCenter`, negated, when the origin is not 0, 0 or any layer has a Parallax Factor other than 1, 1 |
| Map custom property | the scene member of its name, such as `ambient` |
| Tile layer | a `tile-map` entry whose `id` is the map's next object id plus the layer's ID, above every object's |
| Tile layer Class | entry `type`, the `TileMap` subclass key |
| Tile layer Name, when not blank | entry `name`, the tile map's `Name` |
| Tile layer custom property | the tile map member of its name |
| Tile layer Opacity and Tint Color, other than 1 and none | entry `tint`, the Tint Color with its alpha multiplied by the Opacity |
| Tile layer hidden in Tiled | a tile map with no texture, whose tile types name no cell, frames or rules: it draws nothing and still collides |
| Tile layer tile flipped horizontally, vertically or diagonally | tile map `transforms`, which turns its drawing and collision shape alike |
| Tileset tile, other than a wang tile | a tile type in the `tileTypes` of every tile map painting from its tileset, painted there or not, so a game can set any tile of the tileset at run time |
| Tile Class | a tile type named after it |
| Tile with no Class | a tile type named `cell-<ID>` after its tile ID, following the classed ones in ID order |
| Tileset wang set of type edge or mixed with one color | one rule tile in the `tileTypes` of every tile map painting from its tileset, painted there or not, following the classed tiles: tile type `name` the set's name and `joins` the color's name |
| Wang tile | one of that tile type's `rules`, in tile ID order: `cell` the tile ID and `joined` the sides whose wang ID slot is set, `up`, `right`, `down`, `left` and the corners `upRight`, `downRight`, `downLeft` and `upLeft`; it is no tile type of its own, and takes no Class, property, collision or animation |
| Tile layer cell painted with a wang tile | the rule tile's palette index, whichever of its wang tiles was painted: the engine picks the look from the neighbours, and the cell is neither flipped nor rotated |
| Wang set custom property | the rule tile's member of its name, such as `terrain`, which names what a cell counts as to its neighbours' rules; the `layer` string property is read as a tile's is |
| Tile `layer` string property | tile type `layer`, trimmed of surrounding whitespace |
| Tile custom property | the tile type member of its name; `type` names the `TileType` subclass |
| Tile Collision Editor holding one unrotated polygon or rectangle, on a tile with a `layer` | tile type `shape`, `[[x, y], ...]` in pixels from the tile's top-left corner; an empty editor, or a rectangle covering the tile, is the whole tile |
| Tile Animation Editor frames | tile type `frames` in place of `cell`, each frame's tile ID its `cell` and its duration its `ticks` at 60 steps a second, rounded to the nearest step and at least 1; the animated tile's own properties and collision apply |
| Object ID, Class, position and Rotation | entry `id`, `type`, `x`, `y` and `rotation`, the position moved by its layer's Offset |
| Object Name, when not blank | entry `name`, the entity's `Name` |
| Tile object size over its tile size | entry `scale` |
| Rectangle or ellipse object Width and Height, when not 0 | entry `size`, `[w, h]` in pixels |
| Polyline or polygon object points | entry `path`, `[[x, y], ...]` in pixels from the object's position; a polygon repeats its first point at the end |
| Object custom property | the entry member of its name |
| `zIndex` int property on a tile layer, object layer or object | entry `zIndex`; an object's overrides its layer's |
| `unlit` bool property on a tile layer, object layer or object | entry `unlit`; an object's overrides its layer's |
| `collider` bool property on a tile layer | tile map `collider`; a layer without it only draws |
| Tile layer or object layer Parallax Factor other than 1, 1 | entry `scrollFactor` on the tile map or on each of the layer's objects |
| Tile layer Offset other than 0, 0 | entry `scrollOffset`, `[x, y]`, drawn after the Parallax Factor as Tiled draws it; a layer with `collider` true fails the import |

Custom properties take these value forms. A property named after a key the importer writes itself, or on a layer or object after a key the scene document keeps for an entry such as `name`, fails the import.

| Map, layer, object or tile property | Scene, entry or tile type member |
| --- | --- |
| string, int, float or bool | the same value |
| file | its path under `Assets/`, as `"Textures/Hazard.png"`; a `.tmj` or `.scene.json` file is the scene's key, its path with no extension; an unset file is left out |
| color | `"#rrggbb"`, or `"#rrggbbaa"` when not opaque; an unset color is left out |
| object | the referenced object's id; an unset reference is left out |
| `Layer` class value | the id of the tile layer its `name` names, the reference an object property cannot make; an unset name, a name no layer has, a layer other than a tile layer and a name two layers share and a value on a tileset's tile fail the import |
| enum stored as a string | the value as written, as `"iceCave"` or `"spikes,fire"` |
| class value setting exactly `x` and `y` | `[x, y]` |
| class value setting exactly `left`, `top`, `right` and `bottom` | `[left, top, right, bottom]` |
| value of any other class the project declares, with `Project` set | an object of the members it sets, each in the form above for the type the project gives it, for a member whose class declares `[Authorable]` members. A `type` string member names the subclass to construct |
| list, saved by Tiled 1.12 or later | an array of its items in order, each in the form above for its type, for a `T[]` member such as `[10, 12]` |

Tiled saves only the members a class value sets, so set each member of an x/y or left/top/right/bottom class even where it is 0. A member of any other class left unset keeps the C# member's initializer, whatever default the project shows. An enum stored as a number, a class the project does not declare, a member it does not declare and an unset list item fail the import. A `[Flags]` enum member takes one enum value naming its flags, as `"spikes,fire"`, and an array of enums takes a list.

A scene previews in Tiled as it plays when the Tiled view is centred where the game camera is. Tiled's renderer adds the Parallax Origin to the view centre. Set it to minus half the game's viewport, for example -128, -112 for 256x224, to line the layers up at the first screen.

## Property types

A new Tiled project starts as a copy of `capsule.tiled-project`, from the root of the package, placed at the root of `Assets/`. It adds three classes: `Vector2` and `Rect`, the property types for members of those types, and `Layer`, a reference to a tile layer by name. A layer's `zIndex`, `unlit` and `collider` are plain custom properties, and a game's own layer class may declare them as members. An existing project imports the same types from `capsule-property-types.json` through Project > Import Types. A map saves a class value's members with no types, so a game with classes of its own names its project, and every map imports again when the project changes:

```csharp
.AddImporter(new TiledImporter { Project = "Scenes/game.tiled-project" })
```

Tiled's command-line export (`tiled --export-map`) keeps a class property's type name only when it is given the project with `--project <file>.tiled-project`.

## Developing

Install the .NET SDK selected by [`global.json`](global.json), then enable the hooks once per clone:

```text
git config core.hooksPath .githooks
```

The library and the test build project reference `JAG.Capsule.Build`, and the test project references `JAG.Capsule`. The three references pin one Capsule release. To build against a sibling `capsule-engine` clone, create the ignored `Directory.Build.local.props`:

```xml
<Project>
  <PropertyGroup>
    <CapsuleSourcePath>../capsule-engine</CapsuleSourcePath>
  </PropertyGroup>
  <Import Project="$(CapsuleSourcePath)/build/Capsule.Build.props" Condition="'$(CapsuleSourcePath)' != ''" />
</Project>
```

`-p:CapsuleSourcePath=` forces the pinned packages. The gates are the four commands in `.githooks/pre-commit`. [RELEASING.md](RELEASING.md) is the release procedure.

Capsule Tiled is licensed under the [MIT License](LICENSE).
