Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — array of polyhedrons' center
- `edgeForm` (type: object) — default: `{}`, object with the following properties:
  - `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color)) — edges' color, default: `[0, 0, 0]` (black edges)
  - `showEdges` (type: bool) — default: `true`
- `edgeLength` (type: number) — default: `1`
- `opacity` (type: number) — default: `1`
- `subType` (type: string) — it can be one of the following: `'tetrahedron'`, `'octahedron'`, `'dodecahedron'`, or `'icosahedron'`

Draw polyhedrons.

## Examples
- ```jsonc
  {
      "type": "uniformPolyhedron",
      "color": [1, 0.5, 0.5],
      "coords": [
          [[0, 0, 0]]
      ],
      "opacity": 0.5, // 50% of opacity
      "subType": "tetrahedron"
  }
  ```
  [![tetrahedron with black edges](https://user-images.githubusercontent.com/62714153/132068045-92b01717-a929-4db1-af42-ce3b1a681e37.png)](https://mathics3.github.io/mathics-threejs-backend/tetrahedron.html)
- ```json
  {
      "type": "uniformPolyhedron",
      "color": [1, 0.5, 1],
      "coords": [
          [[0, 0, 0]]
      ],
      "edgeForm": { "showEdges": false },
      "subType": "octahedron"
  }
  ```
  [![octahedron](https://user-images.githubusercontent.com/62714153/126911669-676e0096-b629-4477-9cfd-aeae91fede40.png)](https://mathics3.github.io/mathics-threejs-backend/octahedron.html)
- ```jsonc
  {
      "type": "uniformPolyhedron",
      "color": [0.5, 0.5, 1],
      "coords": [
          [[0, 0, 0]],
          [[2, 2, 2]],
      ],
      "edgeForm": { "showEdges": false },
      "opacity": 0.7, // 70% of opacity
      "subType": "dodecahedron"
  }
  ```
  [![dodecahedron](https://user-images.githubusercontent.com/62714153/126911774-29aa3ebe-b4f6-46de-be72-4d8e9503dcb0.png)](https://mathics3.github.io/mathics-threejs-backend/dodecahedron.html)
- ```json
  {
      "type": "uniformPolyhedron",
      "color": [0, 1, 0.4],
      "coords": [
          [[0, 0, 0]]
      ],
      "edgeForm": { "showEdges": false },
      "subType": "icosahedron"
  }
  ```
  [![icosahedron](https://user-images.githubusercontent.com/62714153/132074123-b93d315a-6e6c-401c-a8cb-7ace21eee6cc.png)](https://mathics3.github.io/mathics-threejs-backend/icosahedron.html)
- ```jsonc
  {
      "type": "uniformPolyhedron",
      "color": [1, 1, 1],
      "coords": [
          [[0, 0, 0]]
      ],
      "edgeForm": { "showEdges": false },
      "edgeLength": 10,
      "subType": "dodecahedron"
  }
  ```
  ![dodecahedron with edge length 10](https://user-images.githubusercontent.com/62714153/127578174-0d049364-b1cc-4ddb-bfe2-8b0de6949110.png)
