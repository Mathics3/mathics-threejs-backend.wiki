Properties:
- `angle` (type: number) —  the maximum angle in radians of light dispersion (upper bound is pi/2), default: pi/2
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord))
- `target` (type: [coord](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord))

Add a spotlight to the scene.

## Examples
- ```json
  {
      "type": "spot",
      "color": [1, 1, 0],
      "coords": [[2, 2, 2]],
      "target": [[0, 0, 0]]
  }
  ```
  [![sphere with yellow spotlight](https://user-images.githubusercontent.com/62714153/124366733-2f949000-dc28-11eb-8cfb-5de18d991859.png)](https://mathics3.github.io/mathics-threejs-backend/yellow-spotlight.html)
