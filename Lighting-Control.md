## Installation

Envelop's lighting software runs on the [Processing](https://processing.org/) software framework. First, [download and install Processing](https://processing.org/download/).

Next, clone or download the [EnvelopLX](https://github.com/EnvelopSound/EnvelopLX) project. Open this project in Processing, click the **Run** button, and you should see an application launch with a 3D simulation of an Envelop space, looking roughly like below:

[[/media/enveloplx-screenshot.png|EnvelopLX]]

EnvelopLX is built with [LX Studio](http://lx.studio/), modeled after many of the concepts in digital audio workstations. The program enables you to layer multiple channels of visual patterns and effects, generated based upon a mix of algorithmic parameters and real-time audio metering. This tutorial won't go over all the features of LX Studio, but will focus on the key pieces that integrate with Envelop.

## OSC Communication

Envelop for Live communicates with EnvelopLX using [OSC](https://en.wikipedia.org/wiki/Open_Sound_Control) messages. In this application they are sent as UDP packets. These may be transmitted between separate processes on a single machine, or between multiple machines.

### EnvelopLX Setup

The first step is to ensure that OSC input is enabled. Click on the **OSC + MIDI** tab in the right pane, and in the **OSC I/O** section ensure that **Input** is enabled (with the blue button on the right). The listening port and host should be set to their default values of ```3030``` and ```0.0.0.0```. 

[[/media/enveloplx-osc.png|EnvelopLX]]

### E4L Master Bus Setup

Next, within Ableton we need to ensure that the [[E4L Master Bus]] is configured to send OSC messages to EnvelopLX. All that is required here is to enable the **LED Control** toggle. In the **Hostname** field you should enter the IP address of the machine that is running the EnvelopLX software. When running both programs on the same machine, the value should be left as the default ```localhost```.

[[/media/enveloplx-e4lmasterbus.png|E4L Master Bus Setup]]

## Audio Metering

EnvelopLX receives two different types of real-time audio metering information from Envelop For Live. Both are shown in the metering section on the left-pane of EnvelopLX.

[[/media/enveloplx-meters.png|EnvelopLX meters]]

### Envelop Decode

The Envelop Decode section displays real-time meters from a decoding of the audio levels in each of the eight distinct Envelop columns. These meters are sent automatically anytime that **LED Control** is enabled within the [[E4L Master Bus]]. Controls are available to tune the dynamics and response of the meter: **Gain** applies gain to the overall signal, **Range** specifies the total range of the meter, and the **Attack** and **Release** controls adjust how quickly the meter responds.

### Envelop Source

The Envelop Source section display real-time meters from individually positioned sound sources. These meters have identical controls to the decode meter. When enabled, the position of these sources will also be rendered in the 3-D simulation UI as blue spheres.

To enable individual source metering, we use the [[E4L Source Panner]]. Whenever **LED Control** is enabled in the [[E4L Master Bus]], the [[E4L Source Panner]] displays an additional **LED** toggle with a drop-down selector that specifies the source number (a single number for mono sources, or an adjacent pair of numbers for stereo sources). Once this toggle is enabled, the metering and position information will be sent to EnvelopLX. Up to 16 distinct sources may be specified.

[[/media/enveloplx-e4lsoucepanner.png|E4L Source Panner configuration]]
