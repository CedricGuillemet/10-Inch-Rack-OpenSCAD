# 10 Inch Rack Generator

OpenSCAD file to generate a 10 inch rack for 3d printing

[https://makerworld.com/models/1765102](https://makerworld.com/en/models/1765102-10-inch-mini-rack-generator)

![10 Inch Mini-Rack v4](https://github.com/user-attachments/assets/5946932a-b365-4e06-b929-32ac15681922)


## My Presets

My personal model configurations are saved as Customizer presets in
[`10InchRackGenerator.json`](10InchRackGenerator.json). OpenSCAD auto-loads this
file (it shares the `.scad` basename), so each saved model appears in the
Customizer's preset dropdown — pick one, Render (f6), then export the STL.

To build a preset from the command line:

```bash
openscad -p 10InchRackGenerator.json -P "Xyber Hydra" -o out.stl 10InchRackGenerator.scad
```

Every saved preset is also covered by the test suite (see the
`customizer presets render` case below), so presets added via the Customizer get
rendered automatically with no test edits.


## Side-by-side devices and honeycomb front

All new features are off by default, so existing presets retain their layout.
Enable `secondary_enabled` to put the secondary device to the right of the
primary device. Set `secondary_width`, `secondary_depth`, and `secondary_height`
in millimeters; `secondary_count` is the **total** number of secondary copies
stacked vertically. The primary device and secondary column are vertically
centered, and the complete pair is horizontally centered between the rails.

`device_separation` is **extra spacing beyond one shared wall**, not a
center-to-center distance. It defaults to zero: adjacent devices use just one
`case_thickness` divider, not two touching walls. The tolerance-expanded
openings are separated by `case_thickness + device_separation`; actual device
edges have this separation plus `2*tolerance`. Negative spacing is rejected.
This replaces the previous divider-width interpretation of this parameter.
Adjacent secondary openings share exactly one `case_thickness`
shelf, rather than two walls. Each opening includes `tolerance` on every side;
each column has its own depth and rear zip-tie slots. With `air_holes=true`,
the shared divider and shelves are honeycomb-perforated as well as the exterior.
Divider hexagons are up to 12 mm across, with 2 mm webs/borders, and shrink to
fit the vertical overlap between devices. Overlaps too small for a 3 mm hexagon
and its border stay solid. Shelf hexagons are 12 mm across with 2 mm webs and
3 mm borders. Cuts stay inside cavity footprints to preserve supporting joints;
`air_holes=false` leaves all chassis walls and shelves solid.

Use `primary_front_cover` and `secondary_front_cover` independently for
**integral honeycomb-perforated front covers**. The secondary setting covers
every secondary clone. A covered device loads from the rear; its cover
overrides `front_plate_hole` and `front_lip` only for that device column.
The legacy `front_cover` flag supplies the default for both settings, so
existing covered configurations still work; explicit per-column settings
override it. Both covers are off by default.
The cover is printed flat against the bed with the rest of the
mount, needs no separate fasteners, and uses `front_plate_thickness`.
`front_cover_hex_diameter` (default 8 mm) is vertex-to-vertex,
`front_cover_web_thickness` (1.5 mm) is the minimum material between hexagons,
and `front_cover_border` (2 mm) keeps complete holes away from opening edges.
The rack mounting ears remain solid apart from their usual mounting holes.

For example, a 2U mount with three secondary copies, a single shared divider,
and only the primary device covered:

```bash
openscad -D 'rack_height=2' -D 'secondary_enabled=true' \
  -D 'secondary_count=3' -D 'device_separation=0' \
  -D 'primary_front_cover=true' -D 'secondary_front_cover=false' \
  -o rack.stl 10InchRackGenerator.scad
```

In secondary mode, both columns, their divider, and the outer walls must fit
within the rail clearance (221.5 mm for 10-inch racks, 120.65 mm for 6-inch
racks). The complete stack and its outer walls must fit within
`44.45*rack_height`. Increase rack height or reduce device sizes if an assertion
reports insufficient space. Invalid counts, nonpositive dimensions, inadequate
cover borders/hole sizes, and collisions with enabled keystone jacks are also
reported as explicit errors. These fit checks also apply to a single device
when the honeycomb cover is enabled.

## Testing

### Manual Testing
1. Open OpenScad
2. Modify variables
3. Click 'Render' button (f6)


### CLI Testing
1. `openscad -o foobar.stl 10InchRackGenerator.scad`


### Automated Tests

Requires [bats-core](https://github.com/bats-core/bats-core), `openscad`, and
`jq` (used to read presets) on your `PATH`.

```bash
# Fast preview tests — renders PNG images, ~1s per case
make test

# Full geometry validation — renders STL files via CGAL, ~35s per case
make test-stl

# Run a single test by name
make test TEST=missing_air_holes

# Run a single test with stl
RENDER_STL=1 make test TEST=missing_air_holes

# Render every model saved in 10InchRackGenerator.json
make test TEST="customizer presets render"
```

The `customizer presets render` case reads
[`10InchRackGenerator.json`](10InchRackGenerator.json) at runtime, so any model
you save from the GUI Customizer is tested automatically — no test edits needed.

Output files land in `tests/renders/`. Each test case produces up to five PNG previews:

```
tests/renders/
  default_corner.png
  default_front.png
  default_side.png
  default_top.png
  default_bottom.png
  default.stl          ← only present after make test-stl
```

To run a specific named case and also get its STL alongside the PNGs:

```bash
make test TEST=dell_optiplex_7020
# → tests/renders/dell_optiplex_7020_{corner,front,side,top,bottom}.png
# → tests/renders/dell_optiplex_7020.stl
```


## Keystones

An openscad file to generate keystones is avilable [on makerworld](https://makerworld.com/en/models/2882057-keystone-jack#profileId-3219015)
A stl is available at ./keystone.stl and ./keystone.3mf
