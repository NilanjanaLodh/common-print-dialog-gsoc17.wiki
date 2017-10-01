The following wiki contains the complete instructions for setting up the common print dialog.

This project can be widely grouped into two parts : the frontend , and the various backends, and another module to enable the communication between them.

## Contributers and their work products:
* [Anshul](https://github.com/anshulgupta0803) (Frontend team)<br/>
  http://anshulgupta.me/common-print-dialog/
* [Rithvik](https://github.com/rithvikp1998) (Frontend team)<br/>
https://github.com/rithvikp1998/cpd
* [Abhijeet](https://github.com/dracarys09) (Backend team : Google cloud print)<br/>
https://github.com/dracarys09/gcp-backend/wiki
* [Nilanjana](https://github.com/nilanjanalodh) (Backend team : CUPS Backend + backend,frontend libraries)<br/>
https://nilanjanalodh.github.io/common-print-dialog-gsoc17/


## Set up
The different parts of the project have to be set up in the following order.
1. The CPD Backend and Frontend Libraries : https://github.com/NilanjanaLodh/OpenPrinting_CPD_Libraries <br/>
   Necessary for compilation of the backends, frontends; enables them to talk to each other.
2. The different backends.  <br/>
    Currently available: CUPS , GCP. Maybe installed in any order.
3. The Frontend

### Steps:

* Install all dependencies.
Here's the complete list of dependencies for the project
  * CUPS development package : `libcups2-dev`
  * GLIB 2.0 development package : `libglib2.0-dev`
  * librest : `librest-0.7-0`
  * libjson-glib libraries : `libjson-glib-.*`
  * Gnome Online Accounts development package : `libgoa-1.0-dev`
  * Gnome online account , control centre : `gnome-control-center` `gnome-online-accounts`
  * qt5-qmake
  * qtdeclarative5-dev
  * qml-module-qtquick-controls
  * qml-module-qtquick-controls2
  * qml-module-qtquick-templates2
  * qml-module-qtquick-dialogs
  * qml-module-qt-labs-settings
  * qml-module-qt-labs-folderlistmodel

   On debian based distros, you may run the following command to install all the dependencies<br/>
  `sudo apt -y install libcups2-dev libglib2.0-dev librest-0.7-0 "libjson-glib-.*" libgoa-1.0-dev gnome-control-
   center gnome-online-accounts qt5-qmake qtdeclarative5-dev qml-module-qtquick-controls qml-module-qtquick-
   controls2 qml-module-qtquick-templates2 qml-module-qtquick-dialogs qml-module-qt-labs-settings qml-module-qt-
   labs-folderlistmodel`

* Install the CPD Libraries <br/>
 `git clone https://github.com/NilanjanaLodh/OpenPrinting_CPD_Libraries.git` <br/>
 `cd OpenPrinting_CPD_Libraries` <br/>
 `./autogen && ./configure && make` <br/>
 `sudo make install` <br/>
 `sudo ldconfig`

* Install the backends(in any order)
  * CUPS Backend: <br/>
    `git clone https://github.com/NilanjanaLodh/OpenPrinting_CUPS_Backend` <br/>
    `cd OpenPrinting_CUPS_Backend` <br/>
    `./autogen && ./configure && make` <br/>
    `sudo make install` <br/>
  * GCP Backend <br/>
     * Set up your google account with gnome :<br/> 
          Open the GNOME Online Accounts: `gnome-control-center online-accounts`. <br/>
From there add your Google account and make sure "Files" is enabled.
    * Follow : 
      `https://github.com/dracarys09/gcp-backend` <br/>
      `cd gcp-backend/src/` <br/>
      `make` <br/>
      `sudo make install` <br/>

* Setting up the Frontend(QCPDialog Qt Library) <br/>
    `git clone https://github.com/anshulgupta0803/common-print-dialog.git`
    `mkdir build`<br/>
    `cd build`<br/>
    `qmake ..`<br/>
    `make`<br/>
    `sudo make install`<br/>

## Using/Testing the dialog 
QCPDialog is a Qt library which can be used in replacement of the current QPrintDialog. QCPDialog follows the exact same structure as that of QPrintDialog so the only change that the developer has to do is include the appropriate header file (QCPDialog.h) and the library (-lQCPDialog) and replace QPrintDialog(...) with QCPDialog(...) without changing the arguments to the function.

Here's a simple hello world application which only opens up this dialog: https://github.com/anshulgupta0803/printTest <br/>
To use it: <br/>
`qmake .`<br/>
`make all`
     
     
