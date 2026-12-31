# aeroOS Media Centre

A Windows 7 Media Center-inspired living-room entertainment system powered by aeroOS.

> **Early preview:** this repository currently contains the first frontend shell and navigation prototype. Media playback, library scanning, remote integration and emulator launching are not implemented yet.

## Vision

A comfortable, remote-first entertainment interface for a TV: blue glass surfaces, green focus highlights, cinematic transitions and large, readable navigation.

## Current prototype

- Cinematic startup splash
- Time-aware welcome message and clock
- Six-category home navigation: Movies, TV Shows, Music, Games, Pictures and Settings
- Keyboard navigation with arrow keys and Enter
- Responsive layout for 1080p and larger screens, plus smaller displays
- Reduced-motion accessibility support

## Run locally

No build tools or dependencies are required. Open `index.html` in a browser, or serve the folder with any static web server.

## Planned direction

- Kodi and/or Jellyfin media-library integration
- RetroArch and supported emulator launching
- Moonlight game streaming
- Controller and infrared remote navigation
- Linux kiosk boot experience
- Local media, music and photo browsing

The goal is to use established playback engines rather than reimplementing video and game playback inside the web interface.

## Project structure

```
index.html
assets/
  css/styles.css
  js/app.js
```

## License

License to be selected.