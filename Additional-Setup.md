The project utilizes the [**pydub**](https://github.com/jiaaro/pydub) package for audio-file manipulation, which requires that a multimedia decoding library to function properly.  

You may use [**libav**](https://www.libav.org/) or [**ffmpeg**](http://ffmpeg.org/).

### Mac (using [homebrew](http://brew.sh/)):
```sh
# libav
brew install libav --with-libvorbis --with-sdl --with-theora

####    OR    #####

# ffmpeg
brew install ffmpeg --with-libvorbis --with-sdl2 --with-theora
```

### Linux (using [aptitude](https://wiki.debian.org/Aptitude)):
```sh
# libav
apt-get install libav-tools libavcodec-extra-53

####    OR    #####

# ffmpeg
apt-get install ffmpeg libavcodec-extra-53
```
### Windows:

  * Download and extract **libav** from Windows binaries [provided here](http://builds.libav.org/windows/).
  * Add the **libav** `/bin` folder to your PATH
