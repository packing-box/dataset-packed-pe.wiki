Here is the script that was used to generate the Amber samples using CLI automation:

```python
#!/usr/bin/python3
from tinyscript import *

if __name__ == '__main__':
    initialize()
    for f in ts.Path("dataset-packed-pe", "not-packed").listdir():
        h = hashlib.sha256_file(str(f))
        out, err = ts.execute("amber -build -f '%s'" % f)
        logger.debug(f)
        packed = f.dirname.joinpath(f.stem + "_packed" + f.extension)
        try:
            if b"[!]" in out or h == hashlib.sha256_file(str(packed)):
                packed.remove()
            else:
                packed.rename(f.dirname.parent.joinpath("packed", "Amber", f.filename))
        except FileNotFoundError:
            continue
```