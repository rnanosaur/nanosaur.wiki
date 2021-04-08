Install QEMU

```shell
sudo apt-get install qemu binfmt-support qemu-user-static -y
# Install the qemu packages
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

Build ROS2 Foxy for NVIDIA Jetson
Follow the guidelines from [jetson-containers](https://github.com/dusty-nv/jetson-containers)

```shell
git clone https://github.com/dusty-nv/jetson-containers
cd jetson-containers
./scripts/docker_build_ros.sh foxy
```

Optional test
```shell
./scripts/docker_test_ros.sh foxy
```
