## 環境
* Raspberry Pi 3 Model B
* 2017-07-05-raspbian-jessie
* Kernel 4.9.35-v7+

## 流れ
* パッケージを更新する。
* gitとCmakeをインストールする。
* 依存ファイルをインストールする。
* OpenCVソースをダウンロードする。
* Cmakeを使って自分の環境に合ったソースを生成する。
* ソースをビルドする。
* ビルド結果を反映する。

## パッケージの更新
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

## gitとCmakeのインストール
```
$ sudo apt-get install git
$ sudo apt-get install cmake
```

## 依存ファイルのインストール
OpenCVのビルドに必要なライブラリなどをインストールする。  
まず、root権限で/etc/apt/sources.listの以下の行のコメントを外して保存。
```
deb-src http://～～～
```
変更後、パッケージを更新する。
```
$ sudo apt-get update
```
以下のコマンドで必要な依存パッケージを入手する。
```
$ sudo apt-get install build-essential pkg-config
$ sudo apt-get build-dep opencv
$ sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
$ sudo apt-get install libxvidcore-dev libx264-dev
$ sudo apt-get install libgtk2.0-dev
$ sudo apt-get install libatlas-base-dev gfortran
$ sudo apt-get install libprotobuf-dev protobuf-compiler
$ sudo apt-get install -y libatlas-base-dev gfortran libeigen3-dev
```

## OpenCVソースコードのダウンロード
```
$ cd ~
$ git clone https://github.com/Itseez/opencv.git
$ git clone https://github.com/Itseez/opencv_contrib.git
```

## Cmakeを使って自分の環境に合ったソースを生成
~/opencv/CMakeLists.txtを編集して，先頭に以下を追加する。
```
set(CMAKE_CXX_FLAGS "-D_FORCE_INLINES ${CMAKE_CXX_FLAGS}")
```
CMakeを使用してビルドを設定する。
```
$ cd ~/opencv
$ mkdir build
$ cd build
$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
 -D CMAKE_INSTALL_PREFIX=/usr/local \
 -D INSTALL_PYTHON_EXAMPLES=ON \
 -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
 -D BUILD_EXAMPLES=ON ..
```

## ソースをビルド
熱暴走を考慮してj2でコンパイル。
```
$ make -j2
```

## ビルド結果を反映
```
$ sudo make install
$ sudo ldconfig
```

## 使用方法
サンプルコード（sample.cpp）：
```
#include <opencv2/opencv.hpp>
#include <iostream>
#include <fstream>

int main( int argc, char** argv){

    cv::Mat img_rgb, img_gry, img_cny;

    cv::namedWindow( "Example Gray", cv::WINDOW_AUTOSIZE );
    cv::namedWindow( "Example Canny", cv::WINDOW_AUTOSIZE );

    img_rgb = cv::imread( argv[1]);

    cv::cvtColor( img_rgb, img_gry, cv::COLOR_BGR2GRAY);
    cv::imshow( "Example Gray", img_gry );

    cv::Canny( img_gry, img_cny, 10, 100, 3, true );
    cv::imshow( "Example Canny", img_cny );


    cv::waitKey(0);
    return 0;
}
```
コンパイル方法
```
$ export LD_LIBRARY_PATH=/usr/local/lib
$ g++ sample.cpp -l opencv_core -l opencv_highgui -l opencv_imgproc -l opencv_imgcodecs
$ ./a.out img.jpg
```
実行すると、img.jpgに対するグレイスケール画像とエッジ抽出した結果が表示される。

## 参考
Raspberry Pi 3にOpenCV 3.1のインストール：  
https://tomosoft.jp/design/?p=7476  
Raspbian (Raspberry Pi 3 model B) に OpenCV 3.1 をインストールする：  
http://a244.hateblo.jp/entry/2016/10/18/053000  
UbuntuにOpenCV3.2とcontribをインストールする：  
http://shibafu3.hatenablog.com/entry/2017/03/28/164125  
まっさらなUbuntu16.04LTSにOpenCV3.1とopencv_contribをインストール：  
https://qiita.com/schwalbe1996/items/cfa9fde7ea2b825e4e6b  