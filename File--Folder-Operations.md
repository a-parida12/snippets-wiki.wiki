# replace a file substring

```bash

# replace substring "_mask.png"

for i in *_mask.png
do 
    mv "$i" "${i%_mask.png}.png"
done

```

# python file downloader

```python

import urllib.request



for i in range(300,700):
	try:
		urllib.request.urlretrieve(f"https://data.lhncbc.nlm.nih.gov/public/Tuberculosis-Chest-X-ray-Datasets/Shenzhen-Hospital-CXR-Set/CXR_png/CHNCXR_{i:04d}_1.png", f"./CHNCXR_{i:04d}_1.png")
	except Exception:
		continue

```