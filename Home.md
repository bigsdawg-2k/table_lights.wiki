Welcome to the table_lights wiki!

Website detailing workaround to use RGBW LEDs with FastLED library:
[https://www.partsnotincluded.com/fastled-rgbw-neopixels-sk6812/](https://www.partsnotincluded.com/fastled-rgbw-neopixels-sk6812/) or here as a PDF: [PDF copy](https://github.com/bigsdawg-2k/table_lights/blob/main/datasheets/FastLED%20with%20RGBW%20NeoPixels%20(SK6812)%20-%20Parts%20Not%20Included.pdf)

The following is a copy and paste of the steps (with some paraphrasing) and has been copied as a backup, incase the original site disappears:
This hack works by exploiting the fact that WS2812B LEDs and SK6812 LEDs have similar data timing. It’s not identical, but it’s close enough to make this work. The trick is to tell FastLED that we’re writing to a WS2812B strip, but insert an extra ‘white’ byte between each RGB group.

To do this, we create a special ‘CRGBW’ struct that adds the extra byte, and a few helper functions to integrate with FastLED. I rewrote Jim’s code a bit so the assignment methods more closely match their FastLED counterparts, and I also added an operator overwrite so you can assign CRGB colors directly. ~~Here’s the code, in full:~~ (code is in src/FastLED_RGBW.h)

Include the header file using:
`#include "FastLED_RGBW.h"`

When defining the LED array, we also need a CRGB pointer to send to the `addLEDs()` function. We do this like so:
```
#define NUM_LEDS 60

// FastLED
CRGB leds[NUM_LEDS];

// FastLED with RGBW
CRGBW leds[NUM_LEDS];
CRGB *ledsRGB = (CRGB *) &leds[0];
```

Lastly, when we create the FastLED controller we need to inflate the number of LEDs to account for the extra bytes. The header file has a helper function for this, named `getRGBWsize()` . The function takes the number of RGBW LEDs as an argument and returns the number of CRGB elements that cover that many bytes.

Now when we create the FastLED controller in the `setup()` function, we use both the CRGB pointer and the size function:

```
#define DATA_PIN 6

//FastLED
FastLED.addLeds<WS2812B, DATA_PIN, RGB>(leds, NUM_LEDS);

//FastLED with RGBW
FastLED.addLeds<WS2812B, DATA_PIN, RGB>(ledsRGB, getRGBWsize(NUM_LEDS));
```

Once the strip is set up, you can set LED colors just like you would normally:

```
// Set Standard FastLED Color
leds[0] = CRGB::Red;

// Set Individual Colors
leds[0].r = 255;
leds[0].g = 128;
leds[0].b = 64;
leds[0].w = 32; // Specific to RGBW

leds[0] = CRGB(255, 128, 64);
leds[0] = CRGBW(255, 128, 64, 32);

// Set HSV Color
leds[0] = CHSV(hue, sat, val);
```
## Example
Here is a basic example sketch that works with SK6812 strips. It does a color wipe for each channel (red, green, blue, and white), then does a rainbow pattern for a 5 seconds and repeats.
```
/* FastLED RGBW Example Sketch
 *
 * Example sketch using FastLED for RGBW strips (SK6812). Includes
 * color wipes and rainbow pattern.
 *
 * Written by David Madison
 * http://partsnotincluded.com
*/

#include "FastLED.h"
#include "FastLED_RGBW.h"

#define NUM_LEDS 60
#define DATA_PIN 6

CRGBW leds[NUM_LEDS];
CRGB *ledsRGB = (CRGB *) &leds[0];

const uint8_t brightness = 128;

void setup() { 
	FastLED.addLeds<WS2812B, DATA_PIN, RGB>(ledsRGB, getRGBWsize(NUM_LEDS));
	FastLED.setBrightness(brightness);
	FastLED.show();
}

void loop(){
	colorFill(CRGB::Red);
	colorFill(CRGB::Green);
	colorFill(CRGB::Blue);
	fillWhite();
	rainbowLoop();
}

void colorFill(CRGB c){
	for(int i = 0; i < NUM_LEDS; i++){
		leds[i] = c;
		FastLED.show();
		delay(50);
	}
	delay(500);
}

void fillWhite(){
	for(int i = 0; i < NUM_LEDS; i++){
		leds[i] = CRGBW(0, 0, 0, 255);
		FastLED.show();
		delay(50);
	}
	delay(500);
}

void rainbow(){
	static uint8_t hue;

	for(int i = 0; i < NUM_LEDS; i++){
		leds[i] = CHSV((i * 256 / NUM_LEDS) + hue, 255, 255);
	}
	FastLED.show();
	hue++;
}

void rainbowLoop(){
	long millisIn = millis();
	long loopTime = 5000; // 5 seconds

	while(millis() < millisIn + loopTime){
		rainbow();
		delay(5);
	}
}
```

## Limitations
FastLED is a huge library, and unfortunately not all of its helper functions work with this hack. From my testing, while the basic features of the library work the more advanced ones do not. For instance – while non-destructive brightness works perfectly, the color temperature functions do not work at all.

These problems come down to the additional bytes added by the CRGBW struct, in combination with the hard-coded color order. Any function that references the raw array members will be cyclically referencing the wrong color channels.

The other obvious limitation is that this only works with RGBW strips that share protocols already in the FastLED library. SK6812 strips (RGBW NeoPixels) work fine using the WS2812B protocol, but you may need to write your own protocol class if you cannot find one already supported.

Lastly, a not-so-obvious limitation is that for LED byte counts that are not factors of 12, junk data is sent past the defined LED array, causing stray colors to show up on the next LED. This is only an issue if the number of LEDs in the code is less than the number of physical LEDs. You can also get around this by defining the CRGBW array as one element larger than necessary, and leaving those last four bytes at 0.