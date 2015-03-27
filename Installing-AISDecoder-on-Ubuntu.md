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

## Testing AISDecoder with a raw AIS data file

```
wget "https://github.com/freerange/ais-on-sdr/wiki/example-data/helsinki-210-messages.raw"

./aisdecoder -h 127.0.0.1 -p 12345 -a file -f ~/Downloads/helsinki-210-messages.raw -d
```

If everything's working as expected then you should see lots of output similar to:

```
!AIVDM,1,1,,A,402<HSiuRg63k1mCKVRLg<Q00L1=,0*26
```

## Testing AISDecoder with an audio file

We need to be able to simulate audio coming in on the line/mic in of the soundcard. I've been able to do that using a combination of `aplay` and `pavucontrol`. Thanks to [this article](https://www.kirsle.net/blog/entry/redirect-audio-out-to-mic-in--linux-).

Start by installing `pavucontrol`:

    sudo apt-get install pavucontrol

Open `pavucontrol` (Pulse Audio Volume Control).

Select the "Input Devices" tab and select "Monitors" from the "Show:" dropdown list.

Select the "Recording" tab. It should be empty at the moment as nothing's listening for audio on line/mic in.

Download an audio file containing AIS data:

    `wget "https://github.com/freerange/ais-on-sdr/wiki/example-data/long-beach-160-messages.wav"`

Start `aisdecoder`:

    ./aisdecoder-1.0.0/build/aisdecoder -h 127.0.0.1 -p 12345 -a alsa -d

Switch back to Pulse Audio Volume Control and note that you can see 'aisdecoder' on the "Recording" tab. Change the "ALSA Capture from" dropdown to "Monitor of Built-in Audio Analogue Stereo".

Open another terminal window and start playing the wav file downloaded above:

    aplay long-beach-160-messages.wav

If you're listening to the audio then you'll hear what sounds like a lot of static. If you switch back to the tab running `aisdecoder` then you'll see lots of output similar to what we saw when reading from the raw data file.

[AISDecoder]: http://www.aishub.net/aisdecoder-via-sound-card.html
