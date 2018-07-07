# Frequently Asked Questions

**Why is the `-v, --verbose` flag is having significant impact on the program performance**  
This is currently a known issue([#180](https://github.com/nficano/pytube/issues/180)) with the [pytube](https://github.com/nficano/pytube) package that the program uses to download videos from YouTube.  

**I'm experiencing issues when using the `-p, --playlist` option**  
This could be due to the fact that some playlist URLs include an ampersand (**&**), which conflict with the python argument parser, [argparse](https://docs.python.org/3/library/argparse.html). You can circumvent this issue by wrapping the URL in quotation marks or escaping the ampersand.  

**I'm experiencing issues displaying the `curses-menu` on Windows**  
The [curses-menu](https://github.com/pmbarrett314/curses-menu) package relies on the `curses` library that comes bundled with python on Linux and MacOS, though Windows users can get a third-party build for your python version and platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/#curses).  


----

#### If you have a question that isn't addressed here, feel free to [create an issue](https://github.com/tterb/yt2mp3/issues/new)  