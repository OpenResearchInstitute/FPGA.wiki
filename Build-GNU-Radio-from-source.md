# Build the UHD libraries

* sudo apt-get install python-mako libusb-1.0-0-dev

* mkdir ~/src # if it doesn't already exist

* cd ~/src

* git clone https://github.com/EttusResearch/uhd

* cd uhd

* git tag -l # see the list of tags

* git checkout <the_latest_tag>

* cd host

* mkdir build

* cd build

* cmake -DCMAKE_INSTALL_PREFIX=/usr ../

* nice make -j2 

* make test

* sudo make install

* sudo ldconfig

* uhd_find_devices

# Build libhackrf...

* "cd ~/src"

* "git clone https://github.com/mossmann/hackrf.git"

* "cd hackrf/host"

* "mkdir build"

* "cd build"

* "cmake -DCMAKE_INSTALL_PREFIX=/usr ../"

* "nice make -j2"

* "sudo make install"

# Rebuild GNU Radio

* cd ~/src

* mkdir gnuradio

* cd gnuradio

* wget -t 1000 http://gnuradio.org/releases/gnuradio/gnuradio-3.7.10.1.tar.gz

* gunzip gnuradio-3.7.10.1.tar.gz

* tar xvf gnuradio-3.7.10.1.tar.gz

* cd gnuradio-3.7.10.1

* mkdir build

* cd build

* cmake -DCMAKE_INSTALL_PREFIX=/usr ../

* nice make -j2

* make test # Had a few failures, mostly related to tests that appeared related to polar coordinates. Not sure why, but we'll proceed

* sudo make install

* sudo ldconfig

# Build osmocom Gnu Radio Blocks from [[http://sdr.osmocom.org/trac/wiki/GrOsmoSDR]]

* "cd ~/src"

* "git clone git://git.osmocom.org/gr-osmosdr"

* "cd gr-osmosdr"

* "mkdir build"

* "cd build"

* "cmake -DCMAKE_INSTALL_PREFIX=/usr ../"

* "nice make -j2"

* "sudo make install"