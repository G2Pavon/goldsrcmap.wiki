# Class `Face`

Represents a face defined by a plane and a texture.

## Attributes

- `id` (int): The unique identifier for the face.
- `plane` (Plane): The plane that defines the face.
- `texture` (Texture): The texture definition.
- `_vertices` (list[Point]): List of vertices ordered in clockwise.
- `_edges` (list[Edge]): List of edges.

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

##### `vertices`_(self)_

> Get a list of vertices of the face.

```Python

# Before you must use Brush vertices b.vertices
list_face_verts = f.vertices 
```

---

##### `edges`_(self)_

> Get a list of edges of the face.

---

##### `centroid`_(self)_

> Calculates the centroid of the face.

---

##### `copy`_(self)_

> Creates a deep copy of the face.

---

##### `has_texture`_(self, text_name: str, exact: bool = True)_

> Checks if the face has a specific texture.

---

##### `is_valid`_(self, threshold: float = 1e-3)_

> Checks if the face is valid based on its geometry or the texture axis alignment.

---

##### `move_by`_(self, x: float, y: float, z: float)_

> Moves the face by specified offsets.

---

##### `rotate_x`_(self, angle: float, center: Point)_

> Rotates the face around the X-axis.

---

##### `rotate_y`_(self, angle: float, center: Point)_

> Rotates the face around the Y-axis.

---

##### `rotate_z`_(self, angle: float, center: Point)_

> Rotates the face around the Z-axis.

---

##### `rotate_xyz`_(self, phi, theta, psi)_

> Rotates the face around the XYZ axes.

---

##### `rotate_around_axis`_(self, angle: float, axis: Vector3)_

> Rotates the face around a given axis.

---

##### `set_texture`_(self, text_name: str)_

> Sets the texture name of the face.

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

---

##### `__contains__`_(self, other: Union[str, Point])_

> Checks if a texture or a point is present in the face plane.
