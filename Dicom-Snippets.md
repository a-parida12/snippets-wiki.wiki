# Store DCM pixel array Segmentation

``` python
from pydicom import dcmread
import imageio
import numpy as np


import glob
dir= "/home/abhijeet/Datasets/CXR_Seg/BELARUS/segs/"
all_dcms = glob.glob(dir + "*.dcm")

for dcm_path in all_dcms:
    name = int(dcm_path.split('/')[-1].split('-')[0])
    ds = dcmread(dcm_path).pixel_array
    ds[ds>0]=1
    imageio.imwrite(f'/home/abhijeet/Datasets/CXR_Seg/BELARUS/segs/{name}.png', np.uint8(ds*255))
    
```

# Store DCM pixel array Image
```python

for dcm_path in all_dcms:
    name = '_'.join(dcm_path.replace(dir, '').split('/')[:-1])
    ds = dcmread(dcm_path)
    ds_pixel = ds.pixel_array
    ds_pixel -= ds_pixel.min()
    ds_pixel = ds_pixel / ds_pixel.max()
    if ds.PhotometricInterpretation == 'MONOCHROME1':
        ds_pixel = 1 - ds_pixel

    if 'LL' not in ds.ViewPosition:
        imageio.imwrite(f'{dir}{name}.png', np.uint8(ds_pixel*255))
    
```
