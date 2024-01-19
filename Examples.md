
***

```Python
import goldsrcmap as gsm

INPUT = 'src/test.map'
OUTPUT = 'src/test_edited.map'
TEXTURE = 'light_green'
CLASS_ENTITY_TO_TEXTURIZE = 'kz_climb_block'
Z_AXIS = gsm.Vector3(0,0,1)

m = gsm.load_map(INPUT)

for entity in m:
    if entity == CLASS_ENTITY_TO_TEXTURIZE:
        for brush in entity:
            for face in brush:
                if face.normal.is_parallel(Z_AXIS):
                    face.texture.name = TEXTURE

gsm.save_map(m, OUTPUT)
```
This script identifies faces within a specific entity whose normal is parallel to the Z-axis and changes the texture of those faces to a specified texture
|      Before          | After |
|----------------|-----|
|![image](https://github.com/G2Pavon/goldsrcmap/assets/14117486/50c2a4ec-1814-4180-8983-31b3b55ed78b)| ![image](https://github.com/G2Pavon/goldsrcmap/assets/14117486/1d892db5-f429-49aa-b435-b5a5ddb163f3)|

***

```Python
import goldsrcmap as gsm
import math

INPUT = 'src/test.map'
OUTPUT = 'src/test_edited.map'

m = gsm.load_map(INPUT)

def torus_knot(t):
    R = 1024  # Radius of the torus
    r = 512  # Radius of the tube
    a = math.sqrt(r)
    x = (R + r * math.cos(a * t)) * math.cos(t)
    y = (R + r * math.cos(a * t)) * math.sin(t)
    z = r * math.sin(a * t)
    return [x, y, z]

def curve_array(brush, curve_function, start_param: float, end_param: float, spacing: float):
    """Creates an array of brushes along a parametric curve"""
    array = []
    param = start_param
    while param <= end_param:
        point = curve_function(param)
        brush_copy = brush.copy()
        brush_copy.move_by(*point)
        array.append(brush_copy)
        param += spacing
    return array

result = curve_array(m.brushes[0], torus_knot, 0, 100, 0.1)
m.add_brush(result)

gsm.save_map(m, OUTPUT)
```
| Torus knot| |
|--|--|
| ![image](https://github.com/G2Pavon/goldsrcmap/assets/14117486/f0ffef38-1682-40d8-bff7-3a1fd5e237b7)| `R=1024` `r=512` `start_param=0` `end_param=20` `spacing=0.1` ![image](https://github.com/G2Pavon/goldsrcmap/assets/14117486/25a22a27-3588-4e9f-97da-a0a0f00ccaf0)|
| |`end_param=100`  <br> ![image](https://github.com/G2Pavon/goldsrcmap/assets/14117486/46eef30a-b439-4787-a7d5-5b33c3291241) ![image](https://github.com/G2Pavon/goldsrcmap/assets/14117486/c35051a9-5fa1-43f8-a3b6-ba4d8fff2d77)|