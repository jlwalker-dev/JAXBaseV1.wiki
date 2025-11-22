# READ EVENTS & Global Hotkeys

Fully VFP-compatible:

- `READ EVENTS` → keeps process alive forever (even with zero forms visible)  
- `CLEAR EVENTS` → resumes next PRG line  
- Nested READ EVENTS (modal forms) fully supported  
- Global keyboard hook blocks/swallows F12, PrintScreen, Pause, Win keys system-wide  
- Shift / Ctrl / Alt detection with zero spam on modifier auto-repeat  
- F1 no longer opens Windows Help (IMessageFilter nuclear option)

See the Advanced Topics pages for the exact tricks that made this possible.