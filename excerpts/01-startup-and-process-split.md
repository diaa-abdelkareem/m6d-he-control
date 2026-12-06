# 1. Startup and the two-process split

**Why this part.** It is the whole shape of the program in thirty lines: read the settings, start the tracking engine, start the road camera as a *separate process*, then open the interface. The comment above the process launch is the reason the split exists.

```python
    # Load Config for Camera IDs
    base_dir = os.path.dirname(os.path.abspath(__file__))
    settings_path = os.path.join(base_dir, "settings.json")
    tracking_cam = 0
    road_cam_enabled = True
    if os.path.exists(settings_path):
        try:
            with open(settings_path, "r") as f:
                data = json.load(f)
                tracking_cam = data.get("tracking_cam_index", 0)
                # Check if road cam is disabled (false)
                road_cam_val = data.get("road_cam_index", 1)
                if road_cam_val is False:
                    road_cam_enabled = False
        except: pass

    # Initialize Engine
    print(f"App: Starting Tracking Engine with Settings Cam Index: {tracking_cam}")
    tracker = TrackingEngine(W, H, tracking_cam_index=tracking_cam)
    tracker.start()

    # for some reason the cam was so slow when launched in the same process with the UI
    # Launch Road Camera in separate process if enabled
    road_cam_proc = None
    if road_cam_enabled:
        print("Launching Road Camera (Separate Process)...")
        road_cam_proc = subprocess.Popen([sys.executable, os.path.join(base_dir, "RoadCam.py")])
    else:
        print("Road Camera Disabled (Matte Dark Mode)")
```

**What it shows**

- Settings live in a JSON file, so camera indices and behaviour can change without touching code.
- The tracking engine runs as a thread inside the UI process; the road camera does not, because a second `cv2.VideoCapture` in the same process starved the interface.
- Shutdown is deliberate: the `finally` block stops the thread and terminates the child process, so a crash does not leave a camera locked.
