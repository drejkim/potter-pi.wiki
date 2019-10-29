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

## Updating the Spell Detection Parameters

Based on your environment, experiment with the parameters in `magic/detector.py` to figure out what works best:

```py
def __init__(self, video_src, spell_classifier, spellcaster):
    ...

    # Background subtraction properties
    self.background_subtractor = cv.createBackgroundSubtractorMOG2(history=100, varThreshold=50, detectShadows=False)

    # Detection & tracking properties
    self.update_interval = 5
    self.feature_params = dict(
        maxCorners = 5,
        qualityLevel = 0.01,
        minDistance = 30)
    self.lk_params = dict(
        winSize  = (25, 25),
        maxLevel = 7,
        criteria = (cv.TERM_CRITERIA_EPS | cv.TERM_CRITERIA_COUNT, 10, 0.03))

    ...
```

If you’re running into performance issues, consider disabling background subtraction in `main.py`:

```py
# Set is_remove_background_enabled to False
SpellDetector(video_src, spell_classifier, spellcaster).run(is_remove_background_enabled=False)
```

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

## Limitations

* Potter Pi works best in a room without too much light, e.g. sunlight, a bright lamp.
* Some wand patterns that are clearly incorrect will get classified as one of the known spells. Spell detection gets better with more images used to train the classifier. Try saving more images to improve the model accuracy.
* An **unknown** class is used to handle unrecognized spells. This may not necessarily scale well if more classes are added. In the future, it may be better to use thresholding to classify spells as unknown.
* Spells are classified based on a static image. In reality, spells have a start and an end point. Future improvements can utilize video classification or time series methods to create more sophisticated models for classifying spells.