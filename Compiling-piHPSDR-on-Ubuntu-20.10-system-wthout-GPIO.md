# Install System Reuqirements

<pre>sudo apt install -y build-essential git</pre>

# Install pihpsdr pre-requisites

<pre>sudo apt install -y libfftw3-dev libgtk-3-dev libasound2-dev libusb-1.0-0-dev libgpiod-dev libi2c-dev</pre>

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


# Edit the Makefile to comment out the GPIO option.

<pre>cd ~/github/pihpsdr</pre>

Using your favourite text editor load Makefile.

Find the line with:

<pre>GPIO_INCLUDE=GPIO</pre>

Comment out the line:

<pre>#GPIO_INCLUDE=GPIO</pre>

Save the save.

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


