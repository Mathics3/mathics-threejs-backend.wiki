Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — initial light position in [spherical polar coordinates](https://en.wikipedia.org/wiki/Spherical_coordinate_system)

Add an infinitely far camera-follower light to the scene.

## Examples
- ```json
  {
      "type": "directional",
      "color": [1, 1, 1],
      "coords": [[2, 2, 2]]
  }
  ```
  [![white sphere with directional light](https://user-images.githubusercontent.com/62714153/124366244-a465cb00-dc24-11eb-89b1-1def0fa902c5.png)](https://mathics3.github.io/mathics-threejs-backend/sphere-with-directional-light.html)
- ```json
  {
      "type": "directional",
      "color": [1, 0.5, 0],
      "coords": [[1, 1, 1]]
  }
  ```
  [![objects in directional light](https://user-images.githubusercontent.com/62714153/132074588-92e2ac07-739f-43af-bae5-a58851bdecf7.png)](https://mathics3.github.io/mathics-threejs-backend/objects-in-directional-light.html)
