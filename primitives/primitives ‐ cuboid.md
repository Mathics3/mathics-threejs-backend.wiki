Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — array of the cuboids' begins and ends
- `edgeForm` (type: object) — default: `{}`, object with the following properties:
  - `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color)) — edges' color, default: `[0, 0, 0]` (black edges)
  - `showEdges` (type: bool) — default: `true`
- `opacity` (type: number) — default: `1`

Draw cubes/parallelepipeds from the even-numbered positions to the odd ones.

## Examples
- ```jsonc
  {
      "type": "cuboid",
      "color": [1, 1, 1],
      "coords": [
          [[-1, -1, -1]], // cube begin
          [[0, 0, 0]],    // cube end
          [[0, 0, 0]],    // parallelepiped begin
          [[1, 2, 1]]     // parallelepiped end
      ],
      "edgeForm": { "showEdges": false }
  }
  ```
  [![cube and parallelepiped](https://user-images.githubusercontent.com/62714153/132067671-3ab97aca-df41-4f9a-9e75-76e62ee0016f.png)](https://mathics3.github.io/mathics-threejs-backend/cube-and-parallelepiped.html)
- ```jsonc
  {
      "type": "cuboid",
      "color": [0.25, 0, 0],       // dark red
      "coords": [
          [null, [0, 0, 0]],       // lower-left-front corner of the bounding box
          [null, [0.5, 0.5, 0.5]], // center of the bounding box
      ],
      "edgeForm": {
          "color": [0, 0, 1]       // blue
      },
      "opacity": 0.9               // 90% of opacity
  }
  ```
  [![red cube with blue-green edges](https://user-images.githubusercontent.com/62714153/129287808-b15d195d-39d0-4e7e-b10a-cb941e725c4c.png)](https://mathics3.github.io/mathics-threejs-backend/red-cube-with-blue-green-edges.html)
