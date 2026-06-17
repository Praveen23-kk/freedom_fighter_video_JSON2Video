# Indian Freedom Fighter AI Video

This project generates a roughly 10-second narrated video introducing **Bhagat Singh** using the [JSON2Video](https://json2video.com) API as the rendering engine.

## API Used

- JSON2Video v2 Movie API
- Render endpoint: `POST https://api.json2video.com/v2/movies`
- Status endpoint: `GET https://api.json2video.com/v2/movies?project=...`
- Authentication: `x-api-key` header
- Visuals: JSON2Video AI image element with `prompt` and `model`
- Narration: JSON2Video `voice` element using Azure TTS

## Where To Put The API Key

Open `generate_freedom_fighter_video.py` and replace:

```python
JSON2VIDEO_API_KEY = "PASTE_YOUR_JSON2VIDEO_API_KEY_HERE"
```

You can also avoid editing the file and run with an environment variable:

```powershell
$env:JSON2VIDEO_API_KEY = "your_api_key_here"
```

## How To Run

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python generate_freedom_fighter_video.py
```

The script saves:

- `output/movie_payload.json` for reviewing the exact JSON2Video movie payload
- `output/bhagat_singh_intro.mp4` as the final rendered video

## Swapping The Freedom Fighter

Edit only the `FREEDOM_FIGHTER_CONFIG` section in `generate_freedom_fighter_video.py`.
Change the `name`, `title`, narration beats, and image prompts. The API workflow will remain the same.
