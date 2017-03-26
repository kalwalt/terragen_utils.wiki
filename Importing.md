## Importing

You can import a single file or a multi tiled terrain.
While importing you can customize your terrain, you can choose to triangulate
the mesh, in this case mark the `triangulate` option.
You can also apply a different scaling ratio. Enabling the `Custom properties` tick box option a new menu will appear.
Use this feature only if you are sure of the result. Generally the dimension multiplied by the scale factor will return the final dimension in km. For this reason the `Units` measure should be set to _meters_ and length to _metric_.
You can also set different `BaseHeight` and `HeightScale` values, and here is also recommended to use only if you are sure of the result.

#### import Tiles

This option is only in the `dev` branch:
https://github.com/kalwalt/terragen_utils/tree/dev

With this option other settings will appear:

- `number tiles`:  choose the number of tiles to be imported

- `name file`:  this is a **mandatory option** , remember to add otherwise the importing process will fail. Write the name of the file without the `_x0_y0`, `_x00_y00` or `_x000_y000` final part. Example i have a file `terrain_x00_y00.ter` write:
`terrain`.

###### Additional informations to import tiled terrain.
Save the files in a single folder, the files must have the `_x0_y0`, `_x00_y00` or `_x000_y000` extension; choose, from your software package this saving option. Actually you an import 999 tiles but the limits is the memory available of your machine **!! Attention !!** you can freeze your computer while trying to import a too big terrain...
