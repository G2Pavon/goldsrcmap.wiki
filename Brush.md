# Class `Brush`

Represents a brush defined by a list of faces. A brush is a convex polyhedron defined by the intersection of half-spaces.

## Attributes

| Attribute         | Type               | Description                                           | Note |
|-------------------|--------------------|-------------------------------------------------------|------|
| `id`              | `int`              | The unique identifier for the brush                   ||
| `faces`           | `list[Face]`       | The faces that compose the brush                       ||
| `face_counter`    | `int`              | Counter for assigning unique IDs to faces              ||
| `_vertices`       | `list[Point]`      | Cached list of vertices for the brush                  |To get value use [vertices property](https://github.com/G2Pavon/goldsrcmap/wiki/Brush#vertices) instead|
| `_origin`         | `Optional[Point]`  | Cached centroid of the brush                           |To get value use [origin property](https://github.com/G2Pavon/goldsrcmap/wiki/Brush#origin) instead|


## Methods:

##### `__init__`_(self, faces: Union[List[Face], None]=None)_

> Constructor method for the `Brush` class.

```Python
b = Brush()
```


```Python
# faces = [face1, face2, face3, face4...]
b = Brush(faces)
```

---

##### `add_face`_(self, *args: Union[Face, list[Face]])_

> Add face(es) to the brush.

```Python
# Add faces individually
b.add_face(face1)
b.add_face(face2)
```

```Python
# Add all faces at once
b.add_face(face1, face2)
```

---

##### `bounding_box_origin`_(self)_

> Return the origin of the bounding box enclosing the brush.

```Python
bbox_center = b.bounding_box_origin()
```

---

##### `centroid`_(self)_

> Return the origin (centroid) of the brush.


```Python
brush_origin = b.centroid()
```

---

##### `copy`_(self)_

> Create a deep copy of the brush.


```Python
b_copy = b.copy()
```

---

##### `has_texture`_(self, name: str, exact: bool = True)_

> Check if any brush face has a specific texture.

```Python
if b.has_texture('AAATRIGGER', exact=True)
   # ...
```

---

##### `move_by`_(self, x: float, y: float, z: float)_

> Move the brush by specified offsets.


```Python

b.move_by(10,10,10)
```

---

##### `move_to`_(self, x: float, y: float, z: float, centroid=True, bbox=False)_

> Move the brush to a specific coordinate.


```Python

b.move_to(256,256,0, centroid=True, bbox=False)
```

---

##### `replace_texture`_(self, old: str, new: str)_

> Replace a texture on faces that have the specified texture.


```Python

b.replace_texture('black', 'null')
```

---

##### `rotate_x`_(self, angle: float, center: Point = Point(0,0,0))_

> Rotate the brush around the X-axis.


```Python

b.rotate_x(45)
```

---

##### `rotate_y`_(self, angle: float, center: Point = Point(0,0,0))_

> Rotate the brush around the Y-axis.

```Python

b.rotate_y(45)
```

---

##### `rotate_z`_(self, angle: float, center: Point = Point(0,0,0))_

> Rotate the brush around the Z-axis.

```Python

b.rotate_z(45)
```

---

##### `rotate_xyz`_(self, phi, theta, psi)_

> Rotate the brush around the XYZ axes.

```Python

b.rotate_xyz(45,45,45)
```

---

##### `rotate_around_axis`_(self, angle: float, axis: Vector3)_

> Rotate the brush around a specified axis.

```Python

b.rotate_around_axis(45, Vector3(1,1,1))
```

---

##### `set_texture`_(self, new_texture: str)_

> Set a new texture for all faces in the brush.

```Python

b.set_texture('null')
```

---

##### `_get_vertices`_(self)_

> Return the vertices of the brush.

---
##### `__repr__`_(self)_

> Return a string representation of the brush.

---
##### `__iter__`_(self)_

> Return an iterator over the faces of the brush.

```Python
for face in b:
  # ...
```

## Properties:


---

##### `vertices`

> Get a list of vertices of the brush.

```Python
brush_verts = b.vertices
```

---

##### `origin`

> Get the origin (centroid) of the brush.

```Python
brush_origin = b.origin
```

---

##### `edges`

> Get a list of edges of the brush.

```Python
brush_edges = b.edges
```

---

[Next: Class Face](https://github.com/G2Pavon/goldsrcmap/wiki/Face)
