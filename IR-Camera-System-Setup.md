## Introduction

If you look closely at an [interactive Harry Potter wand](https://shop.universalorlando.com/c/Harry-Potter-Interactive-Wands.html), its tip can reflect IR light. We can create our own DIY wand tracker with a Raspberry Pi Zero, a NoIR camera, and some other miscellaneous parts.

## Supplies

* [A wand](https://shop.universalorlando.com/c/Harry-Potter-Interactive-Wands.html)
* [Raspberry Pi Zero WH](https://www.adafruit.com/product/3708)
* [Raspberry Pi NoIR Camera V2](https://www.adafruit.com/product/3100)
* [Raspberry Pi Zero v1.3 Camera Cable](https://www.adafruit.com/product/3157)
* [Raspberry Pi Camera Board Case with 1/4" Tripod Mount](https://www.adafruit.com/product/3253)
* Portable tripod
* Two [IR LEDs](https://www.adafruit.com/product/387)
* Two 220&#8486; resistors
* Jumper wires
* Breadboard(s)

## Setting up the Pi

Check out the [rpi-setup](https://github.com/estherjk/rpi-setup) repo to set up a fresh Pi.

## Camera configuration

Connect the camera to the Pi using the camera cable. See [instructions with pictures](https://projects.raspberrypi.org/en/projects/raspberry-pi-zero-time-lapse-cam/5).

Enable camera support with [`raspi-config`](https://www.raspberrypi.org/documentation/configuration/camera.md):

```bash
sudo raspi-config
```

Go to **Interfacing Options > Camera** and select **Yes**. When prompted, reboot the Pi. The camera interface should now be enabled.

## Streaming video to a web browser

[mjpg-streamer](https://github.com/jacksonliam/mjpg-streamer) is a command-line application that generates JPEG frames and streams to different outputs, e.g. a web browser.

Install the dependencies:

```bash
sudo apt-get install cmake libjpeg8-dev gcc g++ git
```

Clone & build the project:

```bash
git clone https://github.com/jacksonliam/mjpg-streamer.git
cd mjpg-streamer/mjpg-streamer-experimental
make
sudo make install
```

Stream the video:

```bash
# From mjpg-streamer/mjpg-streamer-experimental
./mjpg_streamer -i input_uvc.so -o output_http.so
```

Open up a web browser and view the video stream: http://raspberrypi.local:8080/?action=stream.

*NOTE: Replace `raspberrypi.local` if you have changed the Pi's default hostname.*

## Wiring up the IR LEDs

### Selecting a resistor value

The resistor chosen is based on the [IR LED data sheet](https://cdn-shop.adafruit.com/datasheets/IR333_A_datasheet.pdf) and [calculating the appropriate value](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-led-series-resistor).

Enter the following values to determine the appropriate resistor value:

* Supply voltage: 5V
* Forward voltage: 1.2V
* Forward current: 20mA

The calculated resistor value = 190&#8486;. The nearest resistor value that I have is 220&#8486;.

### Verifying IR LED functionality

To test that the IR LED is functional, wire up the following circuit on a breadboard:

![IR LED Circuit](https://media.githubusercontent.com/media/estherjk/potter-pi/master/assets/potter-pi-led-circuit.png)

Refer to the [Raspberry Pi Pinout](https://pinout.xyz/) to determine where the 5V and GND pins are located.

Point the IR LED at the camera. You should see it lighting up! You may need to be in a darker room to see the LED more clearly.

### Affixing the IR LED to its final position

For the permanent setup, [solder the LED to solid wires](https://learn.adafruit.com/lets-put-leds-in-things/soldering) and mount it near the camera. Add another IR LED if you want to enhance the light reflecting off the wand.

![Final IR LED position mounted on top of camera](https://media.githubusercontent.com/media/estherjk/potter-pi/master/assets/potter-pi-setup.jpg)

Now, take your wand and point it at the camera. It should light up! See this [video](https://youtu.be/3yeKurYlRuw).