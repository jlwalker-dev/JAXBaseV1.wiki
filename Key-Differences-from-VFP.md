### 5. Key Differences from VFP
```markdown
# Key Differences from Real Visual FoxPro

| Feature                  | Real VFP     | This Emulator               | Notes |
|--------------------------|--------------|-----------------------------|-------|
| READ EVENTS              | Native       | 100% faithful               | Nesting works |
| F1–F12 inside textboxes  | Works        | Works (after heroic hacks)  | See Advanced Topics |
| Global hotkeys           | BINDEVENT()  | Low-level hook + IMessageFilter | F12, PrintScreen, etc. |
| Modal forms              | True modal   | Simulated with event loop   | Identical behavior |
| COM/ActiveX              | Full         | Limited (only common ones)  | Expanding |
| 64-bit                   | No           | Yes                         | Finally! |