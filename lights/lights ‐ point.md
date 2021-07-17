Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — point coordinates

Add a light that gets emitted from `coords` in all directions to the scene.

## Examples
- ```json
  {
      "type": "point",
      "color": [0, 1, 0],
      "coords": [[1.5, 1.5, 0]]
  }
  ```
  [![spheres with a point light in the center](https://user-images.githubusercontent.com/62714153/130120983-9a4ba3ec-264f-48aa-afa2-8bc5b293190b.png)](https://mathics3.github.io/mathics-threejs-backend/spheres-with-center-pointlight.html)
