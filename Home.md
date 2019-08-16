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
 * Name：sample01
 *  Board： Sipeed MAIX Bit With Mic
 * Framework: Kendryte Standalone SDK

[Sipeed_Maix_Bit_Suit](https://www.dropbox.com/home/%E9%9B%BB%E5%AD%90%E5%B7%A5%E4%BD%9C/RISC-V/Sipeed_Maix_Bit_Suit?preview=2019-08-1620-53-09_Sipeed_Maix_platform_io.png)

![Sipeed_Maix_Bit_Suit](https://www.dropbox.com/home/電子工作/RISC-V/Sipeed_Maix_Bit_Suit?preview=2019-08-1620-53-09_Sipeed_Maix_platform_io.png)

Standalone は　OSなし版、OSあり版は kendryte-freertos-sdk を選ぶ。

SDK を使って hello world するには、 cmake を使うらしい。

　* [Kendryte K210 standalone SDK](https://github.com/kendryte/kendryte-standalone-sdk)

このとき、K210 用ツールチェーンの場所を指定する必要がある。.vscode の launch.json を見ればわかる。
 * [（その２）M5StackをVSCODEとPlatformIOで開発する場合にはまったこと(LDF)](https://qiita.com/watarukato/items/455c74c625e178de385d)
```
$ cd （Platform.io で作成したプロジェクト）
$ tree
```


## 参考URL
 * [Maixduino K210/RISC-V マイコンでメガドライブエミュレーターを動作させる](https://another.maple4ever.net/archives/2709/)