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

~~SDK を使って hello world するには、 cmake を使うらしい。~~

　* [Kendryte K210 standalone SDK](https://github.com/kendryte/kendryte-standalone-sdk)

VSCode と platform.io + kendryte-freertos-sdk だと、cmake は不要。ビルドに必要な情報は、.vscode 以下の
 + c_cpp_properties.json
 + extensions.json
 + launch.json

に設定済み。なので、 src ディレクトリ以下にソースコードを追加するだけで、ビルドできる。
src/hello.c を作り、 ctrl+shift+B を押すと、
[実行するビルドタスクの選択]というリストが表示されるので、[PlatformIO:build hello_world] を選択する。
```
> Executing task in folder hello_world: platformio run <

Processing sipeed-maix-bit-mic (platform: kendryte210; board: sipeed-maix-bit-mic; framework: kendryte-standalone-sdk)
-----------------------------------------------------------------------------------------------------------------
Verbose mode can be enabled via `-v, --verbose` option
CONFIGURATION: https://docs.platformio.org/page/boards/kendryte210/sipeed-maix-bit-mic.html
PLATFORM: Kendryte K210 1.1.1 > Sipeed MAIX BiT with Mic
HARDWARE: K210 400MHz, 6MB RAM, 16MB Flash
DEBUG: Current (iot-bus-jtag) External (iot-bus-jtag, jlink, minimodule, olimex-arm-usb-ocd, olimex-arm-usb-ocd-h, olimex-arm-usb-tiny-h, olimex-jtag-tiny, sipeed-rv-debugger, tumpa)
PACKAGES: framework-kendryte-standalone-sdk 0.5.6, toolchain-kendryte210 8.2.0
LDF: Library Dependency Finder -> http://bit.ly/configure-pio-ldf
LDF Modes: Finder ~ chain, Compatibility ~ soft
Found 0 compatible libraries
Scanning dependencies...
No dependencies
Checking size .pio/build/sipeed-maix-bit-mic/firmware.elf
Memory Usage -> http://bit.ly/pio-memory-usage
DATA:    [          ]   0.5% (used 31448 bytes from 6291456 bytes)
PROGRAM: [          ]   0.3% (used 58038 bytes from 16777216 bytes)
============ [SUCCESS] Took 0.35 seconds =========================

ターミナルはタスクで再利用されます、閉じるには任意のキーを押してください。
```
実行ファイルは hello_world/.pio/build/sipeed-maix-bit-mic/firmware.elf である。
これをデバイスのフラッシュメモリに書き込むには、kflash というツールを使う。kflash は見つからなかったが、試しにダウンロードを試みるとパッケージマネージャがネットからダウンロード＆インストールしてくれた。

Ctrl+Shift+P でコマンドパレットを呼び出し、[PlatformIO:Upload] とすると
```

> Executing task in folder hello_world: platformio run --target upload <

Processing sipeed-maix-bit-mic (platform: kendryte210; board: sipeed-maix-bit-mic; framework: kendryte-standalone-sdk)
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
PackageManager: Installing tool-kflash-kendryte210 @ ~0.9.1
Downloading  [####################################]  100%
Unpacking  [####################################]  100%
tool-kflash-kendryte210 @ 0.9.1 has been successfully installed!
PackageManager: Installing tool-openocd-kendryte @ ^1.203.0
Downloading  [####################################]  100%          
Unpacking  [####################################]  100%
tool-openocd-kendryte @ 1.203.1 has been successfully installed!
Verbose mode can be enabled via `-v, --verbose` option
CONFIGURATION: https://docs.platformio.org/page/boards/kendryte210/sipeed-maix-bit-mic.html
PLATFORM: Kendryte K210 1.1.1 > Sipeed MAIX BiT with Mic
HARDWARE: K210 400MHz, 6MB RAM, 16MB Flash
DEBUG: Current (iot-bus-jtag) External (iot-bus-jtag, jlink, minimodule, olimex-arm-usb-ocd, olimex-arm-usb-ocd-h, olimex-arm-usb-tiny-h, olimex-jtag-tiny, sipeed-rv-debugger, tumpa)
PACKAGES: tool-kflash-kendryte210 0.9.1, tool-openocd-kendryte 1.203.1 (2.3), framework-kendryte-standalone-sdk 0.5.6, toolchain-kendryte210 8.2.0
LDF: Library Dependency Finder -> http://bit.ly/configure-pio-ldf
LDF Modes: Finder ~ chain, Compatibility ~ soft
Found 0 compatible libraries
Scanning dependencies...
No dependencies
Checking size .pio/build/sipeed-maix-bit-mic/firmware.elf
Memory Usage -> http://bit.ly/pio-memory-usage
DATA:    [          ]   0.5% (used 31448 bytes from 6291456 bytes)
PROGRAM: [          ]   0.3% (used 58038 bytes from 16777216 bytes)
Configuring upload protocol...
AVAILABLE: iot-bus-jtag, jlink, kflash, minimodule, olimex-arm-usb-ocd, olimex-arm-usb-ocd-h, olimex-arm-usb-tiny-h, olimex-jtag-tiny, sipeed-rv-debugger, tumpa
CURRENT: upload_protocol = kflash
Looking for upload port...

Warning! Please install `99-platformio-udev.rules`. 
Mode details: https://docs.platformio.org/en/latest/faq.html#platformio-udev-rules

Auto-detected: /dev/ttyUSB0
Uploading .pio/build/sipeed-maix-bit-mic/firmware.bin
[INFO] COM Port Selected Manually:  /dev/ttyUSB0 
[INFO] Default baudrate is 115200 , later it may be changed to the value you set. 
[INFO] Trying to Enter the ISP Mode... 
*
[INFO] Greeting Message Detected, Start Downloading ISP 
[INFO] Selected Stage0 Baudrate:  1500000 
[INFO] FT2232 mode 
Downloading ISP: |=====================================================================================================================================================================================| 100.0% 62kiB/s
[INFO] Booting From 0x80000000 
[INFO] Wait For 0.1 second for ISP to Boot 
[WARN] Timeout Error, retrying... 
```

## 参考URL
 * [Maixduino K210/RISC-V マイコンでメガドライブエミュレーターを動作させる](https://another.maple4ever.net/archives/2709/)

 * [SiPEED MAixを動かしてみた](https://blog.boochow.com/article/sipeed-maix.html)
 * [Sipeed M1 dockを動かしてみた](https://qiita.com/kitata9/items/37f39b91e2b007ff8cd5)
 * [Sipeed社のMAix開発ボードによるロボット開発に向けた調査](http://watako-lab.com/2019/08/11/maix_robot_base/)
 * [AIマイコン MAiXDUiNOを試してみた](https://www.cresco.co.jp/blog/entry/10093/)
 * [Sipeed Maixduino を Arduino IDE で味見 ーエッジAI活用への道 4ー](https://homemadegarbage.com/ai04)
 * [MacOSでSipeed Maixduinoを使って顔認識するまでの手順](https://kokensha.xyz/deeplearning/macos-sipeed-maixduino-face-detection/)
 * [Sipeed M1w dock suit: RISC-VのエッジAI+IoT開発ボードで顔認識を試してみた](https://dev.classmethod.jp/hardware/sipeed-m1w-dan-dock-risc-v-aiot-board/)




