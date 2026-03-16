# YOLOv8 Car Object Detection

This project adapts the Kaggle "Car Object Detection" dataset (`sshikamaru/car-object-detection`) to YOLOv8 for quick experimentation. The main artifact is `kaggle_train_notebook.ipynb`, which converts the CSV annotations, trains a small YOLOv8 model, and runs inference straight inside a Kaggle notebook without any other files.

## Getting started

1. Upload the repository's notebook (and this README) to a new Kaggle Notebook session.
2. Use `Notebook` → `Add data` and attach `sshikamaru/car-object-detection` so the read-only assets live under `/kaggle/input/datasets/sshikamaru/car-object-detection/data`.
3. Run the cells sequentially. The first code cell checks the dataset and prepares the `data/` folder, the next cell installs `ultralytics`, `opencv-python`, `matplotlib`, and `Pillow`, and the following cell converts the CSV into YOLO label files plus `data/data.yaml`.
4. The training cell runs `YOLO('yolov8n.pt').train(...)` (project `runs/detect/car-object`) so you only need the notebook. After the training cell finishes, rerun the inference cell to visualize predictions from `runs/detect/**/*.pt`.

## Notes

- The notebook already contains code to display a sample annotation, train the model, and show predictions, so no extra scripts are required on Kaggle.
- If you want to train locally, copy the `data/` folder produced by the notebook and run `train.py --data data/data.yaml --weights yolov8n.pt` from this repository.
