# PySide vs PyQt    

- [Pretty good thread on PySide vs PyQt AskUbuntu](http://askubuntu.com/questions/140740/should-i-use-pyqt-or-pyside-for-a-new-qt-project)

- qtpandas supports both PySide and PyQt.

# PySide
- As of December 2016 PySide uses Python version >= 3.4. So if you have the latest version of python see [setting up the virtual environment](https://github.com/draperjames/qtpandas/wiki/Installation-Guide#setting-up-the-virtual-environment)    
 
## Install a binary version (For Python 3.4 or 2.7 on Windows 32 or 64-bit)
- If you want to install in a virtual environment activate it.
- Download the [binary version](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyside) that matches version of python environment that you are in.
    - for example if you have Python 3.4 on Window 64-bit then download `PySide‑1.2.2‑cp34‑none‑win_amd64.whl`
- From the command prompt `cd` to the directory where you downloaded the `.whl` file.
- Finally run `pip install PySide‑1.2.2‑cp34‑none‑win_amd64.whl`    

## Other methods for installing PySide     
- [Install on Windows with MCVS compiler](http://pyside.readthedocs.io/en/latest/building/windows.html)
- [Install on Windows](http://wiki.qt.io/PySide_Binaries_Windows)
- [Install on Mac or Linux](http://pythoncentral.io/install-pyside-pyqt-on-windows-mac-linux/)

# PyQt4/5    
## Install on Windows    
- [Download from the source](https://riverbankcomputing.com/software/pyqt/download)
## Install on Mac or Linux
- [Guide to install for Mac and Linux](http://pythoncentral.io/install-pyside-pyqt-on-windows-mac-linux/)

If you have any difficulty making qtpandas work in any of these environments please open an issue and be as descriptive as possible. Or feel free to submit an edit to this wiki.