# Smart Waste Sorter (Raspberry Pi)

A Raspberry Pi bin that looks at a piece of trash with a camera, asks a vision AI model what it is, and turns a servo-driven flap to send it into the right bin: **recycling**, **compost**, or **landfill**.

---

## How it works

```
 Camera / test image ──► Resize + JPEG encode ──► Liquid AI vision model (lfm3-vl-2b)
                                                          │
                                                          ▼
                                     JSON verdict: material, recyclable, bin, confidence
                                                          │
                                                          ▼
                              Servo on GPIO 18 swings the diverter to the chosen bin
                                     then returns to the neutral (landfill) position
```

1. **Capture** – `run_sorter_cycle()` grabs one frame from the USB/Pi camera (device `0`), or loads an image file if you pass one in.
2. **Prepare** – `encode_frame()` shrinks the frame to 512×512, compresses it to JPEG (quality 80), and converts it to base64 so it can be sent over the API.
3. **Classify** – `classify_waste()` sends the image plus a prompt to the `lfm3-vl-2b` vision-language model through Liquid AI's OpenAI-compatible API. The model is told to answer **only** in JSON:
   ```json
   {
     "material": "aluminum can",
     "recyclable": true,
     "bin": "recycling",
     "confidence": 0.92
   }
   ```
4. **Sort** – `actuate_bin()` looks up the servo position for that bin, moves the diverter there for 1.5 seconds, then swings it back to the neutral position.
5. **Fail safe** – If the camera, network, model, or JSON parsing fails, the item goes to **landfill**, so a bad guess never contaminates the recycling or compost.

The script also prints how long the model took to answer (in milliseconds), which is handy for checking speed on the Pi.

---

## Servo positions

The servo is on **GPIO 18** using the `lgpio` pin driver (works on the Raspberry Pi 5 and newer OS images). Pulse widths are set to 0.5–2.5 ms for a full sweep.

| Bin        | Servo value | Position      |
|------------|-------------|---------------|
| Recycling  | `-1.0`      | One end       |
| Landfill   | `0.0`       | Center (home) |
| Compost    | `1.0`       | Other end     |

Landfill doubles as the resting position, so a "landfill" decision means the flap simply stays centered.

---

## Hardware

- Raspberry Pi (tested setup uses the `lgpio` backend)
- Camera (USB webcam or Pi camera that shows up as video device `0`)
- Hobby servo (e.g. SG90 / MG90S) wired to GPIO 18, 5V, and GND
  - A separate 5V supply for the servo is recommended so it doesn't brown out the Pi; tie the grounds together.
- Bin with a diverter flap mounted on the servo horn

---

## Software setup

### 1. Clone and create a virtual environment
```bash
git clone <your-repo-url>
cd <repo-folder>
python3 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

| Package          | Why it's needed                                   |
|------------------|---------------------------------------------------|
| `openai`         | Client for Liquid AI's OpenAI-compatible API      |
| `opencv-python`  | Camera capture, resizing, JPEG encoding           |
| `numpy`          | Image arrays (used by OpenCV)                     |
| `pillow`         | Image handling                                    |
| `python-dotenv`  | Loads the API key from `.env`                     |
| `gpiozero`       | Simple servo control                              |
| `rpi-lgpio`      | GPIO backend for newer Pi models / OS versions    |

### 3. Add your API credentials
Create a file named `.env` in the project folder:
```
LIQUID_API_KEY=your_api_key_here
# Optional – defaults to https://api.liquid.ai/v1
LIQUID_BASE_URL=https://api.liquid.ai/v1
```
`.env` is listed in `.gitignore`, so your key won't be committed.

---

## Running it

```bash
python waste_sorter.py
```

By default the script runs **one sorting cycle** on `test.jpg`. If `test.jpg` doesn't exist, it creates a random-noise placeholder image so you can test the full pipeline (API call + servo movement) without a real item.

To sort a real photo, put it in the folder as `test.jpg`, or call the function yourself:
```python
from waste_sorter import run_sorter_cycle
run_sorter_cycle("my_bottle.jpg")   # sort a saved image
run_sorter_cycle()                  # take a live photo from the camera
```

Example output:
```
[PIPELINE] Querying lfm3-vl-2b...
[DECISION] (842.3ms): {'material': 'plastic bottle', 'recyclable': True, 'bin': 'recycling', 'confidence': 0.88}
[ACTUATOR] Directing diverter to RECYCLING (pos: -1.0)
```

---

## Project files

| File               | Purpose                                                  |
|--------------------|----------------------------------------------------------|
| `waste_sorter.py`  | Main program: capture, classify, and actuate             |
| `requirements.txt` | Python packages to install                               |
| `.gitignore`       | Keeps secrets, virtual envs, logs, and test images out of Git |
| `.env`             | Your API key (you create this; never committed)          |

---

## My contibutions
I was in charge of bug fixing and quality on the Raspberry Pi side of the project. My job was to make sure the sorter ran reliably from start to finish: tracking down problems in the code, testing the full pipeline from camera capture to the AI decision to the servo movement, and making the system easier and more dependable to use on the Pi. I focused on catching errors before they caused bad sorts, checking that the servo moved to the correct bin, and smoothing out issues so the rest of the team could build on a stable setup.

## Known limitations / ideas for next steps
I was in charge of bug fixing and quality on the Raspberry Pi side of the project. My job was to make sure the sorter ran reliably from start to finish: tracking down problems in the code, testing the full pipeline from camera capture to the AI decision to the servo movement, and making the system easier and more dependable to use on the Pi. I focused on catching errors before they caused bad sorts, checking that the servo moved to the correct bin, and smoothing out issues so the rest of the team could build on a stable setup.

- **One item per run.** The script sorts a single item and exits. A loop (or a button / motion sensor trigger) would make it run continuously.
- **Confidence isn't used yet.** Low-confidence answers could be routed to landfill automatically, matching the existing fail-safe idea.
- **Short reply limit.** `max_tokens=60` is tight for the JSON answer; if the model's reply gets cut off, parsing fails and the item goes to landfill. Raising it to ~100 would add headroom.
- **Placeholder image.** The random-noise test image only checks that the pipeline runs end to end — the model's answer on it is meaningless. If creating it errors on your OpenCV version, replace it with `numpy.random.randint(0, 255, (512, 512, 3), dtype=numpy.uint8)`.
- **Needs internet.** Classification happens in the cloud, so the bin won't sort correctly offline (it will default everything to landfill).
