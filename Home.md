# ことの起こり
PCのCPUはIntel一色（最近はAMDのryzen が頑張っている）、組み込みの世界ではARM一強という状況の中で、RISC-Vが登場した。
 * [Wikipedia RISC-V](https://ja.wikipedia.org/wiki/RISC-V)
ARM と違って、BSDライセンスなCPUであり、ライセンス料を払わずにISA（命令セット）を使うことができる。

また、マイコンからPC用までスケーラブルなアーキテクチャらしい。ヘネパタ本第6版は、MIPSからRISC-Vへ置き換わったらしい。
# Sipeed Maix Bit Suit
 * [Sipeed MAix Bit Suit (液晶・カメラ付)](http://akizukidenshi.com/catalog/g/gM-14471/)
秋月で上記のものを発見し、購入。SwitchScienceでは、シリーズとして
 * [Sipeed Maixduino](https://www.switch-science.com/catalog/5707/)
 * [Sipeed Maix Bit](https://www.switch-science.com/catalog/5702/)
また、M5SticVというのもある。
 * [M5StickV](https://www.switch-science.com/catalog/5700/)
# 開発環境
VSCode に Platform.io 拡張をすると、k210 な環境ができるらしい。
1. VSCode を起動
1. [New Project]で新規プロジェクトを作成
 * Name：hello_world
 *  Board： Sipeed MAIX Bit With Mic
 * Framework: Kendryte Standalone SDK

![2019-08-1620-53-09_Sipeed_Maix_platform_io](https://user-images.githubusercontent.com/5336084/63167799-51ed8680-c06d-11e9-939a-1eb93e9b74db.png)



Standalone は　OSなし版、OSあり版は kendryte-freertos-sdk を選ぶ。

SDK を使って hello world するには、 cmake を使うらしい。

　* [Kendryte K210 standalone SDK](https://github.com/kendryte/kendryte-standalone-sdk)

このとき、K210 用ツールチェーンの場所を指定する必要がある。.vscode の launch.json を見ればわかる。
 * [（その２）M5StackをVSCODEとPlatformIOで開発する場合にはまったこと(LDF)](https://qiita.com/watarukato/items/455c74c625e178de385d)
```
$ cd （Platform.io で作成したプロジェクト）
$  tree .
.
└── hello_world
    ├── include
    │   └── README
    ├── lib
    │   └── README
    ├── platformio.ini
    ├── src
    └── test
        └── README
```
これがプロジェクトの初期状態となる。このあと、src の下に CMakeLists.txt を置き、ソースファイルを置くディレクトリ hello_world とビルド用ディレクトリ build を作成する。
```
$ cd src
$ mkdir hello_world build
```
CMakefileLists.txt の内容は以下のとおり。
```
$ cat CMakeLists.txt
cmake_minimum_required(VERSION 2.8)

project(hello_world C)

add_executable(hello hello.c)
$
```
このときのディレクトリ構成は
```
.
├── CMakeLists.txt
├── build
└── hello.c
```
cmake を使って Makefile を作成する。
```
$ cd build
$ cmake .. -DPROJ=hello_world -DTOOLCHAIN=~/.platformio/packages/toolchain-kendryte210/bin
-- The C compiler identification is GNU 7.4.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Configuring done
-- Generating done
CMake Warning:
  Manually-specified variables were not used by the project:

    PROJ
    TOOLCHAIN


-- Build files have been written to: ~/Projects/embedded/RISC-V/Projects/hello_world/src/build
$ ls 
CMakeCache.txt  CMakeFiles/  Makefile  cmake_install.cmake
$ make
Scanning dependencies of target hello
[ 50%] Building C object CMakeFiles/hello.dir/hello.c.o
[100%] Linking C executable hello

```
## 参考URL
 * [Maixduino K210/RISC-V マイコンでメガドライブエミュレーターを動作させる](https://another.maple4ever.net/archives/2709/)