# PNG sprite assets

- `machines/machine.png`
- `machines/press.png`
- `machines/robot.png`
- `machines/conveyor.png`
- `warehouse/storage.png`
- `warehouse/pallet-load.png`
- `warehouse/crate.png` (optional, used for animated conveyor cargo)
- `buildings/office.png`
- `buildings/locker.png`
- `vehicles/forklift.png`
- `vehicles/worker.png`

`textures/floor-0.png` through `textures/floor-3.png` are isometric floor crops from the supplied room image.
`textures/wall.png` is a concrete-wall material crop from the same image.

The supplied `buildings/1.jpeg` is a CNC machine, so it was cropped and converted to transparent
`machines/machine.png`. The warehouse atlas `warehouse/1.jpeg` was cropped into `storage.png` and
`pallet-load.png`. The source JPEGs are left unchanged; these PNGs contain no newly drawn equipment.

`textures/1.jpeg` is a full room, so it is not drawn over the game; four diamond-shaped floor tiles and a concrete
wall material are cropped from it and used on the map. The room image's door is partly occluded and it has no
windows, so it is not used as a door or window sprite. The long-named image in `vehicles/` is a forklift scene,
not an isolated vehicle sprite. Provide isolated transparent PNGs for the missing required sprites listed below.

PNG sprites retain their aspect ratio and use per-asset display dimensions and ground-anchor fractions configured
in `index.html` under `SPRITE_ASSETS`. Missing required images show a simple placeholder and are reported at startup.

Currently missing required sprites:

- `machines/press.png`
- `machines/robot.png`
- `machines/conveyor.png`
- `buildings/office.png`
- `buildings/locker.png`
- `buildings/window.png`
- `buildings/door.png`
- `buildings/gate.png`
- `vehicles/forklift.png`
- `vehicles/worker.png`

Optional file not supplied: `warehouse/crate.png`.
