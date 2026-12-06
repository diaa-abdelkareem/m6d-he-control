# 2. Head landmarks to a cursor on screen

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
