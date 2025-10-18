# 🎹 Piano Sequencer

A beautiful, interactive web-based piano sequencer built with vanilla JavaScript and the Web Audio API.

## Features

- **Visual Piano Keyboard**: Interactive 13-key piano keyboard (C4 to C5) with realistic styling
- **16-Step Sequencer**: Grid-based sequencer for creating musical patterns
- **Real-time Playback**: Play your sequences with adjustable tempo (60-180 BPM)
- **Web Audio Synthesis**: Pure sine wave synthesis for clean piano-like tones
- **Modern UI**: Gradient styling with smooth animations and responsive design
- **Visual Feedback**: Keys and grid cells light up during playback

## How to Use

1. **Open the Sequencer**: Simply open `index.html` in a modern web browser
2. **Add Notes**: Click on grid cells to add notes to your sequence
3. **Play**: Click the "Play" button to start playback
4. **Adjust Tempo**: Use the tempo slider to change the speed (BPM)
5. **Clear**: Click "Clear All" to reset the grid
6. **Try the Keyboard**: Click on the piano keys to hear individual notes

## Technical Details

- Built with vanilla JavaScript (no dependencies)
- Uses Web Audio API for sound synthesis
- Responsive grid layout with CSS Grid
- 16th note resolution
- One octave range (C4-C5)

## Browser Compatibility

Works in all modern browsers that support:
- Web Audio API
- ES6 JavaScript
- CSS Grid

Tested on Chrome, Firefox, Safari, and Edge.

## Getting Started

No build process or installation required! Just open `index.html` in your browser and start creating music.

```bash
# If you have a local server, you can serve it:
python3 -m http.server 8000
# Then open http://localhost:8000
```

Enjoy making music! 🎵
