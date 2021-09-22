Nanosaur is based on [jetson-containers](https://github.com/dusty-nv/jetson-containers) with the Latest NVIDIA Jetpack, based ROS2 foxy.

There are two ways to build a nanosaur image, directly from your NVIDIA Jetson or on an x86 machine.

# Build on NVIDIA Jetson

Clone nanosaur repository `git clone https://github.com/rnanosaur/nanosaur.git` and build the image

```
cd $HOME/nanosaur_ws/src/nanosaur
docker build -f Dockerfile -t nanosaur/nanosaur:latest .
```

**Build nanosaur image need time!**

# Build on x86 platform

The following steps are mandatory to build the Nanosaur container on your x86 desktop. If you are working on your Jetson Nano, you can skip these steps.

## Install QEMU

These commands install QEMU and set the privilege on the container

```shell
sudo apt-get install qemu binfmt-support qemu-user-static -y
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

After that, you can rerun the same commands you have seen for a NVIDIA Jetson, such as:

```
cd $HOME/nanosaur_ws/src/nanosaur
docker build -f Dockerfile -t nanosaur/nanosaur:latest .
```