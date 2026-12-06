# 5. The safety interlock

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
