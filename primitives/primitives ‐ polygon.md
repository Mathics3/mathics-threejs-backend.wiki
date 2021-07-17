Properties:
- `color` (type: [color](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-color))
- `coords` (type: [coord[]](https://github.com/Mathics3/mathics-threejs-backend/wiki/types-%E2%80%90-coord)) — array of ordered points tracing the boundary of the polygon
- `opacity` (type: number) — default: `1`

Draw a polygon with no holes in it, its vertices are `coords`, it can be non-coplanar and non-triangular.

## Examples
- ```jsonc
  {
      "type": "polygon",
      "color": [1, 1, 1],
      "coords": [
          [[0, 0, 0]],
          [[0, 0, 1]],
          [[0, 1, 1]]
      ],
      "opacity": 0.4 // 40% of opacity
  }
  ```
  [![triangular polygon](https://user-images.githubusercontent.com/62714153/126035627-7ec8b9c8-fd73-484b-a068-c012d3cf62ea.png)](https://mathics3.github.io/mathics-threejs-backend/yellow-triangle.html)
- ```json
  {
      "type": "polygon",
      "color": [1, 1, 0],
      "coords": [
          [[0, 0, 0]],
          [[0, 1, 0]],
          [[0, 1, 1]],
          [[0, 0, 1]]
      ]
  }
  ```
  [![coplanar polygon](https://user-images.githubusercontent.com/62714153/126035229-22392652-fe53-42ef-a43a-bafa09751874.png)](https://mathics3.github.io/mathics-threejs-backend/coplanar-polygon.html)
- ```jsonc
  {
      "type": "polygon",
      "color": [0, 0.5, 0.5],
      "coords": [
          [[0, 0, 0]],
          [[0, 1, 1]],
          [[1, 1, 1]],
          [[1, 0, 1]]
      ],
      "opacity": 0.9 // 90% of opacity
  }
  ```
  [![polygon with multiple faces, aka non-triangular and non-coplanar polygon](https://user-images.githubusercontent.com/62714153/126035403-775283b1-0fc2-47e4-bcf2-a9bf03c55639.png)](https://mathics3.github.io/mathics-threejs-backend/multi-face-polygon.html)
