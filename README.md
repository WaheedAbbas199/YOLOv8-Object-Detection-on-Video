YOLOv8 Object Detection on Video

This project performs Object Detection on a video using the YOLOv8 Nano (yolov8n.pt) model from Ultralytics. The script loads a video, processes each frame, detects objects, draws bounding boxes, labels them, and saves the output as a processed video.

🚀 Features

YOLOv8-based real-time object detection

Detects multiple classes such as people, cars, animals, etc.

Draws bounding boxes and confidence scores on each frame

Saves output video with detections

Works on any custom input video

📂 Project Structure
│-- main.py
│-- pind.mp4
│-- requirements.txt
│-- README.md
│-- output_detected.avi (Generated after running script)
🔧 Installation
1. Clone the repository
git clone https://github.com/your-username/yolo-video-detection.git
cd yolo-video-detection
2. Install dependencies
pip install -r requirements.txt
3. Download YOLO Model (Auto-downloads on first run)

YOLOv8 model yolov8n.pt will automatically download when executed.

▶️ How to Run

Place your input video (example: pind.mp4) in the project folder.

Then run the script:

python main.py

After successful execution, an output video will be created:

output_detected.avi
🧠 Code Overview (main.py)

Loads YOLOv8 model

Opens input video using OpenCV

Performs detection on each frame

Draws bounding boxes + labels

Writes processed frames to output video

📌 Requirements

Python 3.8+

Ultralytics YOLO

OpenCV

(Already added in requirements.txt)

📸 Example Output

The model detects objects such as:

Person

Car

Dog

Bicycle

Truck

Many more depending on YOLOv8 model

🙌 Author

Waheed Abbas
Data Scientist & Machine Learning Engineer

📄 License

This project is free to use for learning and portfolio purposes.
