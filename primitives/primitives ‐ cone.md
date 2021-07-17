Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — array of cylinders' centers
- `edgeForm` (type: object) — default: `{}`, object with the following properties:
  - `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color)) — edges' color, default: `[0, 0, 0]` (black edges)
  - `showEdges` (type: bool) — default: `true`
- `radius` (type: number) — default: `1`
- `opacity` (type: number) — default: `1`

Draw cylinders from the even-numbered positions to the odd ones.

## Examples
- ```jsonc
  {
      "type": "cone",
      "color": [1, 1, 1],
      "coords": [
          [[0, 0, 0]],
          [[1, 1, 1]]
      ],
      "edgeForm": { "showEdges": false }
  }
  ```
  [![simple cone](https://user-images.githubusercontent.com/62714153/132915452-04463f5a-5043-429a-a60b-add012e8eefc.png)](https://mathics3.github.io/mathics-threejs-backend/cone.html)
- ```jsonc
  {
      "type": "cone",
      "color": [1, 1, 1],
	  "coords": [
		  [[-1, -1, -1]], // first cone begin
		  [[0, 0, 0]],    // first cone end
		  [[1, 1, 1]],    // second cone begin
		  [[0, 0, 0]]     // second cone end
      ],
      "edgeForm": { "color": [1, 0, 0] }
  }
  ```
  [![2 connected cones with edges](https://user-images.githubusercontent.com/62714153/132917033-263ade69-8fb1-450b-a5fa-9d380ec7d03d.png)](https://mathics3.github.io/mathics-threejs-backend/cones-with-edges.html)
