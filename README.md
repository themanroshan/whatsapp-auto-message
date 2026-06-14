# Auto-message

A Python automation tool for WhatsApp Web using PyAutoGUI.

## Features

- Automated chat text extraction from WhatsApp Web
- Mouse position tracking for coordinate setup
- Drag-and-select functionality to copy chat history

## Requirements

```bash
pip install pyautogui pyperclip
```

## Usage

**Position Tracker** (`main.py`):
```bash
python main.py
```
Prints current mouse coordinates to help you identify chat element positions.

**Chat Copier** (`pgm.py`):
```bash
python pgm.py
```
Automatically selects and copies chat text from WhatsApp Web. Switch to your WhatsApp Web window within 3 seconds.

## Notes

- Coordinates are screen-specific and may need adjustment for your display
- Keep WhatsApp Web visible and in focus during execution
- Press Ctrl+C to stop the position tracker

## Safety

- `FAILSAFE` is enabled: move mouse to screen corner to abort
- `PAUSE` adds 0.3s delay between PyAutoGUI actions
