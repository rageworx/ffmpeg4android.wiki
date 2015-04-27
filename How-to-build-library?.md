### Before we go ... ###
Before you starting to make it to build a library from cloned source code, check these issue.
- Lastest android NDK tool-chain.
- Environmnet setting completed.<br>
  you can check using this command for NDK has environment configured.<br>
~~~
env | grep "NDK"
~~~

---
### Build a library ###
You can see JNI directroy in cloned position.<br>
Just get into JNI and type this <br>
~~~
./rebuild-ffmepg.sh
~~~
Or build one binary for using this script.<br>
~~~
./build-ffmpeg.sh <your target>
~~~
Your target must be one of these:
- neon
- tegra3
- tegra2
- v6_vfp
- v6_2
- v5te
- x86_atom
- mips

Currently x86_atom not makes result. it will be fixed in shortly.

---
### After complete to buil a library ###
You should check your built library on "libs" directory in each different targets.

---
### Is included DTS ? ###
Never.<br>
By reason of something license issue, you can not include these CODECS in your releasing app.
- DCA
- DTS
- AC3
- EAC3
- MLP

But you can change including parser, demuxer and decoder in config-ffmpeg.sh. (Absolutely not recommended)