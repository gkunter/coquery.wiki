There are a few first steps towards audio playback support for spoken corpora.

* The CoqTextgridView class is a Qt widget that displays a waveform, a spectrogram, and a textgrid. This widget is added to the context viewer (currently hidden). 
* The Sound class is a kind-of cross-platform way to play audio files.

What is needed:

* When retrieving the context, the start and end time should also be retrieved
* Something in the context has to point to the correct audio file

There are different ways of implementing the last point:

1. the sound file has to have the same base file name as the source file, and be located in the same directory
2. the installation of a spoken corpus module allows for an additional sound file path in which the files are located
3. a spoken corpus installer manages the sound files, possibly by adding additional fields to the Files table
4. the audio files are included into the database as BLOB values

A helpful package is [PyDub](https://github.com/jiaaro/pydub), which provides a Python interface to the sound file formats supported by ffmpeg (among many others, also NIST SPHERE).

Requirements:
* PyDub needs to be installed
* ffmpeg needs to be available for file formats other than WAV

