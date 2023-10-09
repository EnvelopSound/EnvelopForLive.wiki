[[/media/E4L-banner.png|Envelop for Live]]

The mission of [Envelop](http://envelop.us) is to unite people through communal immersive listening. 
We provide a space for listening that allows anyone to feel connection, joy and love. Our immersive audio venues envelop the audience with 32 speakers, amplifying the profound experience of listening together. We host immersive sound experiences that range from live performances and listening parties, to wellness events and educational workshops that feature Envelop for Live our free and open-source immersive audio software tools. Our listening spaces include Envelop SF, Envelop Stream, an online space, and Envelop Satellite, a portable system that can be deployed anywhere. In over five-hundred events and thousands of community members, we have witnessed the simple and joyful act of immersive listening unite neighbors and heal divides.

Envelop for Live (E4L) is an open-source audio production framework for spatial audio composition and performance. Envelop for Live operates within the music production environment of Ableton Live 11 and Max for Live. Envelop for Live is designed to be a highly modular, flexible platform for artists to compose and perform spatial audio, and for developers to create new kinds of audio effects for the Ambisonics domain.

* [Join the Facebook Group for questions, tips, etc.](https://www.facebook.com/groups/E4LUsers)
* [Sign up for the Envelop email newsletter](http://www.envelop.us/connect/)

## Getting Started ##

E4L makes use of the advanced routing capabilities in [Live 11](https://www.ableton.com/en/live/) and [Max for Live](https://www.ableton.com/en/live/max-for-live/). Before continuing, make sure that you have installed both of these packages.

* [[Getting Started]] - quick guide to basic installation and usage
* [[Routing Architecture]] - understand the E4L routing architecture
* [[System Overview]] - a high-level view of the tools and technology

## Envelop for Live Devices ##

More detailed manuals are available for each of the devices.

**E4L Core**
* [[E4L Master Bus]]
* [[E4L Export Utility]]
* [[E4L Aux Send and Return]]

**Panners + Panners**
* [[E4L Mono Panner]]
* [[E4L Stereo Panner]]
* [[E4L Quad Panner]]
* [[E4L Multi-Panner]]
* [[E4L Omni Panner]]
* [[E4L Source Panner]]
* [[E4L Spinner]]
* [[E4L B-Format Sampler]]

**Delay + Reverb Effects**
* [[E4L B-Format Convolution Reverb]]
* [[E4L Multi-Delay]]
* [[E4L Brownian Delay]]
* [[E4L Delay Boids]]

**HOA Utilities and Effects**
* [[E4L Spatial Slicer]]
* [[E4L HOA Transform]]
* [[E4L HOA Scope]]
* [[E4L Meter]]

**Legacy Devices (currently unsupported on Apple Silicon)**
* [[E4L AuraVerb]]

## Envelop LED Control ##

[EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) is an interactive LED lighting application for Envelop, which enables synchronized control over lighting patterns and animation in LED-enabled Envelop spaces. It also offers a 3D simulation UI, so that lighting effects can be rehearsed and prepared when working outside of a physical Envelop space.

* [[Lighting Control]] - a guide to working with EnvelopLX

More detailed manuals are available for each of the LED devices:

* [[E4L LED Parameter Control]]
* [[E4L LED Midi Relay]]

## Advanced Usage ##

Are you an audio developer, or interested in configuring a custom Envelop system?

* [[Implementing a Custom Decoder]]
* [[Routing Inter Application Ambisonics]]
* [[Building an E4L Device]]