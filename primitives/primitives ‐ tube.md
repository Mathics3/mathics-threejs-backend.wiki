Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — draw a tube passing through these coordinates
- `opacity` (type: number) — default: `1`
- `radius` (type: number) — default: `1`

Draw a tube.

## Examples
- ```json
  {
      "type": "tube",
      "color": [1, 1, 1],
      "coords": [
          [[0, 0, 0]],
          [[1, 1, 1]]
      ]
  }
  ```
  [![simple tube](https://user-images.githubusercontent.com/62714153/132913555-356785e3-e665-4a51-bd25-aa0d887f31e0.png)](https://mathics3.github.io/mathics-threejs-backend/simple-tube.html)
- ```json
  {
      "type": "tube",
      "color": [1, 1, 1],
      "coords": [
      	[[0, 0, 0]],
      	[[1, 0, 0]],
      	[[1, 1, 0]],
      	[[1, 1, 1]],
      	[[1, 0, 1]],
      	[[0, 0, 1]],
      	[[0, 1, 1]],
      	[[0, 1, 0]]
      ],
      "radius": 0.1
  }
  ```
  [![complex tube](https://user-images.githubusercontent.com/62714153/132913865-4e92d610-8144-4f6f-b606-fed3804489e8.png)](https://mathics3.github.io/mathics-threejs-backend/complex-tube.html)
