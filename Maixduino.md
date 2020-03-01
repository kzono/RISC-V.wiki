# ことの起こり
[Sipeed Maix bit suit（液晶・カメラ付き）](http://akizukidenshi.com/catalog/g/gM-14471/) ですらそのコスパの高さに驚愕したが、 Sipeed Maixduino は ESP32 が追加され、bluetooth/WiFi 機能がついても価格がほとんど変わらない！という（謎

国内購入先
 + [switch science Sipeed Maixduino](https://www.switch-science.com/catalog/5707/)
 + [shigezone～深圳直送便～](https://www.tokyoradiodepart.co.jp/tenpo/view/47?viewmode=pc)

Amazon でも買えるが、おそらく shigezone さんが一番安い。なんせ直接深センに仕入れにいっている。珍しいブツもあるようなので、行く価値あり。

基板がむき出しの [Sipeed Maixduino キット RISC-V AI + IoT用](https://jp.seeedstudio.com/Sipeed-Maixduino-Kit-for-RISC-V-AI-IoT-p-4047.html) 用にケースを設計し無料で公開してくださっているサイトを発見。素晴らしい！
+ [SiPEED Maixduino用やっつけケースを作ってみた（STLデータ公開有り）](https://kitto-yakudatsu.com/archives/7034)
# デバイスの制御
とりあえず、制御したいデバイスは
 + RCサーボモータ
 + 焦電センサ
 + マイクロフォン
 + スピーカー
 + カメラ
 + LCD

といったところ。ボードがAIを意識しているので、カメラ、LCD,マイクロフォンが標準装備。監視カメラ的な使い方を想定しているので、カメラを動かすためのサーボモータとリモートからカメラの前にいる人と会話をするためのスピーカーを追加した。
## RCサーボモータ
制御対象のRCサーボは、パルス幅の長さでサーボの位置（角度）を制御する。
 + [基礎からのマイコンモーター制御（6）：PWMを使ったサーボモーターの制御 (2/3)](https://monoist.atmarkit.co.jp/mn/articles/1605/12/news007_2.html)
 + [サーボモータの制御](http://mitt.la.coocan.jp/pic/pic5_23.html)
 + [第1章 RCサーボをどうやってコントロールするか](http://suntech-corp.jp/kousaku/ps2rc/ps2rc_2.htm)

制御するマイコン側ではペリフェラルのタイマのPWM機能を利用して、任意の Duty比のパルスを出力する。
通常はマイコンメーカーがハードウェアマニュアルを公開しており、周辺機器のレジスタ構成や仕様がマニュアルに書かれている。
Sipeed Maixduino についてはハードウェアマニュアルを探したが、見つけられなかった。

発見できたのはプログラミングガイド。
[Kendryte Standalone SDK Programming Guide](https://s3.cn-north-1.amazonaws.com.cn/dl.kendryte.com/documents/kendryte_standalone_programming_guide_20190311144158_en.pdf)
だが、ルネサスやSTMicro などが提供しているハードウェアマニュアルと違い、レジスタ仕様などが明記されていない。
タイマ制御ライブラリのAPIが提供されている。そして、そのライブラリのソースコードはgithub で公開されている。

そちらのソースコードのコメントを読むと、レジスタ構成とそのレジスタの役割まではなんとなく読み取れた。しかし、ビット単位の機能の割付などはわからなかった。
### ハードウェアPWM
CPUを使わずに PWM 出力するには
- knedryte-standalone-sdk/lib/drivers/include/pwm.h
を include して、
+ pwm_init(pwm_device_number_t )
+ pwm_set_frequency(pwm_device_number_t, pwm_channel_number_t, double frequency, double duty)
+ pwm_set_enable(pwm_device_number_t, pwm_channel_number_t, int enable)
```
/∗ pwm0 pin0 output 200 KHz square wave with duty cycle of 0.5 ∗/
/∗ Set IO13 as the output pin of PWM ∗/
fpioa_set_function (13 , FUNC_TIMER0_TOGGLE1 );
pwm_init ( PWM_DEVICE_0 );
pwm_set_frequency ( PWM_DEVICE_0 , PWM_CHANNEL_1 , 200000 , 0.5);
pwm_set_enable ( PWM_DEVICE_0 , PWM_CHANNEL_1 , 1);
```
デバイス番号とチャネル番号は pwm.h で定義されている。デバイスは 0,1,2 の３つまで、チャネル番号はそれぞれ 0〜3 の４つのうち一つを指定する。上記の例では周期が 200kHz, duty比が 0.5 ということ。

fpioa の FUNC_TIMER0_TOGGLE1 がどこで定義されているのか調べる。==> 予想通り fpioa.h で定義されていた。


### タイマ割り込み
ハードウェアタイマを使ってタイマ割り込みを起こし、割り込みハンドラを呼び出す場合には
- knedryte-standalone-sdk/lib/drivers/include/timer.h
を include して、割り込み発生時に呼び出したい関数をコールバック関数として登録する。
### Maixduino のピン配置
[maixduino pinout](https://github.com/sipeed/sipeed_wiki/blob/master/en/maix/board/maixduino.md)(http://acoptex.com/uploads/maixduino_pins.png)
### maixpy
micropython でサーボモータを回すことができた。
```

from machine import Timer,PWM
import time
from board import board_info
from fpioa_manager import fm


tim = Timer(Timer.TIMER0, Timer.CHANNEL0, mode=Timer.MODE_PWM)
ch = PWM(tim, freq=66.667, duty=10, pin=board_info.PIN10)  # Maixduino Digital 12
center = 10
tick = 0.05
width = 7
duty_min = center - width
duty_max = center + width
duty=0
dir = True
while True:
    if dir:
        duty += tick
    else:
        duty -= tick
    if duty>duty_max:
        duty = duty_max
        dir = False
    elif duty<duty_min:
        duty = duty_min
        dir = True
    time.sleep(0.01)
    ch.duty(duty)
```
## スピーカー
Maixduino にはアンプが載っているので、スピーカーを繋げばなるらしい。--> 鳴りました(^^)
ソフトウェアは公開されているサンプルを maixduino 用に変更するだけでよかった。
- [maixPy オーディオサンプル](https://github.com/sipeed/MaixPy_scripts/blob/master/multimedia/audio/play_wav.py)
```
# Untitled - By: kzoo - 月 2月 24 2020
#
# https://github.com/sipeed/MaixPy_scripts/blob/master/multimedia/audio/play_wav.py
#

from fpioa_manager import *
from Maix import I2S, GPIO
import audio

########### settings ############
WIFI_EN_PIN     = 8
# AUDIO_PA_EN_PIN = None  # Bit Dock and old MaixGo
# AUDIO_PA_EN_PIN = 32      # Maix Go(version 2.20)
AUDIO_PA_EN_PIN = 2     # Maixduino


# disable wifi
fm.register(WIFI_EN_PIN, fm.fpioa.GPIO0, force=True)
wifi_en=GPIO(GPIO.GPIO0, GPIO.OUT)
wifi_en.value(0)

# open audio PA
if AUDIO_PA_EN_PIN:
    fm.register(AUDIO_PA_EN_PIN, fm.fpioa.GPIO1, force=True)
    wifi_en=GPIO(GPIO.GPIO1, GPIO.OUT)
    wifi_en.value(1)

# register i2s(i2s0) pin
fm.register(34,fm.fpioa.I2S0_OUT_D1, force=True)
fm.register(35,fm.fpioa.I2S0_SCLK, force=True)
fm.register(33,fm.fpioa.I2S0_WS, force=True)

# init i2s(i2s0)
wav_dev = I2S(I2S.DEVICE_0)

# init audio
player = audio.Audio(path = "/sd/TakeFive.wav")
player.volume(40)

# read audio info
wav_info = player.play_process(wav_dev)
print("wav file head information: ", wav_info)

# config i2s according to audio info
wav_dev.channel_config(wav_dev.CHANNEL_1, I2S.TRANSMITTER,resolution = I2S.RESOLUTION_16_BIT ,cycles = I2S.SCLK_CYCLES_32, align_mode = I2S.RIGHT_JUSTIFYING_MODE)
wav_dev.set_sample_rate(wav_info[1])

# loop to play audio
while True:
    ret = player.play()
    if ret == None:
        print("format error")
        break
    elif ret==0:
        print("end")
        break
player.finish()

```
具体的な変更箇所は
```
AUDIO_PA_EN_PIN = 2     # Maixduino
```
と
```
player = audio.Audio(path = "/sd/TakeFive.wav")
```
の２箇所だけ。鳴らしたい音声ファイルを wav 形式で用意し、予めSDカードに書き込んでおく。

ハードウェア的には、aitendo でミニスピーカーと接続用ケーブルを購入し、はんだ付け。1.25mmのコネクタ付きケーブルが見つかって助かった。
- [★1.25★片側ハウジング付きケーブル★L=150★ [CB-51021-L150]](http://www.aitendo.com/product/3905)
- [★24x15★薄型スピーカ(8Ω1W) [SPKU2415]](http://www.aitendo.com/product/17335)