Here is the script used to check for executables present in the subfolders of packed samples that have the same SHA256 than not packed samples.

```python
#!/usr/bin/env python
# -*- coding: UTF-8 -*-
from tinyscript import *

def check(base=None, reference=None, **kwargs):
    hashes = []
    for f in ts.Path(base).joinpath(reference).walk():
        hashes.append(hashlib.sha256_file(f))
    for d in ts.Path(base).walk(filter_func=lambda d: d.is_dir() and not any(n in d.parts for n in [".git", reference])):
        logger.info("Checking %s..." % d)
        for f in d.listdir(filter_func=lambda x: x.is_file()):
            if hashlib.sha256_file(f) in hashes:
                logger.warning("Found %s" % f)


if __name__ == '__main__':
    parser.add_argument("base", type=ts.folder_exists, help="base folder containing the datasets")
    parser.add_argument("-r", "--reference", type=ts.folder_exists, default="not-packed", metavar="REF",
                        help="reference folder containing the not packed files",
                        note="this folder is relative to the base folder")
    initialize()
    check(**vars(args))
```