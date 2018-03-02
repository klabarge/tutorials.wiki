## Windows
1. Open trax project in Qt and `build`

   ```cmd
   REM add QT's bin directory to PATH to get access to `windeployqt`
   REM TODO, determine location via https://superuser.com/questions/539666/how-to-get-the-visual-studio-installation-path-in-a-batch-file#answer-992252
   set PATH=%PATH%;C:\Qt\Qt5.10.0\5.10.0\msvc2017_64\bin

   REM set home directory for Visual Studio
   set VCINSTALLDIR=C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC

   REM use `windeployqt`
   windeployqt C:\Users\Kyle\build-tray-Desktop_Qt_5_10_0_MSVC2017_64bit-Debug\bin\Tray.exe
   ```

1. The only missing DLL was `ucrtbased.dll`, which I placed in the BIN directory.

## Mac

   ```bash
   $~: macdeployqt /Users/kyle/build-tray-Desktop_Qt_5_10_0_clang_64bit-Debug/bin/Tray.app
   ```

## Linux