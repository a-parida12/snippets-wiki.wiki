# Store DCM pixel array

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
