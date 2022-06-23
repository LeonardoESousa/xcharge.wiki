## 1. if pip3 returns the following error:

```
Command "python setup.py egg_info" failed with error code 1 in ...
```

Update your pip through

```bash
python -m pip3 install --upgrade pip`
```

then, try install again

## 2. If you encounter the following error (ubuntu):

```
Failed building wheel for pillow
```

install the libraries typing

```bash
sudo apt install libjpeg8-dev zlib1g-dev
```
 
then, try install again
