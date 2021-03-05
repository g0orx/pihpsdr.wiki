# Install System Requirements
(Note: this uses homebrew to install the required packages)

<pre>xcode-select --install
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install portaudio
brew install fftw
brew install gtk+3
brew install pkg-config
brew install git</pre>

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