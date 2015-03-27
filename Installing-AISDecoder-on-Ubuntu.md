I started by downloading the [64bit Ubuntu 14.04 image from osboxes.org](http://www.osboxes.org/ubuntu/).

[AISDecoder website](http://www.aishub.net/aisdecoder-via-sound-card.html).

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

wget http://gnuais.svn.sourceforge.net/viewvc/gnuais/trunk/testmessages/gnuais-stereo-2rx.raw?revision=67
mv gnuais-stereo-2rx.raw\?revision\=67 ais-audio.raw

./aisdecoder -h 127.0.0.1 -p12345 -a file -f ~/Downloads/ais-audio.raw -d
```

I _think_ I need to be able to play audio on line/mic in as that's what aisdecoder reads from.

I can redirect the speaker output to line-in using pavucontrol as per [this article](https://www.kirsle.net/blog/entry/redirect-audio-out-to-mic-in--linux-).
