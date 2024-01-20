# Class `Map`

Represents the .map file with its entities stored in a list.

## Attributes

| Attribute       |Type        | Description                                 | Note |
|-----------------|------------|---------------------------------------------|------|
| `name`            |`str`         | The filename of the map                     |Automatically assigned when the map is loaded, not use when create a map from scratch|
| `path`            |`str`         | The path to the loaded map file             |Currently unused|
| `entities`        |`list[Entity]`| List of entities in the map                 ||
| `entity_counter`  |`int`         | Counter for assigning unique IDs to entities||

## Methods

##### `__init__`_(self, filename=None)_

> Constructor method for the `Map` class.

> **Parameters:**
> - `filename` (str, optional): The filename of the map.

  ```python
# Create a map from scratch
m = Map()
  ```

---
##### `add_brush`_(self, *args: Union[Brush, List[Brush]])_

> Add brushes to the worldspawn entity.

> **Parameters:**
> - `*args` (Union[Brush, List[Brush]]): Variable number of brushes or list of brushes to be added.

  ```python

# Add brushes individually
m.add_brush(brush1)
m.add_brush(brush2)
  ```
```Python
# Add all brushes at once
m.add_brush(brush1, brush2)
```

```Python
# Add a list of brushes
list_brushes = [brush1, brush2]
m.add_brush(list_brushes)
```

---

##### `add_entity`_(self, *args: Union[Entity, List[Entity]])_

> Add entities to the map.

> **Parameters:**
> - `*args` (Union[Entity, List[Entity]]): Variable number of entities or list of entities to be added.

```Python
# Add entities individually
m.add_entity(ent1)
m.add_entity(ent2)
  ```
```Python
# Add all entities at once
m.add_brush(ent1, ent2)
```

```Python
# Add a list of entities
list_entities = [ent1, ent2]
m.add_brush(*list_entities)
```

---

##### `copy`_(self)_

> Return a deepcopy of the current map instance, useful for backup.

```Python
m_copy = m.copy()
```

---

##### `get_entity_by_brush`_(self, target_brush: Brush)_

> Return the parent entity of the specified brush.

> **Parameters:**
> - `target_brush` (Brush): The target brush.

> **Returns:**
> - `Union[Entity, None]`: The parent entity if found, else `None.

```Python

entity = m.get_entity_by_brush(brush1)
```

---
##### `get_entity_by_class`_(self, name: str)_
> Return a list of entities with a specified classname.

> **Parameters:**
> - `name` (str): The classname value

> **Returns:**
> - `List[Entity]`

```Python
m.get_entity_by_class('func_door')
```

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

```Python
# Instead of `for entity in m.entities:`
for entity in m:
   # ...
```
---
##### `__contains__`_(self)_

> Check if an Entity or Brush instance is in Map

> **Returns:**
> - `bool`: True if entity or brush is in map, False otherwise.

```Python
ent1 = Entity()
ent2 = Entity()
b = Brush()
m.add_entity(ent1)
m.add_brush(b)

if ent1 in m: # True
  # ...
if ent2 in m: # False
  # ...
if b in m: # True
  # ...
```


## Properties

##### `brushes`

> Get a list of all brushes in the map.

```Python
list_brushes = m.brushes
```

---

##### `brush_entities`

> Get a list of all brush entities in the map.

```Python
list_brush_entities = m.brush_entities
```

---

##### `faces`

> Get a list of all brush faces in the map.

```Python
list_faces = m.faces
```

---

##### `point_entities`

> Get a list of all point entities in the map.

```Python
list_point_entities = m.point_entities
```

---
##### `worldspawn`

> Get the worldspawn entity.

> **Returns:**
> - `Union[Entity, None]`: The worldspawn entity if found, else `None.

```Python
world = m.worldspawn
```

---

[Next: Class Entity](https://github.com/G2Pavon/goldsrcmap/wiki/Entity)