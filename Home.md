# Status

## problem 1

I can not build swiftSwiftPrivate.dll.

```
[10/24] Linking CXX shared library bin\swiftSwiftPrivate.dll
FAILED: bin/swiftSwiftPrivate.dll lib/swift/windows/i686/swiftSwiftPrivate.lib
cmd.exe /C "cd . && "C:\Program Files\CMake\bin\cmake.exe" -E vs_link_dll --intdir=stdlib\private\SwiftPrivate\CMakeFiles\swiftSwiftPrivate-windows-i686.dir --manifests  -- C:\PROGRA~2\MICROS~1.0\VC\bin\link.exe /nologo stdlib\private\SwiftPrivate\windows\i686\SwiftPrivate.obj  /out:bin\swiftSwiftPrivate.dll /implib:lib\swift\windows\i686\swiftSwiftPrivate.lib /pdb:bin\swiftSwiftPrivate.pdb /dll /version:0.0 /machine:X86 /INCREMENTAL:NO   -LIBPATH:C:/Users/omochi/work/swift-source/build/swift/./lib/swift/windows/i686 -LIBPATH:C:/Users/omochi/work/swift-source/build/swift/./bin/../lib/swift/windows/i686 -LIBPATH:C:/Users/omochi/work/swift-source/build/swift/./bin/../lib/swift/windows -LIBPATH:C:/Users/omochi/work/swift-source/icu/lib/icuuc.lib -LIBPATH:C:/Users/omochi/work/swift-source/icu/lib/icuin.lib -LIBPATH:C:\Users\omochi\work\swift-source\build\llvm\.\lib lib\swift\windows\i686\swiftCore.lib kernel32.lib user32.lib gdi32.lib winspool.lib shell32.lib ole32.lib oleaut32.lib uuid.lib comdlg32.lib advapi32.lib  && cd ."
   ライブラリ lib\swift\windows\i686\swiftSwiftPrivate.lib とオブジェクト lib\swift\windows\i686\swiftSwiftPrivate.exp を作成中
SwiftPrivate.obj : error LNK2001: 外部シンボル "__T0s16TextOutputStreamMp" は未解決です。
bin\swiftSwiftPrivate.dll : fatal error LNK1120: 1 件の未解決の外部参照
LINK failed. with 1120
```

Related information.

https://github.com/apple/swift/pull/5904

> We get linker errors (unresolved external symbol _TMps16TextOutputStream) linking swiftPrivate.dll.

## problem 2

`swiftc.exe` put object into temporary directory.

`C:\\Users\\omochi\\AppData\\Local\\Temp\\saa-b17929.o`

And it does not emit object and library.