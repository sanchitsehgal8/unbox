# unbox
The Feature
Upload any image, whether it is a Pinterest pin, outfit photo, product shot, room photo, or anything else, and the app automatically detects individual objects within it. Each detected item, such as a shirt, pants, shoes, bag, chair, or lamp, gets a precise clickable boundary around it. Users can select one or multiple objects, see their labels, and interact with only the parts they are interested in.
The Use Case
The core experience is simple: tap what interests you. Instead of looking at an outfit and manually searching for every item, users can click the shoes to identify or shop them, then click the jacket and do the same. This removes the gap between discovering something in an image and taking action, whether that means shopping, saving, sharing, or finding more information about it.
The same experience works beyond fashion. In a room photo, users can select a lamp or sofa. In a street photo, they can isolate a car. In a food photo, they can identify individual dishes. Since the model works across different types of images without relying on a fixed category list, the potential use cases extend to almost any visual content users upload.

 Process Breakdown

Environment Setup and Model Initialization: The process begins by installing dependencies such as FastAPI, Uvicorn, pyngrok, supervision, OpenCV, and Segment Anything. Two primary models are then initialized:

Grounding DINO: IDEA-Research/grounding-dino-tiny is loaded using the Transformers library. It performs open-vocabulary object detection based on natural language prompts and runs on CUDA when available, otherwise CPU.

Segment Anything Model (SAM): The sam_vit_h_4b8939.pth checkpoint is loaded into a SamPredictor. SAM uses bounding boxes from Grounding DINO to generate precise segmentation masks.

FastAPI Backend: A FastAPI application exposes a /detect endpoint that accepts a base64-encoded image and optional custom labels. The backend performs the following steps:

Image Preprocessing: The image is decoded, converted to PIL format, optionally resized to a maximum dimension of 1024, and converted to OpenCV format for SAM.

Text Prompt Generation: A default prompt containing apparel and accessory categories is combined with any custom labels provided by the user.

Grounding DINO Inference: The image and text prompt are processed to generate bounding boxes, confidence scores with a threshold of 0.35, and object labels.

SAM Segmentation and Polygon Simplification: Each detected bounding box is passed to SAM to generate a segmentation mask. Masks are converted into simplified polygons using OpenCV, limited to 50 points. Very small detections are removed using a minimum box area filter.

Structured Output: Results are returned as JSON containing image dimensions and detected objects. Each object includes its label, confidence score, normalized bounding box coordinates, and normalized mask polygon.

Local Testing: A testing block allows users to upload images and run them through the same Grounding DINO and SAM pipeline. Results are returned as JSON and visualized with bounding boxes and mask polygons over the original image.

Object Extraction and Saving: The extract_and_save_objects function crops each detected object from the original image using its bounding box and saves it as a separate PNG file using the object's label and ID.

This pipeline provides a flexible framework for detecting, segmenting, visualizing, and extracting individual objects from images for API-based or batch processing workflows.
