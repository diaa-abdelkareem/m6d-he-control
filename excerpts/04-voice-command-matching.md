# 4. Offline voice commands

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
