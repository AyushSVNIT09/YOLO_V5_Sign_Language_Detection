
## End-to-end Sign Language Detection

An end-to-end project that trains, validates, and deploys a sign-language detection model. The repository combines data ingestion and validation, model training and evaluation, and simple model-pushing utilities. It also includes a YOLOv5-based object detection/recognition subproject for detection tasks.

Highlights
- Full pipeline components: data ingestion, validation, training, model pushing.
- YOLOv5 integration for detection and inference (pretrained checkpoints included in `yolov5/`).
- Simple application entry point (`app.py`) to run pipeline tasks or demonstrations.

Table of contents
- Project description
- Quick start
- Repository layout
- Usage examples (train / infer)
- Dependencies
- Contributing
- License

## Quick start

1. Create and activate a virtual environment (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Run the application (example):

```powershell
python app.py
```

Notes
- The exact behavior of `app.py` depends on how the entry-point is implemented in this repo. Use it for quick demos or to trigger parts of the pipeline.
- For YOLO-based inference use the scripts under `yolov5/` (see the "YOLOv5 inference" section below).

## Repository layout

- `app.py` — top-level script / demo runner.
- `signLanguage/` — main project package containing pipeline components and utilities:
	- `components/` — modules for data ingestion, data validation, model training and model pushing.
	- `configuration/` — configuration helpers and integrations (S3 operations, etc.).
	- `constant/` — application constants and training pipeline constants.
	- `entity/` — dataclasses / entities (artifact and config definitions).
	- `exception/` — custom exceptions used by the pipeline.
	- `logger/` — logging configuration and helpers.
	- `pipeline/` — orchestrates the full training pipeline.
	- `utils/` — shared helper functions.
- `yolov5/` — forked/embedded YOLOv5 code for detection, training and inference. Contains scripts like `detect.py`, `train.py` and model weights (`*.pt`).
- `data/` — example or small sample files (e.g. `inputImage.jpg`).
- `templates/` — HTML templates for any simple front-end demo.

## Usage

Training pipeline
- The project includes a modular training pipeline inside `signLanguage/pipeline/` and `signLanguage/components/`.
- Typical steps: prepare data, run data validation, start model training, evaluate, then push the artifact.

If the project exposes a CLI or entry-point for training, use `app.py` or the appropriate module. Example (adapt paths as needed):

```powershell
python app.py         # may run the default demo or pipeline
# or run a specific pipeline module, e.g.:
python -m signLanguage.pipeline.training_pipeline
```

YOLOv5 inference (single image)
- Use the `yolov5/detect.py` script to run object detection using a provided weight file in the `yolov5/` folder.

```powershell
python yolov5\detect.py --weights yolov5\my_model.pt --source data\inputImage.jpg --img 640 --conf 0.25
```

Replace `my_model.pt` with `best.pt` or any other checkpoint included or generated during training.

Notes about GPU
- If you have CUDA available and the environment supports PyTorch/CUDA, YOLO and other training scripts will use the GPU automatically. Ensure your torch installation matches your CUDA version.

## Dependencies

- See `requirements.txt` for the full list. Typical packages used in this project include:
	- Python 3.8+
	- torch, torchvision (for YOLOv5 / training)
	- opencv-python
	- pandas, numpy
	- Flask (if the `templates/` folder is used for a tiny web demo)

Install with:

```powershell
pip install -r requirements.txt
```

## Testing

There are no automated tests included by default. To add tests, consider creating a `tests/` folder and using `pytest` to add unit and integration tests for individual components (data ingestion, validation, model trainer, etc.).

## Contributing

Contributions are welcome. A suggested workflow:

1. Fork the repository.
2. Create a feature branch.
3. Make changes and add tests where appropriate.
4. Open a pull request with a description of your changes.

Please follow the existing coding style and add small, focused commits.


## Contact / Issues

If you find a bug or want to request a feature, please open an issue on the repository or contact the maintainers listed in the project metadata.

---

If you'd like, I can:
- Add a short quick-start script that runs the entire training pipeline end-to-end with example data.
- Extract and document any CLI flags available in `app.py` or `yolov5/detect.py` so the README shows concrete, validated examples.

Tell me which of the above you'd like next and I'll implement it.
