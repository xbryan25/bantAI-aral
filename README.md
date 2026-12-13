# BantAI-Aral: A Real-Time Webcam Focus Monitor Using Phone Detection and Eye-State Classification to Combat Study Distractions

A webcam app that watches you while you study and sounds an alarm when you pick up your phone or fall asleep. CSC173 Deep Computer Vision final project.

## Quick start
Needs Python 3.12 and [uv](https://docs.astral.sh/uv/).
```
uv venv --python 3.12
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
.venv\Scripts\activate
python app/bantay_aral.py
```
Full setup, calibration and testing steps: [how_to_run.md](how_to_run.md).

## Repository
```
app/          the app and its helper scripts
notebooks/    model training notebooks (Google Colab)
runs/         trained models, metrics, plots, system-test results
```

## Credits
- [MRL Eye Dataset](http://mrl.cs.vsb.cz/eyedataset.html) 
- [Mobile Phone Detection in School Environments](https://universe.roboflow.com/university-of-north-texas-towap/mobile-phone-detection-in-school-enviroments) (Roboflow Universe) 
- Ultralytics YOLOv8 
- torchvision MobileNetV2 
- Google MediaPipe
