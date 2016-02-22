First install all the dependencies

By default Ubuntu and Suse Linux have already Python 2.7 installed. First update it and install python packet manager (pip).

```sh
sudo zypper install python-devel
sudo zypper install python-pip
sudo pip install --upgrade pip
```

Then install non-python libraries
```sh
sudo zypper install blas-devel lapack-devel cblas-devel
sudo zypper install libatlas3-devel gcc-fortran
sudo zypper install libpng12-devel
sudo zypper install freetype2-devel
```

And now scientific packages *numpy*, *scipy*, *matplolib*, *pandas*, *seaborn*
``` sh
sudo zypper install python-numpy python-numpy-devel
sudo zypper install python-scipy
sudo zypper install python-matplotlib
sudo zypper install python-pandas
sudo pip install seaborn
```

Install additional python packages for processing Excel spreadsheets
``` sh
sudo pip install openpyxl==1.8.6
sudo pip install xlwt
```

Installing PyQt5: Step 1. Install QT5 core development binaries
``` sh
sudo zypper install libqt5-qtbase-common-devel
```
**Note:** *if you are using modern openSUSE you may need to make alias to qt5-version of qmake*
``` sh
# for modern opensuse
sudo ln -s /usr/lib64/qt5/bin/qmake /usr/bin/qmake
```

Installing PyQt5: Step 2. Install *SIP*
``` sh
wget http://sourceforge.net/projects/pyqt/files/sip/sip-4.17/sip-4.17.tar.gz
tar -xvzf sip-4.17.tar.gz
cd sip-4.17/
python configure.py
make
sudo make install
cd ..
```

Installing PyQt5: Step 3. Install *PyQt5*
``` sh
wget http://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.5.1/PyQt-gpl-5.5.1.tar.gz
tar -xvzf PyQt-gpl-5.5.1.tar.gz
cd PyQt-gpl-5.5.1/
python configure.py
make
sudo make install
cd ..
```


If you don't have *GIT* installed, now is the best time to do that
``` sh
sudo zypper install git
```

Install *pyqtgraph* gui library
``` sh
git clone --branch develop https://github.com/pyqtgraph/pyqtgraph
cd pyqtgraph
sudo python setup.py install
cd ..
```

Finally download the *pygwa* repo and launch it!
``` sh
git clone --branch devel https://github.com/cdd1969/pygwa
cd pygwa
python pygwa.py
```




 
