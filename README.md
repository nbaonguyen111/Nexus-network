# NEXUS UI Prototype 0.1.0

A front-end-only desktop-first prototype for the NEXUS collaborative workspace concept.

## What works in this prototype
- Workspace dashboard and cyberpunk-style network canvas
- Select nodes and edit node titles in the inspector
- Search/filter nodes
- Create a demo note node
- Create a local demo workspace and generate a display-only invite code
- Open invite/join flows
- Send local demo chat messages (chat UI is represented in the product direction; full chat panel is planned for the next iteration)
- View an illustrative activity log
- Responsive layout for smaller screens

## What is not implemented yet
- No real P2P/WebRTC connection or signaling
- No real multi-user synchronization
- No durable SQLite/local-file storage
- No real authentication, permissions, cryptographic audit log, or secure evidence chain of custody
- Invite codes and room membership are demo-only

## Run on Windows
Install Node.js LTS, then open PowerShell in this folder:

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

To test a production build:

```powershell
npm run build
npm run preview
```

## Next implementation stages
1. Complete canvas interactions (drag nodes, create edges, upload files, comments/chat tied to nodes)
2. Persist workspace state locally
3. Package with Tauri 2 for Windows
4. Implement room signaling and WebRTC peer connection
5. Add Yjs synchronization, conflict handling and append-only activity events
6. Test a room with 2 peers, then increase load toward 25+ participants
