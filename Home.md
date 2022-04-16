Welcome to the new-session-manager wiki! Things are in progress here.. expect change.

* https://linuxaudio.github.io/new-session-manager

# Core Documentation
**API and Rules: how to add NSM support to your own application**
* https://linuxaudio.github.io/new-session-manager/api


# Related Software and Libraries
* https://laborejo.org/agordejo - Music production session manager, alternative GUI to the NSM-Legacy-GUI
* https://github.com/linuxaudio/new-session-manager/blob/master/extras/nsm.h/nsm.h - Single C header file to help developing programs with NSM support
* https://github.com/linuxaudio/new-session-manager/tree/master/extras/pynsm - Single file Python helper library to develop programs with NSM support
* https://github.com/Houston4444/RaySession - Re-implementation of the server and GUI. RaySessions cannot be loaded by NSM.


# Application Support
The following applications support the NSM protocol in their current releases:

* [JACKPatch](http://non.tuxfamily.org/wiki/JACKPatch) - remembers connections
* [nsm-proxy](http://non.tuxfamily.org/wiki/nsm-proxy) - allows adding commands with arguments
* [Non Timeline](http://non.tuxfamily.org/wiki/Non%20Timeline) - powerful, reliable and fast modular Digital Audio Timeline arranger
* [Non Mixer](http://non-mixer.tuxfamily.org/) - powerful, reliable and fast modular mixer for JACK. see also the [LV2 fork](https://github.com/falkTX/non)
* [Non Sequencer](http://non-sequencer.tuxfamily.org/) - powerful, lightweight, real-time, pattern-based MIDI sequencer
* [Carla](https://github.com/falkTX/Carla) - plugin host, Rack and Patchbay views
* [Synthpod](https://open-music-kontrollers.ch/lv2/synthpod/) - LV2 host, graphical and Lua
* [Ardour](https://ardour.org/) - hard disk recorder and digital audio workstation
* [QTractor](http://qtractor.sourceforge.net/) - an Audio/MIDI multi-track sequencer application written in C++ with the Qt framework
* [Seq66](https://github.com/ahlstromcj/seq66) - a MIDI looper with a grid style interface, a Qt reboot of sequencer64/seq24
* [jack_mixer](https://github.com/jack-mixer/jack_mixer) - GTK+ JACK audio mixer app with look similar to its hardware counterpart.
* [Laborejo](https://www.laborejo.org/laborejo/) - MIDI sequencer based on classical music notation.
* [Patroneo](https://www.laborejo.org/patroneo) - Easy Pattern Sequencer
* [Fluajho](https://www.laborejo.org/fluajho) - SF2 Sample Player
* [Tembro](https://laborejo.org/tembro/) - All-In-One Instrument 
* [ZynAddSubFX](http://zynaddsubfx.sf.net/) - Fully featured synthesizer capable of making a countless number of instruments.
* [amsynth](http://amsynth.github.io/) - Analog Modelling Synthesizer, easy-to-use with classic subtractive topology.
* [SynthV1](http://synthv1.sourceforge.net/synthv1-index.html) - An old-school polyphonic synthesizer.
* [SamplV1](http://samplv1.sourceforge.net/samplv1-index.html) - An old-school polyphonic sampler.
* [DrumkV1](http://drumkv1.sourceforge.net/drumkv1-index.html) - An old-school drum-kit sampler.
* [adljack](https://github.com/jpcima/adljack) - OPL3/OPN2 synthesizer
* [Petri-Foo](http://petri-foo.sf.net/) - fork of the Specimen sampler project
* [Shuriken](https://rock-hopper.github.io/shuriken) - beat slicer harnessing aubio's onset detection Rubber Band's time stretching
* [Hydrogen](http://www.hydrogen-music.org/) - *[partial support](https://github.com/hydrogen-music/hydrogen/pull/792)* - drum synthesizer with patterns and MIDI control
* [Luppp](http://openavproductions.com/luppp) - audio looping tool intended for live use, by OpenAV
* [Radium](https://github.com/kmatheussen/radium) - modular tracker/DAW
* [Radium Compressor](https://github.com/kmatheussen/radium_compressor) - An audio compressor with accurate compression metering.
* [MFP](https://github.com/bgribble/mfp) - Music For Programmers, a graphical patching language 
* [Mamba](https://github.com/brummer10/Mamba/) - Virtual Midi keyboard for Jack Audio Connection Kit
* [Guitarix](https://github.com/brummer10/guitarix) - A virtual guitar amplifier
* [Alsa Modular Synth (ams)](http://alsamodular.sourceforge.net/) is a realtime modular synthesizer and effect processor.
  * [QMidiArp](http://qmidiarp.sourceforge.net/) - advanced MIDI arpeggiator, programmable step sequencer and LFO for Linux
* [Tap192](https://github.com/PlagiatBros/tap192) - is a midi-controlled virtual sampler based on tapeutape.
# Related
* [Sonoj 2019: JACK/NSM Applications in Carla and Carla as Wine plugin](https://www.youtube.com/watch?v=R-NjEVfnwkM) - video of falkTX talk

# Real-World and Example Sessions
* https://github.com/diegodorado/nsm-sessions
* https://github.com/mxmilkiib/carla-lv2-jack-nsm