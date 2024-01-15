# Class `Entity`

Represents an entity in a .map file with properties and associated brushes.

## Attributes

- `properties` (dict): Dictionary of entity properties.
- `brushes` (List[Brush]): List of brushes associated with the entity.
- `id` (int): Unique identifier for the entity.
- `brush_counter` (int): Counter for assigning unique IDs to brushes.

## Methods

##### `__init__`_(self)_

> Constructor method for the `Entity` class.

##### `classname`_(self)_

> Get the classname value of the entity.

> **Returns:**
> - `str`: Classname value.

##### `origin`_(self)_

> Get the origin of the entity.

> **Returns:**
> - `Union[Point, None]`: Origin of the entity as a Point object.

##### `is_point_entity`_(self)_

> Check if the entity is a point entity.

> **Returns:**
> - `bool`: True if the entity is a point entity, False otherwise.

##### `is_brush_entity`_(self)_

> Check if the entity is a brush entity.

> **Returns:**
> - `bool`: True if the entity is a brush entity, False otherwise.

##### `faces`_(self)_

> Get a list of faces associated with the entity.

> **Returns:**
> - `List[Face]`: List of faces associated with the entity.

##### `vertices`_(self)_

> Get a list of vertices associated with the entity.

> **Returns:**
> - `List[Point]`: List of vertices associated with the entity.

##### `add_brush`_(self, *args: Union[Brush, List[Brush]])_

> Add brush(es) to the entity.

> **Parameters:**
> - `*args` (Union[Brush, List[Brush]]): Variable number of brushes or list of brushes to be added.

##### `move_by`_(self, x: float, y: float, z: float)_

> Moves the entity by specified offsets.

> **Parameters:**
> - `x` (float): Offset in the x-axis.
> - `y` (float): Offset in the y-axis.
> - `z` (float): Offset in the z-axis.

##### `move_to`_(self, x: float, y: float, z: float, centroid: bool=True, bbox: bool=False)_

> Move the entity to a specific coordinate.

> **Parameters:**
> - `x` (float): Target x-coordinate.
> - `y` (float): Target y-coordinate.
> - `z` (float): Target z-coordinate.
> - `centroid` (bool, optional): Whether to use the centroid of brushes (default: True).
> - `bbox` (bool, optional): Whether to use the bounding box of brushes (default: False).

##### `__repr__`_(self)_

> Return a string representation of the entity.

> **Returns:**
> - `str`: String representation of the entity.

##### `__iter__`_(self)_

> Return an iterator over the entity's brushes.

> **Returns:**
> - `iter`: Iterator over the entity's brushes.

##### `__setitem__`_(self, key: str, value: str)_

> Set an item in the entity's property dictionary.

> **Parameters:**
> - `key` (str): Property key.
> - `value` (str): Property value.

##### `__getitem__`_(self, key: str)_

> Get the value of a key property.

> **Parameters:**
> - `key` (str): Property key.

> **Returns:**
> - `str`: Property value.

##### `__contains__`_(self, key: str)_

> Check if a key is present in the entity's property dictionary.

> **Parameters:**
> - `key` (str): Property key.

> **Returns:**
> - `bool`: True if the key is present, False otherwise.

##### `__eq__`_(self, other)_

> Compare the entity with another object (or string for checking classname).

> **Parameters:**
> - `other`: Object or string for comparison.

> **Returns:**
> - `bool`: True if equal, False otherwise.
