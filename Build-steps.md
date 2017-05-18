Temporal: 

This is the command line history of a successful Qt installation.
A script needs to be done out of this.

Note: Folders from Qt-rasp2-5.7.0.tar and qtdeps.tar have been included in the repository, under folder `./deps`

```
    1  ls
    2  pwd
    3  passwd
    4  ls /usr/lib/arm-linux-gnueabihf
    5  sudo apt-get update
    6  ls
    7  sudo apt-get updagrade
    8  sudo apt-get upgrade
    9  sudo reboot
   10  df -h
   11  scp -r karimcito@10.1.0.30:/Users/karimcito/PiOmxTextures_5.4.0-beta1_pi2_jessiel_5.7.0/copy /tmp
   12  cd /tmp/copy/
   13  tar -xvf Qt-rasp2-5.7.0.tar
   14  tar -xvf qtdeps.tar
   15  ls
   16  mv Qt-rasp2-5.7.0 /usr/local/
   17  mv qtdeps /usr/local/qtdeps
   18  sudo mv Qt-rasp2-5.7.0 /usr/local/
   19  sudo mv qtdeps /usr/local/qtdeps
   20  export LD_LIBRARY_PATH=/usr/local/qtdeps/lib
   21  export PATH=$PATH:/usr/local/qt5/bin:/usr/local/Qt-rasp2-5.7.0/bin
   22  cd $LD_LIBRARY_PATH
   23  cd /usr/local
   24  ls -l |grep qt
   25  ls -l |grep Qt
   26  export PATH=$PATH:/usr/local/Qt-rasp2-5.7.0/bin
   27  nano /etc/ld.so.conf.d/pot.conf
   28  ldconfig
   29  sudo ldconfig
   30  scp root@10.1.0.32:/usr/sbin/fnui /tmp/fnui
   31  /tmp/fnui -platform eglfs
   32  export LD_LIBRARY_PATH=/usr/local/qtdeps/lib:/usr/local/Qt-rasp2-5.7.0/lib
   33  /tmp/fnui -platform eglfs
   34  sudo apt-get install build-essential autoconf ccache gawk gperf mesa-utils zip unzip
   35  ls /opt/vc/lib/libGLESv2.so
   36  sudo ln -s /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0
   37  sudo ln -s /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0
   38  /tmp/fnui -platform eglfs
   39  sudo ln -s /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2
   40  /tmp/fnui -platform eglfs
   41  echo "deb http://apt.leandog.com/ jessie main" | sudo tee --append /etc/apt/sources.list
   42  sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys BDCBFB15
   43  sudo apt-get update
   44  sudo apt-get install -y qt5
   45  /tmp/fnui -platform eglfs
   46  cd
   47  git
   48  sudo apt-get install -y git
   49  git clone https://github.com/printr3d/formide-shared-ui -b test-new-tree
   50  cd formide-shared-ui/
   51  ls
   52  qmake
   53  make
   54  ./formide-touch -platform eglfs
   55  /tmp/fnui -platform eglfs
   56  ./formide-touch -platform eglfs
   57  sudo apt-get update && sudo apt-get install -y --no-install-recommends build-essential ca-certificates curl g++ gcc git libqt5qml5 libqt5quick5 libqt5sql5 qml-module-qt-websockets qml-module-qtquick-controls qml-module-qtquick-dialogs qml-module-qtquick-layouts qml-module-qtquick-particles2 qt5-default qtdeclarative5-dev python sqlite xinit xinput-calibrator xorg
   58  /tmp/fnui -platform eglfs
   59  pwd
   60  ls
   61  qmake
   62  cd formide-shared-ui/
   63  qmake
   64  make clean
   65  make
   66  make clean
   67  sudo apt-get update && sudo apt-get install -y --no-install-recommends build-essential ca-certificates curl g++ gcc git libqt5qml5 libqt5quick5 libqt5sql5 qml-module-qt-websockets qml-module-qtquick-controls qml-module-qtquick-dialogs qml-module-qtquick-layouts qml-module-qtquick-particles2 qt5-default qtdeclarative5-dev python sqlite xinit xinput-calibrator xorg
   68  top
   69  d
   70  sudo apt-get update
   71  apt-get update && apt-get install -y --no-install-recommends build-essential ca-certificates curl g++ gcc git libqt5qml5 libqt5quick5 libqt5sql5 qml-module-qt-websockets qml-module-qtquick-controls qml-module-qtquick-dialogs qml-module-qtquick-layouts qml-module-qtquick-particles2 qt5-default qtdeclarative5-dev python sqlite xinit xinput-calibrator xorg
   72  sudo apt-get install -y --no-install-recommends build-essential ca-certificates curl g++ gcc git libqt5qml5 libqt5quick5 libqt5sql5 qml-module-qt-websockets qml-module-qtquick-controls qml-module-qtquick-dialogs qml-module-qtquick-layouts qml-module-qtquick-particles2 qt5-default qtdeclarative5-dev python sqlite xinit xinput-calibrator xorg
   73  qmake
   74  make clean
   75  make
   76  ./formide-touch -platform eglfs
   77  QT_QPA_EGLFS_PHYSICAL_WIDTH=480 QT_QPA_EGLFS_PHYSICAL_HEIGHT=272 ./formide-touch -platform eglfs
   78  QT_QPA_EGLFS_WIDTH=480 QT_QPA_EGLFS_HEIGHT=272 ./formide-touch -platform eglfs
   79  QT_QPA_EGLFS_PHYSICAL_WIDTH=155 QT_QPA_EGLFS_PHYSICAL_HEIGHT=86 ./formide-touch -platform eglfs
   80  sudo reboot
   81  cd formide-shared-ui/
   82  ./formide-touch -platform eglfs
   83  exit
   84  echo $PATH
   85  exit
   86  ls
   87  cd formide-shared-ui/
   88  ./formide-touch -platform eglfs
   89  sudo apt-get install libhunspell-dev:armhf libice-dev:armhf libicu-dev libidn11-dev libiso9660-dev     libjasper-dev libjbig-dev:armhf libjconv-dev libjpeg8-dev:armhf libkrb5-dev     libldap2-dev:armhf libltdl-dev:armhf liblzo2-dev libmad0-dev libmicrohttpd-dev     libmodplug-dev libmp3lame-dev:armhf libmpeg2-4-dev libmysqlclient-dev     libncurses5-dev libnspr4-dev libnss3-dev libogg-dev:armhf libopenal-dev:armhf     libp11-kit-dev libpam0g-dev:armhf libpango1.0-dev libpcre++-dev libpcre3-dev     libpixman-1-dev libpng12-dev libprotobuf-dev libpthread-stubs0-dev:armhf     libpulse-dev:armhf librtmp-dev libsamplerate0-dev:armhf     libsdl-image1.2-dev:armhf libsdl1.2-dev libslang2-dev:armhf     libsm-dev:armhf libsmbclient-dev:armhf libspeex-dev:armhf     libsqlite3-dev libssh-dev libssh2-1-dev libssl-dev libstdc++6-4.6-dev     libtagcoll2-dev libtasn1-3-dev libtiff4-dev libtinfo-dev:armhf libtinyxml-dev     libts-dev:armhf libudev-dev libv8-dev libva-dev:armhf libvdpau-dev:armhf     libvorbis-dev:armhf libvpx-dev:armhf libwebp-dev:armhf libwibble-dev     libx11-dev:armhf libx11-xcb-dev libxapian-dev libxau-dev:armhf     libxcb-glx0-dev:armhf libxcb-render0-dev:armhf libxcb-shm0-dev:armhf     libxcb1-dev:armhf libxcomposite-dev libxcursor-dev:armhf libxdamage-dev     libxdmcp-dev:armhf libxext-dev:armhf libxfixes-dev libxft-dev libxi-dev     libxinerama-dev:armhf libxml2-dev:armhf libxmu-dev:armhf libxrandr-dev     libxrender-dev:armhf libxslt1-dev libxss-dev:armhf libxt-dev:armhf     libxtst-dev:armhf libxxf86vm-dev libyajl-dev libzip-dev linux-libc-dev:armhf     lzma-dev mesa-common-dev python-dev python2.7-dev x11proto-composite-dev     x11proto-core-dev x11proto-damage-dev x11proto-dri2-dev x11proto-fixes-dev     x11proto-gl-dev x11proto-input-dev x11proto-kb-dev x11proto-randr-dev     x11proto-record-dev x11proto-render-dev x11proto-scrnsaver-dev     x11proto-xext-dev x11proto-xf86vidmode-dev x11proto-xinerama-dev xtrans-dev     zlib1g-dev:armhf
   90  history 

```