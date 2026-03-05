HOW TO RUN THE PROJECT

UNI: ak5455

FILE STRUCTURE REQUIRED:

```bash
features.py
intrinsics.py
main.py
ransac.py
triangulation.py
utils.py
utils_visualizations.py
visualize_viser.py
requirements.txt
image1.png
image2.png
```

INSTALL REQUIRED DEPENDENCIES:

```bash
pip install -r requirements.txt
```

RUN THE POSE ESTIMATION:

```bash
python main.py
```

VISUALISE THE 3D RECONSTRUCTION:

```bash
python visualize_viser.py outputs/<run_folder>/step5_scene_data.npz
```

