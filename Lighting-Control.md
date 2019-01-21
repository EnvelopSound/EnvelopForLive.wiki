## Installation

Envelop's lighting software runs on the [Processing](https://processing.org/) software framework. First, [download and install Processing](https://processing.org/download/).

Next, clone or download the [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) project. Open this project in Processing, click the **Run** button, and you should see an application launch with a 3D simulation of an Envelop space, looking roughly like below:

[[/media/enveloplx-screenshot.png|EnvelopLX]]

[EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) is built with [LX Studio](http://lx.studio/), modeled after many of the concepts in digital audio workstations. The program enables you to layer multiple channels of visual patterns and effects, generated based upon a mix of algorithmic parameters and real-time audio metering. This tutorial won't go over all the features of [LX Studio](http://lx.studio/), but will focus on the key pieces that integrate with Envelop.

## OSC Communication

Envelop for Live communicates with [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) using [OSC](https://en.wikipedia.org/wiki/Open_Sound_Control) messages. In this application they are sent as UDP packets. These may be transmitted between separate processes on a single machine, or between multiple machines.

### EnvelopLX Setup

The first step is to ensure that OSC input is enabled. Click on the **OSC + MIDI** tab in the right pane, and in the **OSC I/O** section ensure that **Input** is enabled (with the blue button on the right). The listening port and host should be set to their default values of ```3030``` and ```0.0.0.0```. 

[[/media/enveloplx-osc.png|EnvelopLX]]

### E4L Master Bus Setup

Next, within Ableton we need to ensure that the [[E4L Master Bus]] is configured to send OSC messages to [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX). All that is required here is to enable the **LED Control** toggle. In the **Hostname** field you should enter the IP address of the machine that is running the [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) software. When running both programs on the same machine, the value should be left as the default ```localhost```.

<img src="/EnvelopSound/EnvelopForLive/wiki/media/enveloplx-e4lmasterbus.png" alt="E4L Master Bus Setup" height="188" />

If you wish to synchronize tempo information between Ableton and [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX), simply activate the **Sync Tempo** toggle and EnvelopLX's metronome will automatically follow your Ableton project.

## Audio Metering

[EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) receives two different types of real-time audio metering information from Envelop For Live. Both are shown in the metering section on the left-pane of [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX).

[[/media/enveloplx-meters.png|EnvelopLX meters]]

### Envelop Decode

The **Envelop Decode** section displays real-time meters from a decoding of the audio levels in each of the eight distinct Envelop columns. These meters are sent automatically anytime that **LED Control** is enabled within the [[E4L Master Bus]]. Controls are available to tune the dynamics and response of the meter: **Gain** applies gain to the overall signal, **Range** specifies the total range of the meter, and the **Attack** and **Release** controls adjust how quickly the meter responds.

### Envelop Source

The **Envelop Source** section display real-time meters from individually positioned sound sources. These meters have identical controls to the decode meter. When enabled, the position of these sources will also be rendered in the 3-D simulation UI as blue spheres.

To enable individual source metering, we use the [[E4L Source Panner]]. Whenever **LED Control** is enabled in the [[E4L Master Bus]], the [[E4L Source Panner]] displays an additional **LED** toggle with a drop-down selector that specifies the source number (a single number for mono sources, or an adjacent pair of numbers for stereo sources). Once this toggle is enabled, the metering and position information will be sent to EnvelopLX. Up to 16 distinct sources may be specified.

<img src="/EnvelopSound/EnvelopForLive/wiki/media/enveloplx-e4lsoucepanner.png" alt="E4L Source Panner configuration" height="188" />

## Automating Parameter Changes

The [[E4L LED Parameter Control]] device can be used to record and automate lighting parameter changes from directly within Ableton Live. This can be a powerful artistic tool to create tight coordination between audio and lighting events. Eight virtual controls can be mapped to any OSC path, such that MIDI mapping or automation created within Ableton will be forwarded to [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) and control corresponding lighting parameters.

<img src="/EnvelopSound/EnvelopForLive/wiki/media/E4L-LED-Parameter-Control.png" alt="E4L LED Parameter Control" height="188" />

Greater detail is provided in the [[E4L LED Parameter Control]] manual.

## Forwarding MIDI Events

In addition to parameter automation, some [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) lighting effects are programmed to respond to MIDI events. The [[E4L LED MIDI Relay]] makes it simple to forward MIDI events from Ableton clips directly to the EnvelopLX application. Simply place the device on an Ableton MIDI track and select which types of events you would like to forward.

<img src="/EnvelopSound/EnvelopForLive/wiki/media/E4L-LED-Midi-Relay.png" alt="E4L LED MIDI Relay" height="188" />

Greater detail is provided in the [[E4L LED MIDI Relay]] manual.