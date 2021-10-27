# Filters
* Use ABC as a column filter to find rows containing "ABC"
* Use =ABC to find rows with column values equal to "ABC"
* Use !ABC to find rows without "ABC"
* Use >N or <N to find rows with more or less N

# Hot keys
| Key | Description |
|-----|----------------|
|Ctrl + Mouse wheel| Change font size |
|Tab | Switch focus to the next control | 
|Ctrl + Tab | Switch focus to the previous control |

# Settings
Check `csvtab`-section in `c:\Users\%User%\AppData\Roaming\GHISLER\lsplugin.ini`
| Key | Default|
|-----|--------|
|font|Arial|
|font-size|16|
|max-file-size|10000000 (10mb)|
|header-row|1|

# How to build
```
set "dir=%cd%"
echo %dir%

rem 32bit, mingw64
pushd c:\mingw64\mingw32\bin
c:\mingw64\mingw32\bin\i686-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c -o %dir%/csvtab.wlx -m32 -s -Os -lgdi32 -lcomctl32

rem 64bit, mingw64
pushd c:\mingw64\mingw64\bin
c:\mingw64\mingw64\bin\x86_64-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c -o %dir%/csvtab.wlx64 -m64 -s -Os -lgdi32 -lcomctl32
```