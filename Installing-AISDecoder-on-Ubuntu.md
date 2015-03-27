This walks through installing [AISDecoder][] in Ubuntu.

```
sudo apt-get install cmake
sudo apt-get install build-essential checkinstall
sudo apt-get install libpulse-dev
sudo apt-get install libasound2-dev

wget http://www.aishub.net/downloads/aisdecoder-1.0.0.tar.gz
tar zxvf aisdecoder-1.0.0.tar.gz
cd aisdecoder-1.0.0
mkdir build
cd build/
cmake ../ -DCMAKE_BUILD_TYPE=RELEASE
make
```

You might want to check [[Testing AISDecoder]] next.

[AISDecoder]: http://www.aishub.net/aisdecoder-via-sound-card.html
