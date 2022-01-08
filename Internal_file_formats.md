# Internal file formats

The BGCtoolkit makes use of objects of the BGC, BGCCollection and BGCProtein classes from [BGClib](BGClib). Currently, these objects are stored on disk by simple object serialization using Python's [Pickle module](https://docs.python.org/3/library/pickle.html). For example:

```python
bgc = BGC("myfile.gbk")
with open("myfile.bgc", "wb") as f:
    pickle.dump(bgc, f)
```
