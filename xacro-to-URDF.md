If you want to convert nanosaur .xacro file to URDF

# Install

sudo apt install ros2-foxy-xacro

# Convert

```
cd nanosaur_core/src/nanosaur/nanosaur_description/urdf
xacro nanosaur.urdf.xml > nanosaur.urdf
```
## Option convertion

If you want to add an extra option

```
xacro nanosaur.urdf.xml covert_type:=realsense > nanosaur.urdf
```


Reference:
* https://automaticaddison.com/how-to-convert-a-xacro-file-to-urdf-and-then-to-sdf/