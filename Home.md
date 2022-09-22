Welcome to the snippets-wiki wiki!

# Renaming Files and Folders


### replace a file substring

```bash

# replace substring "_mask.png"

for i in *_mask.png
do 
    mv "$i" "${i%_mask.png}.png"
done

```