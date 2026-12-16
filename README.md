# Tesla Roadster 2: “Flying Car” in Blender

A Roadster climbs a curved suction ramp, goes upside down, then launches on compressed-air thrusters and flips before landing on its wheels. One Python script builds the car, the dusk test site and the entire eight-second stunt.

**[Download the animation (MP4)](renders/roadster_anim.mp4?raw=true)** · [Editable Blender scene](roadster_flying_car.blend) · [Studio render](renders/car_studio.png)

[![The Roadster airborne beside the curved launch ramp at dusk](renders/preview.png)](renders/roadster_hero.png)

This fan-made interpretation takes inspiration from the 15 October 2026 Tesla / SpaceX demo in McGregor, Texas. It’s a stylised model, not a licensed CAD replica or an official Tesla or SpaceX visual.

## Explore the stunt in Blender

Open [roadster_flying_car.blend](roadster_flying_car.blend) in Blender 5.2 or later. The generator saves the scene with `HeroCam` active for the poster composition. To follow the car, select `AnimCam` in the Outliner and press **Ctrl + Numpad 0** in the 3D Viewport. Jump to frame **0** and press **Space** to play.

| Frame at 30 fps | What to look for |
| ---: | --- |
| 0–96 | The car accelerates around the 9 m radius ramp and launches at 203°, just past upside down. |
| 122 | The poster frame catches the car mid-flip, with the ramp still in view. |
| 175 | The car finishes the flip and touches down on its wheels. |
| 232 | The roll-out ends. |

## Render from source

With Blender 5.2+ on your `PATH`, run this from the repository root for a quick Cycles preview:

```bash
blender -b -P scripts/build_roadster.py -- --stage preview
```

Open [renders/preview.png](renders/preview.png) to check the framing. Change the last argument to choose another output:

| `--stage` | Output |
| --- | --- |
| `preview` | [1100 × 620 scene check](renders/preview.png) |
| `car` | [1400 × 880 studio still](renders/car_studio.png) |
| `save` | [Editable scene](roadster_flying_car.blend) without rendering |
| `hero` | [2560 × 1440 poster](renders/roadster_hero.png) and the editable scene |
| `anim` | [960 × 540 H.264 animation](renders/roadster_anim.mp4) from `AnimCam` |

**Save a copy of hand edits first.** The [generator](scripts/build_roadster.py) starts from an empty scene. Both `save` and `hero` overwrite the project’s Blender file, and render stages write to the same output paths each time.

## Change the jump

To try a longer jump, increase `V_LAUNCH` from its default of 21 m/s and run `preview` again. `RAMP_R` sets the radius and `RAMP_A_END` sets the exit angle in radians. The launch velocity follows the tangent at that angle.

The script solves `z(t) = z₀ + v_z t − ½ × 9.81 × t²` for ground contact, then spreads the trajectory across the frames between `F_DRIVE_END` and `F_LAND`. Changing the speed alters the path while keeping touchdown at the same frame. Move `F_LAND` to change airtime on screen and `F_TOTAL` to change when the shot ends. The flip is keyframed; the thruster plumes are visual effects.

<details>
<summary>Car construction, lighting and Blender compatibility</summary>

![Studio view of the Roadster model](renders/car_studio.png)

### The car

The roughly 4.9 × 1.96 × 0.8 m car is built from a lofted superellipse hull, boolean-cut wheel arches, and separate canopy /
aero / wheel / thruster parts. Local frame is **+X forward, +Z up, z = 0 at the ground
contact plane**, which is what lets the car sit exactly on the ramp surface and land cleanly.

- Loft **body** with real wheel arches (boolean difference, with roof margin so the cut never
  breaches the top surface)
- Dark **canopy** greenhouse
- Front **splitter**, underbody, rear **diffuser + fins**, active **wing**, mirrors
- Four wheels (tire / rim / hub / spokes)
- Two **main rear thruster bells** + five **attitude-control nozzles** + two belly **suction fans**
- Emissive thruster plumes with an **alpha gradient** (opaque at the nozzle, fading along the
  plume) and an animated emission strength that fades after landing

### Environment

SpaceX-style test site at dusk: Raptor test stand, floodlight towers, water towers, a line of
vehicles and a semi for the fly-over, all under a Nishita/scattering sky with a low warm sun,
cool fill and a warm rim light.

The script uses Blender 5.x’s `MULTIPLE_SCATTERING` sky setting (formerly `NISHITA`) and sets `image_settings.media_type` to `VIDEO` where available for MP4 output.

</details>

## License

[MIT](LICENSE) © 2026 Apoorv Darshan.
