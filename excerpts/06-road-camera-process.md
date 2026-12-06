# 6. The road camera as its own process

**Why this part.** The road view is a second camera at 320x240 and 15 fps. Running it in the main process made the interface stutter, so it runs as a child process at low priority, and the HUD can restart it without restarting the chair software.

```python
def run_road_cam():
    set_low_priority()
    if platform.system() == "Windows":
        # Global suppression in this process
        ctypes.windll.user32.ShowCursor(False)
    # Load Config for Camera ID
    base_dir = os.path.dirname(os.path.abspath(__file__))
    settings_path = os.path.join(base_dir, "settings.json")
    road_cam = 1
    if os.path.exists(settings_path):
        try:
            with open(settings_path, "r") as f:
                data = json.load(f)
                road_cam = data.get("road_cam_index", 1)
        except Exception as e:
            print(f"Warning: Failed to load settings.json in RoadCam.py ({e}). Using default camera {road_cam}.")

    print(f"RoadCam Process: Opening Camera {road_cam}...")
    cap = cv2.VideoCapture(road_cam)

    # Resolution and FPS optimization
    cap.set(cv2.CAP_PROP_FRAME_WIDTH, 320)
    cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 240)
    cap.set(cv2.CAP_PROP_FPS, 15)
```

**What it shows**

- The process asks the OS for a lower priority before opening the camera, so the control loop always wins.
- The cursor is hidden for this process on Windows, so the road view is not drawn over by the mouse pointer.
- Resolution and frame rate are deliberately capped. The road view is for awareness, not for recording.
- Settings are re-read here rather than passed in, which is what lets the HUD restart this process on its own.
