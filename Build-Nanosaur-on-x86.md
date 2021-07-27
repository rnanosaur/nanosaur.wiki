The following steps are mandatory to build the Nanosaur container on your x86 desktop. If you are working on your Jetson Nano, you can skip these steps.

# Install QEMU

These commands install QEMU and set the privilege on the container

```shell
sudo apt-get install qemu binfmt-support qemu-user-static -y
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

# Build ROS2 Foxy for NVIDIA Jetson

Nanosaur is made from a [base image](https://github.com/rnanosaur/nanosaur_base) based from [jetson-containers](https://github.com/dusty-nv/jetson-containers).