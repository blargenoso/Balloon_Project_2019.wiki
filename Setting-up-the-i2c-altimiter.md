# To enable the i2c altimiter we are using on this project, follow these commands (make sure you are connected to the internet)
## On raspibian:
>sudo apt-get install build-essential libi2c-dev i2c-tools python-dev libffi-dev
## On arch linux:
>pacman -S base-devel

>pacman -S i2c-tools

## once we have that installed, the rest is the same for both versions
>pip install cffi

>pip install smbus-cffi

>pip install git+https://github.com/bivab/smbus-cffi.git

>git clone https://github.com/bivab/smbus-cffi.git
