Welcome to the MC68EZ328 wiki!

# MC68EZ328 SBC

## Project Overview
1996年ごろに登場したPalm PDAで使われていたCPU MC68EZ328でSBCを製作し、uClinuxを動かします。  
このCPUは68HC000をコアに持ったDragonBall-EZと呼ばれた統合プロセッサ。68000でuClinuxと聞くとワクワクします。  
このCPUがなぜか手元に数個ありました。

![dragonball_mc68ez328_cpu.jpg](https://github.com/kanpapa/MC68EZ328/blob/main/Pictures/dragonball_mc68ez328_cpu.jpg)

以前はMC68EZ328の資料がNXPのサイトに豊富にあったのですが、ディスコンのため次第に消えつつあるようです。  
情報が無くなる前に何か動かしてみたく、Khaled Hassounahさんが製作されたDragonOne SBCをベースに製作してみることにしました。

http://www.mediumware.net/DragonOne/DragonOne.htm

MC68EZ328はCPUにブートストラップ機能を持っています。このためPCとシリアルで接続し、DOSで動く専用ツール(BBUG.EXE)があればメモリの読み書きや実行などの機能が使えます。しかしこの専用ツールは配布が終了してしまったので、Pythonで同等のものを作成しました。

ブートストラップ機能を利用してモニタプログラムを載せ、これをベースにフラッシュ書き込みツールをつくり、BASICを載せましたが、過去にuClinuxも動いていたということなので、Linuxアプリケーションやネットワークなどが動くように実験を続けています。

MC68EZ328 SBC

![dragonone_sbc_solder_pcb4.jpg](https://github.com/kanpapa/MC68EZ328/blob/main/Pictures/dragonone_sbc_solder_pcb4.jpg)

ネットワーク拡張カード

![mc68ez328_lan_rev02_3.jpg](https://github.com/kanpapa/MC68EZ328/blob/main/Pictures/mc68ez328_lan_rev02_3.jpg)


## Spec
* CPU: MC68EZ328 DragonBall-EZ
* Flash Memory: Am29LV033C 32 Megabit (4M x 8-Bit) x 2
* DRAM: MT4LC4M16R6 64 Megabit (4M x 16-bit)
* RTC: DS1306

## Schematics
DragonOneのページに掲載されている回路図はやや曖昧なところがあり、そのままでは実装ができなかったため実験をしながら正しい回路図を起こしました。

https://github.com/kanpapa/MC68EZ328/blob/main/Hardware/DragonOne_rev02.pdf

## Memory Map

```
00000000 +----------+
         |  DRAM    |
007FFFFF +----------+
         |    :     |
10000000 +----------+
         | FlashMem |
107FFFFF +----------+
         |          |
```

## How to operate 
1. BOOTSTRAPスイッチを押しながら、RESETスイッチを押すとブートストラップモードになります。
1. 9600bpsのシリアルターミナルでEnterを押すと"@"が表示されます。これがブートストラップモードのプロムプトです。
1. ブートストラップモードの状態で、Bレコードという形式のファイルをアップロードすることにより、メモリへの書きこみや指定アドレスからの実行ができます。

## PCB Gerber data
DragonOneのページにガーバーデータは掲載されているのですが、ガーバービューワーで正常に表示されません。このデータで基板を発注するのは困難でした。  
このため、勉強がてらこのサイトにある回路図とPCBパターンの画像から10x10cmに収まるようにKiCadで再設計してみることにしました。  
なお、サイトにある回路図とPCBパターンは一致してないようで、PCBパターンを優先して回路図を起こしています。  

## Applications
GitHubに掲載しています。

* ブートストラップツール
* モニタ
* フラッシュ書き込みツール
* BASIC
* uClinux

## Production Article
きょうのかんぱぱにて製作記事を掲載しています。

https://kanpapa.com/today/electronics/microcomputer/mc68ez328/

## Acknowledgements
テスターとしてご協力いただいています。ありがとうございます。

tomi9（@tomi9tw）様

## Cautions for use
本サイトに掲載している回路、技術、プログラムなどは無保証です。  
これらの利用によって発生したトラブルには責任を負いかねます。自己責任にてご利用ください。  