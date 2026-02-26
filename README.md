# rnbo-gulfstream-temperature-map
A RNBO web-based interactive that allows one to explore a Gulf Stream temperature map as a parameter-mapping sonification.

---

## Notes to Get Started

Web audio REQUIRES that a user interact with the page before audio can play. That’s why I added
“start audio” button, but it could be something else.

**You’ll need to add index.html and app.js**

See [https://github.com/jpbellona/rnbo-sanctuary-in-sound](https://github.com/jpbellona/rnbo-sanctuary-in-sound) for code example

### 1. audio buffers

Based on that example, you’ll need to define the audio buffers in your app.js code

`const densebufferId1 = “h1"; //we have a [buffer~ my_sample] object in our patch`

Temperature map has “a1” through “a8” in RNBO.  See image in GitHub for all audio buffers used in RNBO patch

### 2. your map image

`pixelmap = await loadImage(“the map image file“)`

### 3. audio files

`// Load our samples as ArrayBuffers;  you’ll need this
	const fileResponse = await fetch("Dense.wav"); 
//wav is better for all browsers, but could do .mp3 for quicker load.
	const arrayBuf = await fileResponse.arrayBuffer();`

### 4. access to RNBO parameters

Temperature Map RNBO parameters.

#### Param “audiofile”

device.parametersById.get(‘audiofile’).value = (give this a value 0-8, where 0-7 are audio files and 8 stops audio.)
	
  0 = temperature
	1 = Florida
	…
	8 = turn audio off

#### Param “gain”

device.parametersById.get(‘gain’).value = 127 is max volume, and 0 is off

#### Param “trans”

device.parametersById.get(‘trans’).value = -24 to +24 range, transposition of Gulf Temperature audio sample only.  Map temperature color to this value.

---

## Other Notes

We COULD do this mapping via synthesis instead of audio samples and pitch shifting. I’m just porting over what we had previously.
