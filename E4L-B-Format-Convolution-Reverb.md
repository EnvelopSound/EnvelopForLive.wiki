[[/media/E4L-B-Format-Convolution-Reverb.png|E4L B-Format Convolution Reverb]]

The **E4L B-Format Convolution Reverb** is an innovative spatial audio effect which applies uses multi-channel convolution to simulate reverberation in a 3D space based upon a B-format impulse response. This devices operates in the Ambisonics domain and must be placed after a spatialization device on the same chain, such as an [[E4L Source Panner]].

The **W**, **X**, **Y** and **Z** buttons can be used to select individual impulse response WAV files for each of the HOA channels. Alternatively, impulse response files may be dragged and dropped onto the sample bins, or a folder containing 4 impulse responses may be dragged and dropped.

The behavior of the impulse response may be modified using various controls. **Size** scales the impulse response to shorten or lengthen the reverberation time. **Rotate** controls modify the orientation of the impulse response by mutating the **Yaw**, **Pitch** and **Roll** of the impulse response. The **Dist** control simulates distance attenuation, in which late reflections are less affected by the distance of a sound source to the listener. By default, this setting is in a **Lock** mode and will receive distance metadata from an [[E4L Source Panner]] device on the same track.

There are four stages of EQ filtering applied. The first stage applies to the **Dry** signal. The second stage applies to the **Wet** signal, before it is convolved. The third stage is applied to the result of the **Early** convolutions. And the fourth and final stage is applied to the result of the **Late** reflections.

The **Dry/Wet** control adjusts the relative balance of the **Dry** and **Wet** signal chains, and there are additional gain controls applied to adjust the level of the **Early** and **Late** stages.

The diagram below indicates the DSP signal routing:

[[/media/E4L-B-Format-Convolution-Reverb-DSP.png|E4L B-Format Convolution Reverb DSP Diagram]]
