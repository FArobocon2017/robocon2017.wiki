## 環境
* Raspberry Pi 3 Model B
* 2017-07-05-raspbian-jessie
* Kernel 4.9.35-v7+
* OpenCV 3.3
* Raspberry Pi Camera V2

## 流れ
* ファームウェアを更新する。
* RaspiCam APIソースをダウンロードする。
* ソースをビルドする。
* ビルド結果を反映する。

## ファームウェアの更新
シャッタースピードを制御するため、ファームウェアを更新する。
```
$ sudo rpi-update
```

## RaspiCam APIソースをダウンロード
RaspiCamサイト（https://www.uco.es/investiga/grupos/ava/node/40）を参考に  
RaspiCam APIソースをダウンロードし、Raspberry Piに保存する。  
今回は、raspicam-0.1.6.zipを解凍して、/home/pi/以下に配置

## ソースをビルド
```
$ cd /home/pi/raspicam-0.1.6
$ mkdir build
$ cd build
$ cmake ..
```
OpenCVのインストール先の違いにより、Makefileを一か所書き換える。
```
例１： CFLAGS_OPENCV = -I/usr/include/opencv  
例２： CFLAGS_OPENCV = -I/usr/local/include/opencv  
```
メイクする。
```
$ make
```

## ビルド結果を反映
```
$ sudo make install
$ sudo ldconfig
```
途中で失敗した場合（90%ぐらい）、"ldconfig"後に  
再度"make install"を実行する。

## 参考
RaspiCam: C++ API for using Raspberry camera with/without OpenCv：  
https://www.uco.es/investiga/grupos/ava/node/40