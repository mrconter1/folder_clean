folder_clean
===========

This package allows you to easily specify a folder path and a list of items to exclude from a folder clean.

Install
-------------

```
pip install folder-clean
```

Usage
-------------

The following code imports the folder_clean library and cleans a folder.

```python3
from folder_clean import clean

folder_path = "C:\\Users\\username\\Documents\\Projects"
items_to_exclude = ["movies", "notes.txt", "family_pictures"]

clean(folder_path, items_to_exclude)

```

`clean` deletes every file and folder directly inside `folder_path` whose name is not in the exclude list. It builds paths with a backslash, so it works on Windows only.


Contribution
----------------------------------------

Feel free to contribute in any way.
