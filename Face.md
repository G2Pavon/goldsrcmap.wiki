# Class `Face`

Represents a face defined by a plane and a texture.

## Attributes

| Attribute         | Type               | Description                                           | Note|
|-------------------|--------------------|-------------------------------------------------------|-----|
| `id`              | `int`              | The unique identifier for the face                    ||
| `plane`           | `Plane`            | The Plane that composes the face                       |
| `texture`         | `Texture`          | The texture definition                                ||
| `_vertices`       | `list[Point]`      | List of vertices ordered in clockwise                 |To get value use [vertices property](https://github.com/G2Pavon/goldsrcmap/wiki/Face#vertices) instead|
| `_edges`          | `list[Edge]`       | List of edges                                          |To get value use [edges property](https://github.com/G2Pavon/goldsrcmap/wiki/Face#edges) instead|



## Methods

##### `__init__`_(self, plane: Plane, texture: Texture)_

> Constructor method for the `Face` class.

```Python
f = Face()
```

---
##### `normal`

> Returns the normal vector of the face's plane.

```Python
normal_vec = f.normal
```


---
##### `texture_normal`

> Returns the normal vector of the face's texture.

```Python
t_normal = f.texture_normal
```
---

##### `vertices`

> Get a list of vertices of the face.

```Python
# Before you must call Brush vertices property `b.vertices`
list_face_verts = f.vertices 
```

---

##### `edges`

> Get a list of Edge object of the face.

```Python
# Before you must call Face vertices property `f.vertices`
list_face_edges = f.edges
```

---

##### `centroid`_(self)_

> Calculates the centroid of the face.

```Python
# Before you must use Brush vertices `b.vertices`
face_centroid = f.centroid() 
```

---

##### `copy`_(self)_

> Creates a deep copy of the face.

```Python

f_copy = f.copy()
```

---

##### `has_texture`_(self, text_name: str, exact: bool = True)_

> Checks if the face has a specific texture.

```Python
if f.has_texture('aaatrigger', exact=True):
  # ...
```

---

##### `is_valid`_(self, threshold: float = 1e-3)_

> Checks if the face is valid based on its geometry or the texture axis alignment.

```Python
if f.is_valid():
   # ...
```

---

##### `move_by`_(self, x: float, y: float, z: float)_

> Moves the face by specified offsets.

```Python
f.move_by(10,20,30)
```

---

##### `rotate_x`_(self, angle: float, center: Point)_

> Rotates the face around the X-axis.

```Python
f.rotate_x(45)
```

---

##### `rotate_y`_(self, angle: float, center: Point)_

> Rotates the face around the Y-axis.

```Python
f.rotate_y(45)
```

---
##### `rotate_z`_(self, angle: float, center: Point)_

> Rotates the face around the Z-axis.

```Python
f.rotate_z(45)
```

---
##### `rotate_xyz`_(self, phi, theta, psi)_

> Rotates the face around the XYZ axes.

```Python
f.rotate_xyz(45,45,45)
```

---

##### `rotate_around_axis`_(self, angle: float, axis: Vector3)_

> Rotates the face around a given axis.

```Python
f.rotate_around_axis(45, Vector3(1,1,1))
```

---
##### `set_texture`_(self, text_name: str)_

> Sets the texture name of the face.

```Python
f.set_texture('null')
```

---

##### `_add_vertex`_(self, vertex: Point)_

> Adds a vertex to the face.

---

##### `_get_edges`_(self)_

> Computes the edges of the face based on its vertices.

---

##### `__repr__`_(self)_

> Returns a string representation of the face.

---

##### `__iter__`_(self)_

> Return an iterator over the face plane points.

```Python
for point in f:
  # ...
```

---

##### `__contains__`_(self, other: Union[str, Point])_

> Checks if a texture or a point is present in the face plane.

```Python
if Point(32,32,32) in f:
 # ...
```

```Python
if 'aaatrigger' in f:
 # ...
```

---

[Next: Class Texture](https://github.com/G2Pavon/goldsrcmap/wiki/Texture)