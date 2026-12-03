# MSBA 503 Take-Home Assignment: Object Detection Model Comparison

## What this project does

This project tests three AI models that find objects in photos (people, cats, cars and so on) and compares them on:

- **Speed:** how many seconds each model takes per image
- **Objects found:** how many things it detects
- **Confidence:** how sure it is about each detection (0 to 1)

It also measures simple image properties without AI: brightness, contrast, sharpness, edge density (how busy the image is) and the main color.

## The three models

| Model | Main idea | Expected strength |
|---|---|---|
| **YOLOv8n** | Looks at the whole image once | Fastest |
| **Faster R-CNN** | First finds likely object regions, then checks each one | Most accurate, but slowest |
| **SSD300** | Shrinks the image to 300×300 and looks once | Fast, but can miss small objects |

All three were trained on COCO, a public dataset of everyday photos with 80 common object types. Each model only counts a detection when it is at least **50% confident**, so the comparison is fair.

## Files

- `MSBA503_Object_Detection.ipynb`: the code, with comments and printed results
- `README.md`: this file

The images are not uploaded here. The notebook downloads them automatically.

## What images to use

- **How many:** at least 10. This project uses 10.
- **Type:** `.jpg` or `.png` photos of everyday scenes with common objects such as people, animals, vehicles, furniture, food or sports gear.
- **Mix:** include indoor and outdoor scenes, busy and simple scenes, and large and small objects, so you can see where each model does well or struggles.
- **Where from:** this project uses 10 public photos from the COCO 2017 validation set (cocodataset.org). To use your own, put them in a folder called `images` next to the notebook and set `IMAGE_URLS = []` in the image cell.

## How to run it

1. Install Python 3.10 or newer, and Jupyter Notebook.
2. Open `MSBA503_Object_Detection.ipynb` in Jupyter.
3. Run the first cell to install the packages, then click **Kernel → Restart**.
4. Click **Run → Run All Cells**.

The notebook will:

1. download the images and the three models
2. run each model on each image and time it
3. print a results table for each image and a summary table for each model
4. show two example images with boxes drawn around the detected objects
5. calculate the non-AI image features
6. save the results to `detection_results.csv` and `extra_features.csv`

## Notes

- Each model runs once before timing starts (a "warm-up"), because the first run is always slower.
- Times depend on your computer. This project was run on a CPU, so a GPU would be faster. The ranking of the models should stay about the same.

## Packages used

`ultralytics`, `torch`, `torchvision`, `opencv-python`, `scikit-learn`, `pandas`, `matplotlib`, `Pillow`, `requests`
