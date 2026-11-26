# OpenCV | Workshop 1

Lessons and projects based on [Murtaza's Workshop - Robotics and AI](https://www.youtube.com/@murtazasworkshop/videos). Read [FIRST_READ.md](FIRST_READ.md) for sources, versions and recommendations.

## Lessons

| File | Topic |
| --- | --- |
| L01 – L03 | Read images, videos and webcam |
| L04 – L08 | Grayscale, blur, edges, dilation and erosion |
| L09 – L10 | Resizing and cropping |
| L11 – L13 | Creating images, drawing shapes and text |
| L14 – L15 | Perspective and warp perspective |
| L16 | Joining images (uses [joining_images.py](joining_images.py)) |
| L17 – L18 | Trackbars and color isolation |
| L19 | Shape detection |
| L20 | Face detection (Haar cascades) |
| L21 | Webcam color detection |
| L22 | Hand tracking (cvzone / mediapipe) |

## Projects

| File | Description |
| --- | --- |
| [P01_virtual_paint.py](P01_virtual_paint.py) | Virtual paint by tracking colors with the webcam |
| [P02_scan_doc.py](P02_scan_doc.py) | Document scanner |
| [P03_plate_detect.py](P03_plate_detect.py) | Number plate detection |
| [P04_smart_present.py](P04_smart_present.py) | Presentation controlled by hand gestures |
| [P05_hand_sign_detect/](P05_hand_sign_detect/) | Hand sign detection (dependencies in its `requirements.txt`). *Classification model never created — incomplete.* |

## Requirements

~~~bash
pip install opencv-python numpy cvzone mediapipe
~~~

`resources/` contains the images, videos and Haar cascade files. Scripts expect to be run from the repository root (see `path_helps.py`).
