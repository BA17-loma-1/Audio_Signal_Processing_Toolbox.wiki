# Audio Signal Processing Toolbox for Android

This app is developed at [Zurich University of Applied Sciences](https://www.zhaw.ch/engineering) for the [Centre for Signal Processing / Communications Engineering](https://www.zhaw.ch/en/engineering/institutes-centres/zsn/) by two computer science students as part of their bachelor thesis.  

This toolbox includes four types of FIR filters and various other audio effects. These filters and effects can be chained in series.  
You can visually analyse the audio signal in real time in the time and frequency domain. Also you can compare the signal before and after it passes the filter and effects chain.

<table>
<tbody>
<tr>
<td>
<figure>
    <img src="https://www.georgiou.ch/zhaw/bait17/img/aspta_screenshot07.png" alt="Filter and audio effects chain">
  </figure>
<p><figcaption>Fig. 1:  Filter and audio effects chain</figcaption></p>
</td>
<td>
<figure>
    <img src="https://www.georgiou.ch/zhaw/bait17/img/aspta_screenshot08.png" alt="Audio effects settings">
  </figure>
<p><figcaption>Fig. 2:  Audio effects settings</figcaption></p>
</td>
<td>
<figure>
    <img src="https://www.georgiou.ch/zhaw/bait17/img/aspta_screenshot10.png" alt="Visualisation configuration">
  </figure>
<p><figcaption>Fig. 3:  Visualisation configuration</figcaption></p>
</td>
</tr>
<tr>
<td>
<figure>
    <img src="https://www.georgiou.ch/zhaw/bait17/img/aspta_screenshot09.png" alt="Waveform view">
  </figure>
<p><figcaption>Fig. 4:  Waveform view</figcaption></p>
</td>
<td>
<figure>
    <img src="https://www.georgiou.ch/zhaw/bait17/img/aspta_screenshot01.png" alt="Waveform and spectrogram view">
  </figure>
<p><figcaption>Fig. 5:  Time and frequency domain visualisation</figcaption></p>
</td>
<td>
  <figure>
  <img src="https://www.georgiou.ch/zhaw/bait17/img/aspta_screenshot02.png" alt="Spectrogram view 1" />
  </figure>
 <figcaption>Fig. 6:  Spectrogram</figcaption>
</td>
</tr>
</tbody>
</table>
<p align="center">
  <figure>
  <img src="https://www.georgiou.ch/zhaw/bait17/img/aspta_screenshot04.png" alt="Spectrogram ringmod + bitcrusher">
  </figure>
</p>
<p align="center">
  <figcaption>Fig. 7:  Ring modulator + bitcrusher = fun</figcaption>
</p>

# Credits

Audio Signal Processing Toolbox for Android uses different libraries and algorithms:  
* [JTransforms](https://sites.google.com/site/piotrwendykier/software/jtransforms): first open source, multithreaded FFT library written in pure Java by _Piotr Wendykier_
* [JavaZOOM JLayer](http://www.javazoom.net/javalayer/javalayer.html): MP3 decoder/player/converter library for Java
* The spectrogram code is developed for [Spectrogram app](https://play.google.com/store/apps/details?id=net.galmiza.android.spectrogram) by _Guillaume Adam_ and adapted for Audio Signal Processing Toolbox
* Modulation and delay effects are implemented in MATLAB by _Professor A D Marshall (University of Cardiff, UK)_ and translated into Java
* The code for the tube distortion algorithm is written by Bendiksen, Dutilleux and Zölzer and can be found in DAFX Digital Audio Effects, second edition, pages 122-123
* Bit crusher algorithm is written by David Lowenfels and shared on [MusicDSP source code archive](http://www.musicdsp.com)
* Soft clipper algorithm is based on the original idea from _Laurent de Soras ([Ohm Force](https://www.ohmforce.com))_