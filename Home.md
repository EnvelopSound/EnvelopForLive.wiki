[[/media/E4L-banner.png|Envelop for Live]]

The nonprofit mission of [Envelop](http://envelop.us) is to connect and inspire community through immersive listening. Our [listening spaces](https://envelop.us/page/listening-spaces) envelop the audience in pristine 3D sound, amplifying the power of music and nurturing our ability to listen together.

E4L (Envelop for Live) is an open-source spatial audio production toolkit that allows artists to produce and perform unforgettable events in our listening spaces, or explore their own DIY projects. E4L operates within Ableton Live 12 Suite / Max for Live and is designed to be a flexible platform for artists to compose with immersive sound. E4L’s modular design also allows developers to create unique audio effects for the Ambisonics domain.

E4L takes significant time and resources to develop and maintain, but we share it for free, relying on your donations to keep it alive. We believe access to creativity should not be gated solely by large corporations, so we’ve built a collective cornerstone for the future of immersive music.

Help us sustain E4L by contributing to Envelop &mdash; [become an Envelop Member or donor, or contribute any amount to our nonprofit](https://envelop.us/memberships).

* [Visit our website](https://envelop.us/)
* [Donate to Envelop](https://envelop.us/memberships)
* [Submit your music for Envelop events](https://envelop.us/page/submit-music)
* [Create an Envelop Account to join our newsletter](https://envelop.us/auth)
* [Join the E4L Facebook Group for questions, tips, etc.](https://www.facebook.com/groups/E4LUsers)


## Getting Started ##

E4L makes use of the advanced routing capabilities in [Live 12](https://www.ableton.com/en/live/) and [Max for Live](https://www.ableton.com/en/live/max-for-live/). Before continuing, make sure that you have installed both of these packages.

* [[Getting Started]] - quick guide to basic installation and usage
* [[Routing Architecture]] - understand the E4L routing architecture
* [[System Overview]] - a high-level view of the tools and technology
* [[Binaural Export]] - export a stereo binaural mix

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

**3OA VST/AU Plugin Adapters**
* [[E4L 3OA Plugin Instrument]]
* [[E4L 3OA Plugin Effect Send and Return]]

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
* [[Using the IEM AllRADecoder]]
* [[Routing Inter Application Ambisonics]]
* [[Building an E4L Device]]