### Welcome to the wiki of the QT6SSTV project developed with QT6 <p>

For **QT creator version 6.2.4** we follow the next install;<p>

The Qsstv software will use the hamlib software.<br>
You can find the correct installation in the next link: https://www.linuxwolfpack.com/linuxmint_17_build_hamlib_fldigi_from_source.php <p>
After this install you have to update/install a few packages:<p>
* sudo apt-get install libhamlib-dev or libhamlib++-dev
* sudo apt-get install qt6-base-dev<p>
(qt6-base-dev-tools qt6-gtk-platformtheme qt6-qpa-plugins install automatically with qt6-base-dev)

When installed the QT-creator you have to give the next commands:<br>
* export export PATH=/opt/Qt/6.2.4/gcc_64/bin/:$PATH 
* ln -s /opt/Qt/6.2.4/gcc_64/bin/qmake /usr/bin/qmake  
To test if the installation is succesfull give the command:<br>
* qmake --version
And check if you can see the correct Qmake version (3.1) and QT version (6.2.4)

The installation off above is for Linux Mint version 21.1 or higher<br>
The 'onboard QT-runtime version' will be 6.2.4 so that is the main reason that we install the QT-creator version 6.2.4 and NOT 6.5 !<p>

=============================================================================<br>
The next lines will give file information when needed in the source code;<p>

The file **appglobal.cpp** = you find the next items;<br>
The line 'version'  number - in cleaning face placed on 10.0.00<br>
The line ' Organisation' is the hidden folder where the config file is placed.<br>
If you have changed this to your own radio-call .. the new settings will be saved their. <p>

Change in the file **qttsv.pro** the line:<br>
QT += core gui <br>
to .. <br>
_QT += core sql gui_<p>

If done .. all the errors with Qstring etc. will be gone !<p>
Files who will need **extra attention** about the lines/routine 'count()' who will be 'size()'  or 'length()'<P>
> sourcedecoder.cpp <br>
> drmtransmitter.cpp<br>
> reedsolomoncoder.cpp<br>
> jp2io.cpp<br>
> rigcontrol.cpp<br>
> appglobal.cpp<br>
> MOTSlideShow.cpp

To create the software without QT-creator use the extra installs as written before and then the next lines:
* git clone https://github.com/pa2eon/QT6SSTV<br>
Go inside the QT6SSTV folder<br>
* mkdir src/build
* cd src/build
* ../qmake
* make -j2            ==> j2 or j4 this depends your computer.
* sudo make install

### For QT version 6.5 creator users (not supported in this code): ###

In de source code you will find messages with the change call:<br>
'qsizetype QByteArray::count()' const is deprecated: Use size() or length() instead.<br>
To change we have to study the main routine function near this message. <p>
