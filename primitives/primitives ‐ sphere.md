Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — array of sphere centers
- `opacity` (type: number) — default: `1`
- `radius` (type: number) — default: `1`

Draw spheres.

## Examples
- ```json
  {
      "type": "sphere",
      "color": [0.6, 0.6, 0.6],
      "coords": [
          [[0, 0, 0]]
      ],
      "radius": 1
  }
  ```
  [![sphere](https://user-images.githubusercontent.com/62714153/124356019-60ee6b00-dbea-11eb-9256-96f2c104e6a9.png)](https://mathics3.github.io/mathics-threejs-backend/colorful-sphere.html)
