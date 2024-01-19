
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