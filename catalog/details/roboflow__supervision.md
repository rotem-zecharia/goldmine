# roboflow/supervision

We write your reusable computer vision tools. 💜

## features

- **Works with your model.** Keep the detector you already use: RF-DETR, Ultralytics, Transformers, SAM, Roboflow Inference, and more all convert into the same `sv.Detections`, so switching models does not mean rewriting your pipeline.
- **Small building blocks that compose.** Annotators, zones, filters, and dataset tools each do one thing and chain together, so a prototype grows into an application without a rewrite.
- **Light to install.** The core package needs no deep learning framework, only NumPy, SciPy, Pillow, Matplotlib, PyAV, and a few small utilities.
- **Fast and typed.** Operations are vectorized with NumPy, and the package ships type hints for your editor and type checker.
- **Open source.** MIT licensed and developed in the open with a large community of contributors.

Want to try it before installing? Open the [demo notebook in Colab](https://colab.research.google.com/github/roboflow/supervision/blob/main/demo.ipynb).

## installation

Pip install the supervision package in a [**Python>=3.10**](https://www.python.org/) environment.

```bash
pip install supervision
```

Exporting metric results to pandas needs the `metrics` extra: `pip install "supervision[metrics]"`. For conda, uv, and installing from source, see the [install guide](https://supervision.roboflow.com/latest/#install).

## 🔥 Quickstart

### Detect and annotate

[RF-DETR](https://github.com/roboflow/rf-detr) returns `sv.Detections` directly, with no conversion step. Install it with `pip install rfdetr`.

<!--phmdoctest-skip-->

```python
import supervision as sv
from PIL import Image
from rfdetr import RFDETRMedium

image = Image.open("path/to/image.jpg").convert("RGB")
model = RFDETRMedium()
detections = model.predict(image, threshold=0.5)

annotated_image = sv.BoxAnnotator().annotate(scene=image.copy(), detections=detections)
annotated_image = sv.LabelAnnotator().annotate(
    scene=annotated_image, detections=detections
)
```

<details>
<summary>👉 using another framework</summary>

Supervision is model agnostic. [Connectors](https://supervision.roboflow.com/latest/detection/core/) turn the output of Roboflow Inference, Ultralytics, Transformers, SAM, Detectron2, MMDetection, YOLO-NAS, PaddleDet, NCNN, Azure AI Vision, and VLMs into the same `sv.Detections` object.

<!--phmdoctest-skip-->

```python
import supervision as sv
from PIL import Image
from ultralytics import YOLO

image = Image.open("path/to/image.jpg")
model = YOLO("yolov8n.pt")
detections = sv.Detections.from_ultralytics(model(image)[0])
```

Running with [Inference](https://github.com/roboflow/inference) requires a [Roboflow API KEY](https://docs.roboflow.com/api-reference/authentication#retrieve-an-api-key), read here from the `ROBOFLOW_API_KEY` environment variable.

<!--phmdoctest-skip-->

```python
import os

import supervision as sv
from PIL import Image
from inference import get_model

image = Image.open("path/to/image.jpg")
model = get_model(model_id="rfdetr-small", api_key=os.environ["ROBOFLOW_API_KEY"])
detections = sv.Detections.from_inference(model.infer(image)[0])
```

</details>

### Filter, count, and draw

Once predictions are `sv.Detections`, every tool works the same way. This example runs without any model.

```python
import numpy as np
import supervision as sv

image = np.zeros((240, 320, 3), dtype=np.uint8)
detections = sv.Detections(
    xyxy=np.array([[20, 30, 120, 200], [180, 40, 300, 210], [130, 10, 170, 60]]),
    confidence=np.array([0.92, 0.81, 0.35]),
    class_id=np.array([0, 0, 1]),
)

detections = detections[detections.confidence > 0.5]
zone = sv.PolygonZone(polygon=np.array([[0, 0], [160, 0], [160, 240], [0, 240]]))
in_zone = zone.trigger(detections)

annotated = sv.BoxAnnotator().annotate(scene=image.copy(), detections=detections)
annotated = sv.LabelAnnotator().annotate(scene=annotated, detections=detections)

assert in_zone.tolist() == [True, False]
assert zone.current_count == 1
```

Mix and match more than 20 [annotators](https://supervision.roboflow.com/latest/detection/annotators/) to build the visualization your use case needs.

https://github.com/roboflow/supervision/assets/26109316/691e219c-0565-4403-9218-ab5644f39bce

### Datasets

Load, split, merge, and convert datasets between YOLO, COCO, and Pascal VOC. Images load on demand.

<!--phmdoctest-skip-->

```python
import tempfile

import supervision as sv

dataset = sv.DetectionDataset.from_yolo(
    images_directory_path="dataset/images",
    annotations_directory_path="dataset/labels",
    data_yaml_path="dataset/data.yaml",
)
train_dataset, valid_dataset = dataset.split(split_ratio=0.8)

for path, image, detections in train_dataset:
    ...

output_dir = tempfile.mkdtemp()
train_dataset.as_coco(
    images_directory_path=f"{output_dir}/train",
    annotations_path=f"{output_dir}/train/_annotations.coco.json",
)
```

## 🧰 What's inside

| Area                              | What you get                                                  
