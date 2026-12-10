# jackmorehart.com

Plain static site (no build step). Edit the HTML files directly.

- `index.html` – home (bio + game list)
- `games/` – grid of games
- `<game>/index.html` – one page per game (old Cargo URLs kept, e.g. /nimitz-1)
- `contact/` – contact info
- `style.css` – all styling
- `media/` – images/videos (GIFs and .movs were converted to .mp4)

Preview locally: `python3 -m http.server` then open http://localhost:8000
