Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — array of arrow line-segment coordinates
- `opacity` (type: number) — default: `1`

Draw an arrow with line segments from the first coordinate to the last one. The arrow's head ends on the last coordinate.

## Examples
- ```jsonc
  {
      "type": "arrow",
      "color": [1, 0, 0],
      "coords": [
          [[0, 0, 0]],
          [[1, 0, 0]],
          [[1, 1, 0]],
          [[1, 1, 1]]
      ],
      "opacity": 0.5, // 50% of opacity
  }
  ```
  [![red semi-transparent arrow](https://user-images.githubusercontent.com/62714153/132055488-964870bb-d1bb-4cb8-9eae-a47589f8c878.png)](https://mathics3.github.io/mathics-threejs-backend/red-arrow.html)
