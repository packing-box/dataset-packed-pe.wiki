Here is the script that was used to generate the TELock samples using GUI automation:

```python
import os
import pyautogui as pag
import time
from pywinauto.application import Application

app = Application(backend="win32").start("C:/Users/REM/Desktop/telock.exe")
dlg = app.window(title="tElock v0.98")

def pack(filename):
    fin = os.path.join("C:\\Users\\REM\\Desktop\\Notpacked-full", filename)
    bak = fin + ".bak"
    fout = os.path.join("C:\\Users\\REM\\Desktop\\TELock-Samples", "telock_" + filename)
    # open the input file
    dlg.menu_select("File->Open")
    dlg2 = app.window(title="Select a File...")
    dlg2.Edit1.type_keys(fin)
    dlg2.Open.click()
    del dlg2
    # click on "Lock File"
    # (with PyAutoGUI, as trying to click an object from the main dialog box through PyWinAuto crashes)
    pag.click(620, 590)
    # wait for the status to become "Ready..." and then go further
    button = None
    while not button:
        try:
            dlg3 = app.window(title="Error")
            dlg3.Button.click()
            del dlg3
        except:
            pass
        try:
            dlg3 = app.window(title="Confirm")
            dlg3.Yes.click()
            del dlg3
        except:
            pass
        button = pag.locateCenterOnScreen("C:/Users/REM/Desktop/telock-ready.png", grayscale=True)
    # now rename and move files
    # if the size is the same between the locked and the backup files, then it failed
    while True:
        try:
            if os.stat(bak).st_size == os.stat(fin).st_size:
                os.remove(fin)
                print("FAILURE")
                break
            else:
                os.rename(fin, fout)
                print("SUCCESS")
                break
        except PermissionError:
            time.sleep(1)
        except FileNotFoundError:
            break
    os.rename(bak, fin)

last_one = None
for f in os.listdir("Notpacked-full"):
    fout = os.path.join("C:\\Users\\REM\\Desktop\\TELock-Samples", "telock_" + f)
    if os.path.exists(fout):
        last_one = f

for f in os.listdir("Notpacked-full"):
    if last_one:
        if f == last_one:
            last_one = None
        continue
    m = "Packing '%s'..." % f
    m += " " * (40 - len(f))
    print(m, end="\t")
    pack(f)
```