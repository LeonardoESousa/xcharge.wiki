## 1. "egg_info" error

if pip3 returns the following error:

```
Command "python setup.py egg_info" failed with error code 1 in ...
```

Update your pip through

```bash
python3 -m pip install --upgrade pip
```

then, install again

## 2. Pillow error

If you encounter the following error (ubuntu):

```
Failed building wheel for pillow
```

install the libraries typing

```bash
sudo apt install libjpeg8-dev zlib1g-dev
```
 
then, install again

## 3. "kmc" alias does not work

If kmc command is not recognized after installation process, the install process in the default path (/home/user/.local/lib/pythonXX/site-packages) failed. To fix that, reinstall it with root privileges

```
sudo pip3 install .
```
or set to the python path of our machine


```
pip3 install --install-option="--prefix=your_path" kmc
```