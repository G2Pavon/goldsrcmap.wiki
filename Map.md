# Class `Map`

Represents the .map file with its entities stored in a list.

## Attributes

- `name` (str): The filename of the map.
- `path` (str): The path to the map file.
- `entities` (List[Entity]): List of entities in the map.
- `entity_counter` (int): Counter for assigning unique IDs to entities.

## Methods

##### `__init__`_(self, filename=None)_

> Constructor method for the `Map` class.

> **Parameters:**
> - `filename` (str, optional): The filename of the map.

---
##### `add_brush`_(self, *args: Union[Brush, List[Brush]])_

> Add brushes to the worldspawn entity.

> **Parameters:**
> - `*args` (Union[Brush, List[Brush]]): Variable number of brushes or list of brushes to be added.

---

##### `add_entity`_(self, *args: Union[Entity, List[Entity]])_

> Add entities to the map.

> **Parameters:**
> - `*args` (Union[Entity, List[Entity]]): Variable number of entities or list of entities to be added.

---

##### `copy`_(self)_

> Return a deepcopy of the current map instance, useful for backup.

---

##### `get_entity_by_brush`_(self, target_brush: Brush)_

> Return the parent entity of the specified brush.

> **Parameters:**
> - `target_brush` (Brush): The target brush.

> **Returns:**
> - `Union[Entity, None]`: The parent entity if found, else `None.

---

##### `__str__`_(self)_

> Return a string representation of the map.

> **Returns:**
> - `str`: A string representation of the map.

---

##### `__iter__`_(self)_

> Return an iterator over the Map entities.

> **Returns:**
> - `iter`: An iterator over the Map entities.

## Properties

##### `brushes`

> Get a list of all brushes in the map.

---

##### `brush_entities`

> Get a list of all brush entities in the map.

---

##### `faces`

> Get a list of all brush faces in the map.

---

##### `point_entities`

> Get a list of all point entities in the map.

---
##### `worldspawn`

> Get the worldspawn entity.

> **Returns:**
> - `Union[Entity, None]`: The worldspawn entity if found, else `None.
