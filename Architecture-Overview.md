## Diagram

![Potter Pi Architecture](https://media.githubusercontent.com/media/estherjk/potter-pi/master/assets/potter-pi-architecture.png)

## How It Works

### IR Camera System

The [IR Camera System](https://github.com/estherjk/potter-pi/wiki/IR-Camera-System-Setup) consists of a Raspberry Pi Zero, a [NoIR camera](https://www.raspberrypi.org/products/pi-noir-camera-v2/) and two IR LEDs. When the wand tip is in view, the emitted IR light is reflected back to the camera. The video is then streamed over WiFi so that another computer can receive the video feed, track the wand, classify and detect spells.

### Magic Software

The [Magic Software](https://github.com/estherjk/potter-pi/wiki/Magic-Software) processes the video stream using [OpenCV](https://opencv.org/) to isolate the illuminated wand tip from the rest of the frame. The wand pattern is then sent to a Spell Classifier, which uses [TensorFlow](https://www.tensorflow.org/) to determine the spell. The Spellcaster triggers the spells using the [Home Assistant REST API](https://developers.home-assistant.io/docs/en/external_api_rest.html) to turn on / off lights, say hidden messages, and so on.

The software can detect three spells and can be easily extended to add more:

| **Spell** | **Wand Pattern** |
|-----------|---|
| Lumos     | ![Lumos](https://media.githubusercontent.com/media/estherjk/potter-pi/master/data/test/lumos/pattern_1570831366.830365.png) |
| Nox       | ![Nox](https://media.githubusercontent.com/media/estherjk/potter-pi/master/data/test/nox/pattern_1570831758.995819.png)   |
| Revelio   | ![Revelio](https://media.githubusercontent.com/media/estherjk/potter-pi/master/data/test/revelio/pattern_1570832079.477951.png)  |

In theory, this can run on the Pi powering the IR Camera System, but you will get better performance on a standard computer. Plus, you can see the video output, which is helpful for testing and debugging purposes.

### Home Assistant

[Home Assistant](https://github.com/estherjk/potter-pi/wiki/Home-Assistant) is an open source home automation framework that runs on a local server (in this case, a different Raspberry Pi). You can organize all your smart devices and create rules for various automations. In this project, automations have been set up for each spell: Lumos, Nox, and Revelio. When a spell has been cast by the Magic Software, the appropriate automation is triggered.