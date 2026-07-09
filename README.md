# Unbox

**Turn any image into an interactive, explorable experience.**

Unbox detects individual objects within an image, segments them with precise boundaries, and allows users to interact with each object independently.

Upload a Pinterest pin, outfit photo, product image, room photo, or almost any other image. Unbox identifies the objects inside it and makes each one individually selectable.

## The Idea

The core experience is simple:

> **See something you like? Tap it.**

Instead of looking at an outfit and manually searching for the shoes, jacket, or bag, Unbox detects each item and makes it independently clickable.

Users can select one or multiple objects to:

- Search for similar products
- Shop individual items
- Save objects
- Share specific items
- Find more information about them

The same experience extends beyond fashion. Users can select furniture from room photos, cars from street images, dishes from food photos, or objects from general images.

## How It Works

```text
                         Input Image
                              │
                              ▼
                       Grounding DINO
                  Open-Vocabulary Detection
                              │
                              ▼
                       Bounding Boxes
                              │
                              ▼
                             SAM
                     Object Segmentation
                              │
                              ▼
                    Segmentation Masks
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
             Polygon Boundaries   Object Extraction
                    │                   │
                    ▼                   ▼
            Interactive Objects   Individual Images
                    │
                    └─────────┬─────────┘
                              ▼
                    Search / Shop / Save



Architecture
Grounding DINO

Unbox uses IDEA-Research/grounding-dino-tiny for open-vocabulary object detection.

Unlike traditional object detectors limited to predefined categories, Grounding DINO detects objects using natural-language prompts. This allows the system to support both default object categories and custom labels provided at runtime.

CUDA is automatically used when available, with CPU as a fallback.

Segment Anything Model

The Segment Anything Model (SAM) refines Grounding DINO's bounding boxes into precise object segmentation masks.

The sam_vit_h_4b8939.pth checkpoint is loaded using SamPredictor.

Each detected bounding box is passed to SAM to generate the corresponding object mask.

FastAPI Backend

The backend is built with FastAPI and exposes a /detect endpoint.

The endpoint accepts:

{
  "image_base64": "<base64_encoded_image>",
  "custom_labels": ["optional", "custom", "objects"]
}
Detection Pipeline
1. Image Preprocessing

The incoming image is:

Decoded from Base64
Converted to RGB
Resized to a maximum dimension of 1024 when necessary
Converted to OpenCV format for SAM
2. Prompt Generation

A default set of object categories is combined with optional custom labels provided in the request.

This enables the detector to identify common objects while supporting additional categories at runtime.

3. Object Detection

Grounding DINO processes the image and text prompt to generate:

Object labels
Confidence scores
Bounding boxes

Low-confidence detections are filtered using a configurable confidence threshold.

4. Object Segmentation

Each detected bounding box is passed to SAM.

SAM generates a precise binary segmentation mask representing the detected object's boundaries.

5. Polygon Generation

Segmentation masks are converted into polygons using OpenCV.

cv2.findContours extracts object boundaries, while cv2.approxPolyDP simplifies them to a maximum of 50 points.

Small or insignificant detections are filtered using a minimum bounding-box area threshold.

6. Structured Output

The API returns normalized detection results:

{
  "image_width": 1920,
  "image_height": 1080,
  "objects": [
    {
      "id": "obj_0",
      "label": "shirt",
      "confidence": 0.91,
      "box": {
        "x_min": 0.31,
        "y_min": 0.18,
        "x_max": 0.62,
        "y_max": 0.57
      },
      "mask_polygon": [
        [0.32, 0.19],
        [0.60, 0.20],
        [0.61, 0.55]
      ]
    }
  ]
}

All bounding boxes and polygon coordinates are normalized between 0 and 1, making them independent of image resolution and easy to render on the frontend.

Object Extraction

Detected objects can also be extracted as individual images.

The extract_and_save_objects function:

Reads each detected object's coordinates.
Converts normalized coordinates back to pixel coordinates.
Crops the object from the original image.
Saves it as an individual PNG file.
Uses the object's label and ID to generate the filename.

Example output:

output/
├── shirt_obj_0.png
├── pants_obj_1.png
├── shoes_obj_2.png
└── bag_obj_3.png

These extracted objects can be used for downstream applications such as visual search, product matching, image embeddings, recommendation systems, and similarity search.

Local Testing

The project includes a local testing workflow for validating the complete detection pipeline.

Users can upload an image and:

Run Grounding DINO object detection.
Generate segmentation masks with SAM.
Convert masks into polygon boundaries.
View the structured JSON output.
Visualize bounding boxes and polygons on the original image.
Extract detected objects as individual images.
Tech Stack
Technology	Purpose
Python	Core application
PyTorch	Model inference
Grounding DINO	Open-vocabulary object detection
Segment Anything Model	Object segmentation
OpenCV	Image processing and polygon extraction
Pillow	Image preprocessing
FastAPI	Backend API
Uvicorn	ASGI server
pyngrok	Public tunnel for local development
Use Cases

Unbox can serve as the visual understanding layer for:

Visual product search
Shoppable Pinterest pins
Outfit decomposition
Fashion discovery
Furniture and interior search
Product recommendations
Object-level image search
Image annotation tools
Dataset generation
Visual similarity systems
Vision

Most visual platforms treat images as a single piece of content.

Unbox treats every object inside an image as something users can independently discover and interact with.

Upload an image. Tap what interests you. Unbox the possibilities.
