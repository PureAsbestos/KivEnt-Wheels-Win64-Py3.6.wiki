# Tutorial
Welcome to my tutorial for compiling KivEnt for Python 3.6 on Windows!
First, let me say that not everything in this tutorial may be accurate, and if you run across any errors please feel free to notify me. That being said, let's get started.

## 0. Python

   It goes without saying that you will need Python. These particular instructions are geared toward Python 3.6 however, so make sure you have that.

## 1. MinGW

   If you haven't already, install MinGW-w64 from here:

   [https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download](URL)

   Set it up for your version of Windows (32/64 bit gcc) and make sure its `bin` folder is in your PATH.

## 2. GLEW

   You'll need to download GLEW from here:
   
   [https://sourceforge.net/projects/glew/files/glew/2.1.0/glew-2.1.0-win32.zip/download](URL)

   Copy the `include/GL` folder into the `include` folder for your Python installation. Copy the contents of the `lib/Release/YOUR-VERSION-OF-WINDOWS` (of course, replacing YOUR-VERSION-OF-WINDOWS with your version of Windows) to the `libs` folder for your Python installation.

## 3. Visual Studio 2017

   If you don't have VS2017 and don't plan to use it, you can always just install the BuildTools from here:

   [https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017](URL)

   Once it has installed, copy `vcruntime140.dll` into the correct sub-directory in your Python folder, `PCbuild\amd64` on 64-bit windows, or `PCbuild\i386` on 32-bit windows. Example location of `vcruntime140.dll` is shown below.

   `C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools\VC\Tools\MSVC\14.11.25503\bin\Hostx64\x64\vcruntime140.dll`

## 4. GIT

   Make sure you have GIT, and that it is in your PATH. It can be downloaded here:

   [https://git-scm.com/download/win](URL)

## 5. Kivy

   Make sure you have Kivy installed. instructions are here:

   [https://kivy.org/docs/installation/installation-windows.html](URL)

## 6. Set distutils.cfg

   In the `Lib\distutils` sub-directory of your Python installation, create a file called `distutils.cfg` and paste the following into it:

   ```
   [build]  
   compiler = mingw32
   ```

## 7. Patch cygwincompiler.py

   In the `Lib\distutils` sub-directory of your Python installation, there is a file called `cygwincompiler.py`. Replace this:

   ```python
   def get_msvcr():
       """Include the appropriate MSVC runtime library if Python was built
       with MSVC 7.0 or later.
       """
       msc_pos = sys.version.find('MSC v.')
       if msc_pos != -1:
           msc_ver = sys.version[msc_pos+6:msc_pos+10]
           if msc_ver == '1300':
               # MSVC 7.0
               return ['msvcr70']
           elif msc_ver == '1310':
               # MSVC 7.1
               return ['msvcr71']
           elif msc_ver == '1400':
               # VS2005 / MSVC 8.0
               return ['msvcr80']
           elif msc_ver == '1500':
               # VS2008 / MSVC 9.0
               return ['msvcr90']
           elif msc_ver == '1600':
               # VS2010 / MSVC 10.0
               return ['msvcr100']
           else:
               raise ValueError("Unknown MS Compiler version %s " % msc_ver)
   ```

   with this:

   ```python
   def get_msvcr():
       """Include the appropriate MSVC runtime library if Python was built
       with MSVC 7.0 or later.
       """
       msc_pos = sys.version.find('MSC v.')
       if msc_pos != -1:
           msc_ver = sys.version[msc_pos+6:msc_pos+10]
           if msc_ver == '1300':
               # MSVC 7.0
               return ['msvcr70']
           elif msc_ver == '1310':
               # MSVC 7.1
               return ['msvcr71']
           elif msc_ver == '1400':
               # VS2005 / MSVC 8.0
               return ['msvcr80']
           elif msc_ver == '1500':
               # VS2008 / MSVC 9.0
               return ['msvcr90']
           elif msc_ver == '1600':
               # VS2010 / MSVC 10.0
               return ['msvcr100']
           elif msc_ver == '1900':
               # VS2017 / MSVC 14.0
               return ['vcruntime140']
           else:
               raise ValueError("Unknown MS Compiler version %s " % msc_ver)
   ```

## 8. Download

   You will need to download the KivEnt packages with GIT. There is a shell script in this repository that should be able to do this step and the next one for you, but you can do it manually. Open a command prompt and type the following:

   ```bash
   cd %TEMP%
   git clone -b master https://github.com/kivy/cymunk
   git clone -b master https://github.com/kivy/kivent
   ```
   

## 9. Compile

   We are finally ready to compile! In a command prompt, type the following:
   ```bash
   cd %TEMP%
   set KIVENT_USE_SETUPTOOLS='True'
   set CYMUNK_USE_SETUPTOOLS='True'
   python -m pip install --upgrade pip
   python -m pip install ./cymunk
   cd kivent/modules
   python -m pip install ./core
   python -m pip install ./cymunk
   python -m pip install ./particles
   python -m pip install ./projectiles
   python -m pip install ./maps
   ```
## 10. You are done!
   At this point, you should have a working installation of KivEnt/Cymunk! If you want to build wheels for them, just replace the final `install` keyword with `wheel`. You may have to do `python -m pip install --upgrade wheel` first.