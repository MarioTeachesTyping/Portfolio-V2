<h1 align="center"> Portfolio V2 </h1>

<h3 align="center"> It's cooler. </h3>

![Web Screenshot](./public/images/website.png "Website Screenshot")

## Features

- A 3D room you can drag around and zoom in on. If you leave it alone for a bit, it starts spinning by itself.
- The TV and monitor in the room play project videos.
- A jukebox with some of my favorite songs, album art included.
- The About page shows what I'm listening to right now, plus my top tracks and albums from Last.fm.
- My top 3 games as 3D boxes you can spin around.
- Projects page with badges for the hackathons we won and tech icons you can hover over.
- Works on mobile too.

## Instructions

```
pnpm install
pnpm run dev
```

## Architecture

Built with React, Vite, Tailwind, and Three.js (through React Three Fiber).

```
src
├── main.jsx        - Entry point
├── App.jsx         - Navbar and the 3D room
├── components/     - NavBar, ModelViewer, Jukebox, GameBox, Modal, etc.
├── pages/          - About, Experience, Projects, Music (opened as modals)
└── scripts/        - Last.fm and Spotify API calls

public
├── models/         - Room.glb, the room made in Blender
└── images, videos, music, fonts
```

## Timeline

```
Portfolio
├── v2.00       - New Portfolio Created
│   └── v2.01   - Loading...
├── v2.10       - Music Player
├── v2.20       - Top Tracks
│   └── v2.21   - LED Lighting
├── v2.30       - Screen Videos
├── v2.40       - Jukebox (Music Player Overhaul)
│   └── v2.41   - Project Badges
│   └── v2.42   - AFK Model Spin
│   └── v2.43   - Last Played & Top Albums
│   └── v2.44   - Record Player Music Page
└── v2.50       - Top Games

```

## Inspiration

[Sooah's Portfolio](https://www.sooahs-room-folio.com/)

[Rachel Wei's Portfolio](https://rachelqrwei.ca/)

[Rafael Niebles Portfolio](https://www.rnieb.dev/)

[Katherina Dayaon's Portfolio](https://katdayaon.art/)
