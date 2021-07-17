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
      "type": "cylinder",
      "color": [0.5, 0.5, 0.5],
      "coords": [
          [[0, 0, 0]],
          [[1, 1, 1]],
      ],
      "opacity": 0.5,
      "edgeForm": { "showEdges": false }
  }
  ```
  ![cylinder with labels](https://user-images.githubusercontent.com/62714153/127582372-001693bf-1c3a-421e-949f-e874ca842a05.png)
- ```jsonc
  {
      "type": "cylinder",
      "color": [1, 1, 1],
      "coords": [
          [[-1, -1, -1]], // first cylinder begin
          [[0, 0, 0]],    // first cylinder end
          [[0, 0, 0]],    // second cylinder begin
          [[1, 1, 1]]     // second cylinder end
      ],
      "edgeForm": { "showEdges": false }
  }
  ```
  [![2 connected cylinders](https://user-images.githubusercontent.com/62714153/132054219-99848ce8-124e-4144-b555-dcaaeab2724c.png)](https://mathics3.github.io/mathics-threejs-backend/connected-cylinders.html)
- ```jsonc
  {
      "type": "cylinder",
      "color": [1, 1, 1],
      "coords": [
          [null, [0.25, 0.25, 0.25]],
          [null, [0.75, 0.75, 0.75]]
      ],
      "edgeForm": { "color": [0, 1, 0] },
      "radius": 0.25
  }
  ```
  [![cylinder with green edges](https://user-images.githubusercontent.com/62714153/132054985-9ed1a610-a0d2-41eb-b0ba-1ffbbec551a3.png)](https://mathics3.github.io/mathics-threejs-backend/cylinder-with-green-edges.html)
