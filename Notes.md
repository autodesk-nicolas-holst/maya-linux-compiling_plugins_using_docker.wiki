Created by Nicolas Holst, last modified on Feb 26, 2019

My setup: 

machine runs Centos 7
two docker images one for centos6 and one for centos7
two terminal windows:
one to run the docker session in
a second one to control the docker (commit, ps)
Maya is running as thin client on the machine
only the include and lib folders are copied into the containers
in the docker we're root, so not worried about user rights


Install docker:

curl -fsSL https://get.docker.com/ | sh
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $(whoami)

Create centos 6 image:

two ways:
mkdir CentOS-Docker

cd CentOS-Docker

wget https://github.com/CentOS/sig-cloud-instance-images/raw/311d80f2e558eba3a6ea88c387714ae2e4175702/docker/Dockerfile
wget https://github.com/CentOS/sig-cloud-instance-images/blob/311d80f2e558eba3a6ea88c387714ae2e4175702/docker/centos-6-20150615_2019-docker.tar.xz?raw=true
mv centos-6-20150615_2019-docker.tar.xz\?raw\=true centos-6-20150615_2019-docker.tar.xz
docker build .
or (which I haven't tried)
sudo docker pull centos:6

Create centos 7 image:

sudo docker pull centos:7

Run an image/container:

sudo docker run -it <image id/container id>

Stop running an image/container:

just run exit to terminate the bash session


Commit a container / take a snapshot of a container:

sudo docker ps
get the container id from the table that's printed
sudo docker commit  <container id> <new container name>


Copy file to the container:

sudo docker cp <local path and filename> <container id>:<path and filename>

Copy files from the container:

sudo docker cp <container id>:<path and filename> <local path and filename> 


Setup base rpm's:

not all of these may be required
yum install tar bzip2 glibc-devel.i686 glibc-devel zlib-devel texinfo texi2html wget
yum install mesa-libGL-devel mesa-libGLU-devel libXt-devel libxml2 libxml2-devel cmake make


Setup compiler:

gcc447 on centos6:
yum install gcc
dts21 on centos6:
wget -O /etc/yum.repos.d/slc6-devtoolset.repo http://linuxsoft.cern.ch/cern/devtoolset/slc6-devtoolset.repo
yum install --nogpgcheck devtoolset-2
dts61 on centos7:
yum install centos-release-scl-rh
yum install devtools-6-gcc
yum install devtools-6-gcc-g++


Setup devkit:

copy devkit file to container
unzip the lib and include folder from the right maya install
export MAYA_LOCATION=...
export DEVKIT_LOCATION=-...


Copy Maya files:

in the Maya install
create a tar.gz archive of the lib folder
create a tar.gz archive of the include/maya folder


Activating the compiler environment in the container:

dts21:
sc; enable devtoolset-2 bash
or from a script: source /opt/rh/devtoolset-2/enable
dts61:
scl enable devtoolset-6 bash
or from a script: source /opt/rh/devtoolset-6/enable


Folder structure:

home
devkitBase-maya<version>
devkit
plug--ins
maya<version>
lib
include
maya


Makefile/source code file naming:

2018 and older:
source file name = pluginMain.cpp
plugin name = pluginMain.so
take one of the sample Makefiles and modify it so it uses the above names (basically strip out any reference to the plugin in the names so that the above source and plugin names work
2019:
TODO


Container overview:

Maya 2019
centos7/dts61:v3
Maya 2018
centos6/dts21:v3
Maya 2017
centos6/dts21:v3
Maya 2016
centos6/gcc447:v1
centos6/dts21:v3
Maya 2015
TODO


Future plans:

create a script that copies the file to the container, renames files, compiles and then copies the plugin back out again
web interface that provides a front end for the above script
