**Capturing efforts towards getting some of this running in Windows**

Required Software:

1. PostgreSQL and pg_config in PATH
2. pycairo: install pycairo via corresponding .whl here: http://www.lfd.uci.edu/~gohlke/pythonlibs/#pycairo
  1. then use pip install <filename>.whl to install pycairo
  2. Open Python and then ```import cairo``` to test
3. Install osgeo from http://www.lfd.uci.edu/~gohlke/pythonlibs/#gdal 
  1. pip install <filename>.whl

Now stuck: import fcntl is a stdlib module only available on *nix
