Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — array of line-segment coordinates
- `opacity` (type: number) — default: `1`

Draw a line from the first coordinate to the last one.

## Examples
- ```json
  {
      "type": "line",
      "color": [1, 1, 0],
      "coords": [
          [[0, 0, 0]],
          [[1, 1, 1]]
      ]
  }
  ```
  [![line](https://user-images.githubusercontent.com/62714153/124355464-b37a5800-dbe7-11eb-8bc0-d2d59e17bb33.png)](https://mathics3.github.io/mathics-threejs-backend/yellow-line.html)

## Notes
-  Differently from WL's Line, our lines aren't affected by lightning and therefore don't have VertexNormals.
