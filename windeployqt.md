1. Open trax project in Qt and `build`

```cmd
REM add QT's bin directory to PATH to get access to `windeployqt`
set PATH=%PATH%;C:\Qt\Qt5.10.0\5.10.0\msvc2017_64\bin

REM set home directory for Visual Studio
set VCINSTALLDIR=C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC

REM use `windeployqt`
windeployqt C:\Users\Kyle\build-tray-Desktop_Qt_5_10_0_MSVC2017_64bit-Debug\bin\Tray.exe

```