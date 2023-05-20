Welcome to the wiki of the QT6SSTV project developed with QT6 ( Vs. 6.5.x )<p>

In de source code you will find messages with the change call:<br>
'qsizetype QByteArray::count()' const is deprecated: Use size() or length() instead.<br>
To change we have to study the main routine function near this message. <p>

The file appglobal.cpp = you find the 'version'  number - in cleaning face placed on 10.0.00<p>

Change in the file qttsv.pro the line:<br>
QT += core gui <br>
to .. <br>
QT += core sql gui<p>

If done .. all the errors with Qstring etc. will be gone !<p>

In the file 'appglobal.cpp'  you will find the basic setup parms for the program.<br>
The line ' Organisation' is the hidden folder where the config file is placed.<br>
If you have changed this to your own radio-call .. the new settings will be saved their. 

