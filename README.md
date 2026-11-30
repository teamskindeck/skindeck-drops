# SkinDeck Drops

Community skins for [SkinDeck](https://discord.gg/UPsfZfYwf), the app that puts live skins behind your TradingView chart.

Everything in this repository shows up on the **Drops** page inside SkinDeck. New drops appear in the app within about 10 minutes, or straight away when you click the refresh button on the Drops page.

- **Free users** can try any drop for 30 seconds, 3 times a day per drop.
- **Pro users** can keep any drop.

## Get your skin into Drops

1. Join our Discord: **https://discord.gg/UPsfZfYwf**
2. Post your picture, video loop or setup in **#skin-requests**.
3. If it's picked, we add it here and credit you on the card ("Made by @yourname").

Only post things you made yourself or have the right to share.

**Tips for good skins:**

- Use 1920×1080 or larger.
- Darker images keep candles easy to read.
- Seamless video loops of 5–15 seconds look best.
- Pictures can be JPG, PNG, WebP or GIF. Videos can be MP4 or WebM.

---

## For maintainers: adding a drop

### Repository layout

```
drops.json        the list the app reads
thumbs/           card thumbnails (about 480×270 JPG, under 300 KB)
files/            pictures
Releases › files  videos (anything over 100 MB must go here)
```

### Steps

1. **Thumbnail:** upload it to `thumbs/`.
2. **The file:**
   - Pictures go in `files/`.
   - Videos go on the `files` release. Open **Releases**, click **Edit** on `files`, drag the video in, and click **Update release**.
3. **The list:** edit `drops.json`, add the new entry at the **top** of the `drops` list, and commit.

### Entry format

```json
{
  "id": "rain-valley",
  "type": "video",
  "name": "Rain valley",
  "by": "tradergirl",
  "added": "2026-12-05",
  "thumb": "https://raw.githubusercontent.com/teamskindeck/skindeck-drops/main/thumbs/rain-valley.jpg",
  "url": "https://github.com/teamskindeck/skindeck-drops/releases/download/files/rain-valley.mp4",
  "candles": { "up": "#5ae2c0", "down": "#e94435" }
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Unique. Lowercase letters, numbers and dashes. Never change it after publishing. |
| `type` | yes | `image`, `video` or `setup`. |
| `name` | yes | Shown on the card (max 40 characters). |
| `by` | no | Creator's Discord name without `@`. Empty shows "SkinDeck". |
| `added` | no | `YYYY-MM-DD`. Shows the **New** badge for 14 days. |
| `thumb` | no | Thumbnail link from this repository. Setups use their scene as the picture if left out. |
| `url` | image and video | Link to the file in this repository or its releases. |
| `candles` | no | `{ "up": "#rrggbb", "down": "#rrggbb" }`. |
| `setup` | setup only | `scene` (required), plus optional `dim`, `blur`, `vividness`, `opacity`, `glow`, `speed` and `sparks` (true/false). |

**Setup example** (no file needed):

```json
{
  "id": "neon-scalper",
  "type": "setup",
  "name": "Neon scalper",
  "by": "nas_king",
  "added": "2026-12-05",
  "setup": { "scene": "cyberpunk", "glow": 70, "sparks": true },
  "candles": { "up": "#00f0ff", "down": "#ff2bd6" }
}
```

Scene names are SkinDeck's skin ids, for example `cyberpunk`, `aurora`, `golddust`, `lighttrails`, `starchart` and `moonrise`.

### Links

- **File in this repository:** open the file on GitHub, click **Raw**, and copy the address. It starts with `https://raw.githubusercontent.com/teamskindeck/skindeck-drops/main/`.
- **Video on the release:** `https://github.com/teamskindeck/skindeck-drops/releases/download/files/FILE.mp4`

### Rules the app checks

- Links must point to `teamskindeck/skindeck-drops`. Anything else is ignored.
- Pictures must be JPG, PNG, WebP or GIF, and videos must be MP4 or WebM. Each file can be up to 200 MB.
- Entries with a wrong `type`, a missing `url` or a setup without `scene` are skipped.
- `drops.json` must be valid JSON. One missing comma hides the whole list, so check it at [jsonlint.com](https://jsonlint.com) before committing.

Only code-free files are used: the list, pictures and videos. Nothing in this repository runs on users' computers.
