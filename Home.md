Welcome to the rpi_configuration_and_test_gstreamer010 wiki!

Configuration of Yocto (dora)  - for RaspberryPi

`
mkdir ~/rpi
cd ~/rpi

git clone -b dora git://git.yoctoproject.org/poky.git
cd poky
git clone -b dora git://git.yoctoproject.org/meta-raspberrypi
git clone -b dora https://github.com/openembedded/meta-openembedded.git`


Prepare build:
`cd ~/rpi
 source ./poky/oe-init-build-env ./build
 `







Testing WebCam -> /dev/fb0:

`
gst-launch v4l2src ! video/x-raw-yuv,format=\(fourcc\)YUY2,width=640,height=480 ! ffmpegcolorspace ! fbdevsink device=/dev/fb0

`
