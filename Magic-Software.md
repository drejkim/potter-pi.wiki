## Requirements

* Python 3.7.4
* OpenCV 4.1.2
* TensorFlow 2.0.0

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

### Creating `.env` file

Copy `.env.example` as `.env`:

```bash
cp .env.example .env
```

Make sure to update the listed Home Assistant parameters.

### Running the main Python script

Then, run the main script with the IR camera system video stream URL as a command-line argument:

```bash
python main.py http://raspberrypi.local:8080/?action=stream
```

*NOTE: Replace `raspberrypi.local` if you have changed the Pi's default hostname.*

Keys available on any open window:

* `S` - Save wand pattern as an image (for data collection; saves to `./data/` directory)
* `Q` - Quit

## Training the Spell Classifier Model

### Data structure

Organize the wand pattern images in the `./data/` directory with the following structure:

```
# data directory
.
├── test
│   ├── lumos
│   ├── nox
│   ├── revelio
│   ├── unknown
│   .
│   └── <spell>
│ 
└── train
    ├── lumos
    ├── nox
    ├── revelio
    ├── unknown
    .
    └── <spell>
```

Use an 80-20 training-to-test split to start.

### Build a new model

From the `training` directory, run the following script:

```bash
# Update the following lines with new filenames...
#     model.save('../models/spell_detector_model_new.h5')
#     save_class_labels(train_data_gen.class_indices, '../models/spell_detector_classes.json')

python build_model.py
```

### Testing a model

From the `training` directory, run the following script:

```bash
# Update the following line with the desired model filename to test:
#     model = tf.keras.models.load_model('../models/spell_detector_model.h5')

python test_model.py
```

### Using the new model

In `main.py` update the following lines with the new model file (`.h5`) and classes file (`.json`):

```py
spell_classifier = SpellClassifier(
    'models/spell_detector_model.h5',
    'models/spell_detector_classes.json'
)
```