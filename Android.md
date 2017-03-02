- Install android studio  
https://developer.android.com/studio/index.html

- Open Android studio and install NDK,LLDB  and CMake tools. For this follow instruction here : https://developer.android.com/ndk/guides/index.html

- If you are using Android Studio on Windows system you should also enable symboling link creation for you user or run git as Administrator ( http://answers.perforce.com/articles/KB/3472/?q=enabling&l=en_US&fs=Search&pn=1 )

- Open project : <local branch>/android-studio

- accept all download requirement.

- build and run on AVD or real device

_NDK r13b need patch for build ASM file, you need to replace "android.toolchain.cmake" ( in your Android Studio installation folder AndroidStudio\sdk\ndk-bundle\build\cmake ) by "<local branch>/Scripts/android.toolchain.cmake". 
for more information about this patch : https://android.googlesource.com/platform/ndk.git/+/5e2e42a4eb0e637f6ad31520ef6e015dbd2dca58%5E%21/_
