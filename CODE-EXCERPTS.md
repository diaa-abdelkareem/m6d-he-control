# Code excerpts

Six annotated pieces from the project, chosen to show how the system is put together rather than to make it runnable. Together they are about 220 lines out of roughly 1,460 in the full source, which stays with the team.

---

## 1. Startup and the two-process split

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

---

## 2. Head landmarks to a cursor on screen

**Why this part.** This is the actual control maths. Four face landmarks give a right axis and an up axis, their cross product gives the direction the face is pointing, and yaw and pitch come out of that vector. The angles are then mapped onto the monitor, with a small range (20 degrees of yaw, 10 of pitch) so a comfortable head movement covers the whole screen.

```python
    def _process_landmarks(self, landmarks, w, h):
        # Vectors
        left = self._landmark_to_np(landmarks[234], w, h)
        right = self._landmark_to_np(landmarks[454], w, h)
        top = self._landmark_to_np(landmarks[10], w, h)
        bottom = self._landmark_to_np(landmarks[152], w, h)

    def _process_landmarks(self, landmarks, w, h):
        # Vectors
        left = self._landmark_to_np(landmarks[234], w, h)
        right = self._landmark_to_np(landmarks[454], w, h)
        top = self._landmark_to_np(landmarks[10], w, h)
        bottom = self._landmark_to_np(landmarks[152], w, h)

        # Directional Axes
        right_axis = (right - left)
        right_axis /= np.linalg.norm(right_axis)
        up_axis = (top - bottom)
        up_axis /= np.linalg.norm(up_axis)
        forward = -np.cross(right_axis, up_axis)
        forward /= np.linalg.norm(forward)

        # Smoothing
        now = time.time()
        if self.filter_v[0] is None:
            self.filter_v = [OneEuroFilter(now, forward[i], beta=self.current_beta) for i in range(3)]
        
        sf = np.array([self.filter_v[i](now, forward[i]) for i in range(3)])
        sf /= np.linalg.norm(sf)

        # Euler Angles
        ref = np.array([0, 0, -1])
        yaw_rad = math.acos(np.clip(np.dot(ref, [sf[0], 0, sf[2]] / np.linalg.norm([sf[0], 0, sf[2]])), -1, 1))
        if sf[0] < 0: yaw_rad = -yaw_rad
        pitch_rad = math.acos(np.clip(np.dot(ref, [0, sf[1], sf[2]] / np.linalg.norm([0, sf[1], sf[2]])), -1, 1))
        if sf[1] > 0: pitch_rad = -pitch_rad

        self.raw_yaw_deg, self.raw_pitch_deg = np.degrees(yaw_rad), np.degrees(pitch_rad)
        
        # Norm logic
        y, p = self.raw_yaw_deg, self.raw_pitch_deg
        final_y = abs(y) if y < 0 else (360 - y if y < 180 else y)
        final_p = 360 + p if p < 0 else p
        
        self.raw_yaw_deg, self.raw_pitch_deg = final_y, final_p

        # Screen Mapping
        y_range, p_range = 20, 10
        sy = self.raw_yaw_deg + self.calibration_offset_yaw
        sp = self.raw_pitch_deg + self.calibration_offset_pitch

        sx = int(((sy - (180 - y_range)) / (2 * y_range)) * self.monitor_w)
        sy_scr = int(((180 + p_range - sp) / (2 * p_range)) * self.monitor_h)

        # Clamping & Advanced Magnetism
        tx, ty = np.clip(sx, 10, self.monitor_w-10), np.clip(sy_scr, 10, self.monitor_h-10)
```

**What it shows**

- Orientation from a camera, without any calibration rig: only four stable landmarks are needed.
- Filtering happens on the direction vector, not on the angles, so the smoothing has no wrap-around problem at the edges.
- Two calibration offsets shift the neutral position, so a user whose head rests at an angle still gets a centred cursor.
- The screen mapping uses a deliberately small range, 20 degrees of yaw and 10 of pitch, so a comfortable head movement covers the whole monitor.
- After this excerpt the code snaps the target toward nearby buttons, harder the closer it gets.

---

## 3. Why the cursor does not shake

**Why this part.** Raw head angles jitter. A fixed low-pass filter fixes the jitter and makes the cursor feel slow. The One Euro filter changes its cutoff with the speed of the signal: heavy smoothing when the head is still, light smoothing when it moves. This is the whole filter.

```python
    """
    One Euro Filter implementation for 1D signal smoothing.
    Specifically designed for real-time tracking signals.
    """
    def __init__(self, t0, x0, dx0=0.0, min_cutoff=0.1, beta=0.05, d_cutoff=1.0):
        self.min_cutoff = min_cutoff
        self.beta = beta
        self.d_cutoff = d_cutoff
        self.x_prev = x0
        self.dx_prev = dx0
        self.t_prev = t0

    def update_beta(self, new_beta):
        self.beta = new_beta

    def _smoothing_factor(self, t_e, cutoff):
        r = 2 * math.pi * cutoff * t_e
        return r / (r + 1)

    def _exponential_smoothing(self, a, x, x_prev):
        return a * x + (1 - a) * x_prev

    def __call__(self, t, x):
        t_e = t - self.t_prev
        t_e = max(t_e, 0.0001)

        # Filter the derivative
        a_d = self._smoothing_factor(t_e, self.d_cutoff)
        dx = (x - self.x_prev) / t_e
        dx_hat = self._exponential_smoothing(a_d, dx, self.dx_prev)

        # Filter the signal
        cutoff = self.min_cutoff + self.beta * abs(dx_hat)
        a = self._smoothing_factor(t_e, cutoff)
        x_hat = self._exponential_smoothing(a, x, self.x_prev)

        self.x_prev = x_hat
```

**What it shows**

- Two exponential smoothing passes: one on the derivative, one on the signal.
- The cutoff rises with the estimated speed, which is the entire idea of the filter.
- `beta` is exposed at runtime (`update_beta`), so the settings menu can change cursor feel without a restart.

*Source: the standard One Euro filter formulation by Casiez, Roussel and Vogel.*

---

## 4. Offline voice commands

**Why this part.** The chair must work with no network, so recognition is local, and the recogniser is fed a 0.1 s block of audio at a time to keep latency down. Matching is a longest-first substring search against a small vocabulary, which is enough for a fixed command set and far more predictable than free-form speech.

```python
    def run(self):
        if not self.running or not self.rec: return
        
        try:
            # Latency reduction: blocksize 1600 = 0.1s buffer
            with sd.RawInputStream(samplerate=16000, blocksize=1600, dtype='int16',
                                  channels=1, callback=self.audio_callback):
    def run(self):
        if not self.running or not self.rec: return
        
        try:
            # Latency reduction: blocksize 1600 = 0.1s buffer
            with sd.RawInputStream(samplerate=16000, blocksize=1600, dtype='int16',
                                  channels=1, callback=self.audio_callback):
                while self.running:
                    data = self.q.get()
                    if self.rec.AcceptWaveform(data):
                        result = json.loads(self.rec.Result())
                        text = result.get("text", "").upper()
                        if text:
                            print(f"DEBUG: Speech Detected -> {text}")
                            self._process_text(text)
        except Exception as e:
            print(f"Voice thread crash: {e}")
            self.status = "ERROR"

    def _process_text(self, text):
        if not self.mapping: return
        
        sorted_kws = sorted(self.mapping.keys(), key=len, reverse=True)
        for kw in sorted_kws:
            if kw in text:
                print(f"VOICE COMMAND: {kw} -> {self.mapping[kw]}")
                self.callback(self.mapping[kw])
                break
```

**What it shows**

- Offline recognition on a background thread, so the interface never blocks on audio.
- Blocks of 1600 samples at 16 kHz, chosen for latency.
- Commands are sorted by length before matching, so a longer phrase wins over a shorter one it contains.
- The vocabulary itself is data (`voice_commands.json`), so commands can be added without editing code.

---

## 5. The safety interlock

**Why this part.** This is the piece that makes two inputs safe. Either one may be switched off, but never both, and switching head control off parks the cursor at the top of the screen and clears any button that was being hovered, so nothing stays half-pressed.

```python
    def toggle_voice(self):
        # Mutual Exclusion Safety: Can't disable both
        if self.voice_enabled and not self.head_enabled:
            self.show_notification("SAFETY: Voice required while Head is OFF", color="#ff4444")
            return

        self.voice_enabled = not self.voice_enabled
        # self.tracker.voice_controller.enabled = True # Always True now
        self.save_settings()
        self.setup_layers()
        self.render_layer()
        print(f"VOICE CONTROL: {'ENABLED' if self.voice_enabled else 'DISABLED'}")

    def toggle_head(self):
        # Mutual Exclusion Safety: Can't disable both
        if self.head_enabled and not self.voice_enabled:
            self.show_notification("SAFETY: Head required while Voice is OFF", color="#ff4444")
            return

        self.head_enabled = not self.head_enabled
        self.tracker.mouse_control_enabled = self.head_enabled
        
        # When disabling, move mouse to a safe neutral position (Top center edge)
        if not self.head_enabled:
            W = self.root.winfo_screenwidth()
            pyautogui.moveTo(W // 2, 5, _pause=False)
            if self.active_button:
                self.active_button.set_hover(False)
                self.active_button.set_active(False)
                self.active_button = None
                self.progress_step = 0

        self.save_settings()
        self.setup_layers()
        self.render_layer()
        print(f"HEAD TRACKING: {'ENABLED' if self.head_enabled else 'DISABLED'}")
```

**What it shows**

- A mutual exclusion rule checked before the toggle, with a visible message instead of a silent refusal.
- State changes are written back to settings and the interface is redrawn, so the screen never disagrees with the machine.
- Switching head control off moves the cursor to a neutral position at the top edge, which also releases the active button.
- A voice command takes priority over head hover for 1.8 s (`on_voice_command_trigger`), so a spoken stop is never overridden by a cursor already resting on a button.

---

## 6. The road camera as its own process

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
