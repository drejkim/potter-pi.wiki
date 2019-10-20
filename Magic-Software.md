## Requirements

* Python 3.7.4
* OpenCV 4.1.2

## Installation

Create a Python virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

To install OpenCV and have it work with a Python virtual environment, see the [pyenv-opencv Wiki](https://github.com/drejkim/pyenv-opencv/wiki/Python-3).

## Usage

```bash
python main.py http://raspberrypi.local:8080/?action=stream
```

*NOTE: Replace `raspberrypi.local` if you have changed the Pi's default hostname.*

Keys available on any open window:

* `S` - Save wand pattern as an image (for data collection; saves to `./data/` directory)
* `Q` - Quit