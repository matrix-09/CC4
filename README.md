# Song Language Converter with Translation & Dubbing

This project converts a song from one language to another by:
1. Separating the vocals and instrumental.
2. Translating the lyrics into a target language.
3. Generating dubbed vocals using Murf.AI.
4. Synchronizing the translated vocals with the original instrumental.
5. Merging them to create a new translated song.

---

## Features
- **Language Translation:** Supports multiple languages for lyrics translation.
- **Murf.AI Integration:** Uses Murf.AI for voice dubbing with natural voices.
- **Lyrics Syncing:**
  - Supports `.lrc` (timed lyrics) for precise synchronization.
  - Falls back to approximate sync if only plain text lyrics are available.
- **Time-Stretching:** Adjusts dubbed vocals to match original tempo.
- **Output:** Final song with dubbed vocals synced to instrumental.

---

## Workflow

### Input
- `song.mp3` (original song)
- `lyrics.txt` or `lyrics.lrc` (original lyrics, plain or timestamped)

### Processing
1. **Separate Vocals & Instrumental**
   - Uses tools like [Spleeter](https://github.com/deezer/spleeter) or [Demucs](https://github.com/facebookresearch/demucs).

2. **Translate Lyrics**
   - Translate using Google Translate API or DeepL API.
   - Maintain original timestamps if using `.lrc`.

3. **Generate Dubbed Vocals**
   - Send translated lyrics line-by-line to Murf.AI.
   - Murf generates voice for each line.

4. **Synchronize Vocals**
   - If `.lrc` is available → exact sync.
   - Else → distribute evenly based on song duration.
   - Optional: Use `librosa` or `pydub` for time-stretching.

5. **Merge Audio**
   - Overlay dubbed vocals on instrumental.
   - Export as `translated_song.mp3`.

### Output
- Final translated and dubbed song (e.g., `translated_song.mp3`).

---

## Folder Structure
```
  song-language-converter/
  │
  ├── input/
  │ ├── song.mp3
  │ ├── lyrics.txt or lyrics.lrc
  │
  ├── output/
  │ ├── translated_song.mp3
  │
  ├── scripts/
  │ ├── separate_audio.py
  │ ├── translate_lyrics.py
  │ ├── generate_vocals.py
  │ ├── sync_and_merge.py
  │
  └── README.md
```


---

## Setup & Installation

### Prerequisites
- Python 3.8+
- [Murf.AI API Key](https://murf.ai)
- [Spleeter](https://github.com/deezer/spleeter) or [Demucs](https://github.com/facebookresearch/demucs)
- Libraries: `pydub`, `librosa`, `requests`, `ffmpeg`

### Install Dependencies
```bash
pip install spleeter librosa pydub requests ffmpeg-python
```

### Usage

1. Add Your Input Files

-Place the original song and lyrics file inside the input/ folder.

2. Run the Workflow
python scripts/main.py --song input/song.mp3 --lyrics input/lyrics.lrc --lang hi


Where:

--song: Path to the original song.

--lyrics: Path to lyrics file (.txt or .lrc).

--lang: Target language code (e.g., hi for Hindi, es for Spanish).

3. Output

The final translated and dubbed song will be saved in output/translated_song.mp3.

Supported Languages

Depends on:

Translation API (Google Translate, DeepL, etc.)

Murf.AI language and voice availability.

