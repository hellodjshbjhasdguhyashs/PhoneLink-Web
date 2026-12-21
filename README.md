# PhoneLink-Web

This public repository contains only the static browser interface for the PhoneLink school project.

## GitHub Pages

The site is deployed from the \`site/\` directory by the GitHub Actions workflow in \`.github/workflows/pages.yml\`.

Expected URL:

\`https://hellodjshbjhasdguhyashs.github.io/PhoneLink-Web/\`

## Architecture

GitHub Pages hosts the static website only. It cannot host the Node.js WebSocket signalling server or a TURN relay. The browser asks for a separately hosted, approved HTTPS connection-server address.

The Android app and browser must use the same signalling server URL and 8-character pairing code.

## Current limitations

- This is currently a browser viewer, not the full remote-control/file-transfer system.
- WebRTC currently uses STUN only. Some networks need a TURN relay for video to connect.
- The Node.js signalling server is kept in the private PhoneLink repository and must be hosted separately at an address permitted for the school project.
- A successful Pages deployment does not prove that the Chromebook can access the signalling host or establish a WebRTC media connection.
