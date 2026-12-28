# Geometry JSON API

The character builder accepts these `geometry` objects inside `vec3d.model.v1` parts. Coordinates are integers in the shared 0–1000 model space: X right, Y up from the floor, Z toward the front. X and Z center at 500. `parent` groups objects; `object.position` translates that group and its children.

| Type | Geometry fields | Use |
| --- | --- | --- |
| `loft` | `sections: [[y,cx,cz,halfWidth,halfDepth], ...]`, optional `segments` | Connected body volumes. Use several cross-sections for shaped limbs, torsos, helmets, and boots. Width and depth are half sizes. |
| `sweep` | `path: [[x,y,z], ...]`, `radius`, optional `radii`, `segments`, `radialSegments` | Catmull-Rom tube for curved trim, cables, and limbs. |
| `nurbs_curve` | `controlPoints: [[x,y,z,w], ...]`, optional `degree`, `radius`, `radii`, `segments`, `radialSegments` | Rational NURBS tube for smooth curves. Use 3–32 points, degree 2–5, and positive weights `w` (usually 1). |
| `nurbs_surface` | `controlPoints: [[[x,y,z,w], ...], ...]`, optional `degreeU`, `degreeV`, `segmentsU`, `segmentsV` | Smooth open patch for curved armor, capes, and panels. Use a rectangular 3–12 by 3–12 grid; outer rows are U and inner points are V. Weights are usually 1. |
| `revolve` | `profile: [[radius,y], ...]`, optional `segments` | Round, rotationally symmetric volumes. |
| `extrude` | `outline: [[x,y], ...]`, `depth`, optional `bevel` | Flat plates with optional bevel. |
| `primitive` | `shape`, optional `position`, `scale` or `size` | Small details. Shapes: `sphere`, `ellipsoid`, `box`, `rounded_box`, `capsule`, `cylinder`, `cone`, `torus`. Dimensions are full sizes. |

Example curved tube:

```json
{"type":"nurbs_curve","degree":3,"controlPoints":[[500,900,500,1],[520,940,500,1],[540,970,510,1],[535,995,520,1]],"radius":8,"segments":48}
```

Use lofts or revolves for the main silhouette, NURBS patches for broad curved surfaces, and curves for continuous trim. Keep details attached to their base parts and reuse material IDs.
