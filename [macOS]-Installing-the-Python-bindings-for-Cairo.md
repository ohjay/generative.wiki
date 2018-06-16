Download and unpack the latest `pycairo-XX.tar.gz` release from [https://github.com/pygobject/pycairo/releases](https://github.com/pygobject/pycairo/releases). Then run
```
cd pycairo-XX
export PKG_CONFIG_PATH=/usr/X11/lib/pkgconfig
brew install pkg-config
brew install cairo
python setup.py build
python setup.py install
python setup.py test
```
