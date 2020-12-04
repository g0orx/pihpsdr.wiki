# Install System Reuqirements

<pre>sudo apt install -y build-essential git</pre>

# Install pihpsdr pre-requisites

<pre>sudo apt install -y libfftw3-dev libgtk-3-dev libasound2-dev libusb-1.0-0-dev libgpiod-dev libi2c-dev</pre>

# Setup gpio group

The GPIO devices are installed with root ownership. To be able to run as a user we create a '''gpio''' group that we can be a member of and also create a udev rule to create the gpio devices with a group id of '''gpio''' and set the permissions to read/write for the owner and group.

<pre>sudo addgroup --system gpio</pre>
<pre>sudo adduser $USER gpio</pre>

# Set gpio ownership and permissions on bootup

Create /etc/udev/rules.d/90-gpio.rules with:

<pre>KERNEL=="gpio*", OWNER="root", GROUP="gpio", MODE="660"</pre>

# Disable SPI interface ===

Edit /boot/firmware/config.txt and find the line with:

<pre>dtparams=spi=on</pre>

and change to:

<pre>dtparams=spi=off</pre>

# Fetch WDSP and piHPSDR source code from github

I would recommend creating a directory '''github''' to download the source into:

<pre>mkdir github</pre>
<pre>cd github</pre>

Download the source:

<pre>git clone https://github.com/g0orx/wdsp.git</pre>

<pre>git clone https://github.com/g0orx/pihpsdr.git</pre>

# Compile WDSP

<pre>cd ~/github/wdsp</pre>
<pre>make clean</pre>
<pre>make -j4</pre>
<pre>sudo make install</pre>

Copy libwdsp.so to the pihpsdr install directory:

<pre>cp libwdsp.so ~/github/pihpsdr/release/pihpsdr</pre>

# Compile pihpsdr

<pre>cd ~/github/pihpsdr</pre>
<pre>make clean</pre>
<pre>make -j4</pre>
<pre>make release</pre>

# Install pihpsdr

<pre>cd ~</pre>
<pre>tar xvf ~/github/pihpsdr/release/pihpsdr.tar</pre>
<pre>cd pihpsdr</pre>
<pre>sh ./install.sh</pre>




