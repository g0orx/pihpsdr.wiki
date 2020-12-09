It is recommended to use a 4GB or 8GB version of the Raspberry Pi 4 when runnung Ubuntu 20.10 64 bit.

# Install System Reuqirements

<pre>sudo apt install -y build-essential git</pre>

# Install pihpsdr pre-requisites

<pre>sudo apt install -y libfftw3-dev libgtk-3-dev libpulse-dev libpulse-mainloop-glib0 libusb-1.0-0-dev libgpiod-dev libi2c-dev</pre>

# Setup gpio group

The GPIO devices are installed with root ownership. To be able to run as a user we create a '''gpio''' group that we can be a member of and also create a udev rule to create the gpio devices with a group id of '''gpio''' and set the permissions to read/write for the owner and group.

<pre>sudo addgroup --system gpio
sudo adduser $USER gpio</pre>

# Set gpio ownership and permissions on bootup

Create /etc/udev/rules.d/90-gpio.rules with:

<pre>KERNEL=="gpio*", OWNER="root", GROUP="gpio", MODE="660"</pre>

# Disable SPI interface

Edit /boot/firmware/config.txt and find the line with:

<pre>dtparams=spi=on</pre>

and change to:

<pre>dtparams=spi=off</pre>

# Fetch WDSP and piHPSDR source code from github

I would recommend creating a directory '''github''' to download the source into:

<pre>mkdir github
cd github</pre>

Download the source:

<pre>git clone https://github.com/g0orx/wdsp.git
git clone https://github.com/g0orx/pihpsdr.git</pre>

# Compile WDSP

<pre>cd ~/github/wdsp
make clean
make -j4
sudo make install</pre>

Copy libwdsp.so to the pihpsdr install directory:

<pre>cp libwdsp.so ~/github/pihpsdr/release/pihpsdr</pre>

# Compile pihpsdr

<pre>cd ~/github/pihpsdr
make clean
make -j4
make release</pre>

# Install pihpsdr

<pre>cd ~
tar xvf ~/github/pihpsdr/release/pihpsdr.tar
cd pihpsdr
sh ./install.sh</pre>

To enable the Desktop short cut, Right mouse click on the icon created on the Desktop and select Allow Launching.





