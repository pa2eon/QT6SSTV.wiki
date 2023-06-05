Download the QSSTV software (clone it from Git, download a copy etc)

### To build the QSSTV code, execute the following commands
* cd {parent folder of qsstv software}
* mkdir src/build
* cd src/build
* ../qmake
* make -j2 ==> (the number after the letter 'j' indicates the number of cores to use to build the code)

If the code compiles correctly, you should now have the qsstv executable in the build directory which can be run using
* ./qsstv

### To Install the QSSTV code on your machine

* sudo make install
