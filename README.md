# Vũ Đại Ký Dị: Đêm Tàn Lò Gạch

A Vietnamese folk-noir horror vertical slice built with Unity 6, playable in the browser (WebGL).

## Synopsis

*Vũ Đại village, the full-moon night of the twelfth lunar month, 1940.* The Nam Cao world (Chí Phèo, Lão Hạc, Sống Mòn) collides with northern Vietnamese folk horror.

You play **Thầy đồ Thứ**, a poor scholar who scrapes by writing petitions for hire. Bá Kiến, the village's frightened strongman, hires him to find out who has laid a curse on him before the third night watch. Thứ searches the old brick kiln, the banyan-tree shrine and Lão Hạc's hut, and turns up a silver bangle engraved *"Thị Mây – 1915"* and a torn land deed. The deed carries his own handwriting, from three years ago. Every note he writes in his journal can tell the truth or bend it. The truth costs him safety; the lie costs him his sanity. And before dawn, Chí Phèo is coming for his father with a knife.

*Genre: period detective / northern folk-noir / psychological survival.*

## Controls

| Input | Action |
|---|---|
| `W` `A` `S` `D` | Move |
| Mouse | Look around |
| `E` | Interact / pick up |
| `1`–`4` | Select dialogue choice |
| `J` | Open journal |
| `I` / `Tab` | Satchel: objectives, items, notes |
| `Space` / `Enter` | Next line of dialogue |
| `Esc` | Pause / release cursor |

**The fight with Chí Phèo:** `W` `A` `S` `D` move · left click punch · hold right click block · `Space` dodge · `Q` special.

Click the game canvas first so it captures keyboard and mouse. The ⛶ button in the bottom-right corner toggles fullscreen.

## Running locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` straight from disk (`file://`) won't work; browsers block WebGL builds loaded that way.

## Deploying to Render (Static Site)

The build is compressed with **Gzip plus decompression fallback** (`*.unityweb` files), so the Unity loader decompresses everything in JavaScript. Render doesn't need any custom `Content-Encoding` headers.

**Option A: Blueprint**
1. Push this repo to GitHub.
2. In Render: **New ▸ Blueprint**, then pick this repository. Render reads `render.yaml`, which sets up a static site with `staticPublishPath: .`, no build command, and the cache headers.

**Option B: Manual**
1. In Render: **New ▸ Static Site**, then pick this repository.
2. Leave **Build Command** empty and set **Publish Directory** to `.`.
3. Deploy.

Every file in this repo is under GitHub's 100 MB file limit. Raw `.glb` sources and Unity's `Library/` aren't included.
