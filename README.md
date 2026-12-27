# World Wire

Live world news in a small desktop app, with photos, short briefs and a section for every country.

World Wire is a single Python file. Double-click it and it opens in its own window. There is nothing to install besides Python, and no account or API key is needed.


## Features

- **World page:** news that spans several countries, concerns everyone, or is carried by at least three outlets
- **198 country sections:** each with its flag, its latest stories and a search box to find it
- **Region pages:** Middle East, Africa, Asia, Europe, Americas and Oceania
- **Live updates:** new stories slide in without a refresh, with an optional sound
- **Briefs:** one or two sentences from the publisher's own summary, with a link to the full article
- **Translation:** Arabic to English or English to Arabic, done on your computer by the browser
- **Merged coverage:** when several outlets run the same story, it appears once with links to the others
- **Light and dark:** follows your system setting

## Requirements

- Python 3.9 or newer
- Microsoft Edge or Google Chrome for the app window. Without either, World Wire opens in your default browser.
- Edge 148 or Chrome 138, or newer, if you want translation

## Getting started

1. Download `World Wire.pyw`.
2. Double-click it.

If double-clicking doesn't open it, run it from a terminal in the same folder:

```
python "World Wire.pyw"
```

On macOS and Linux, use `python3` instead of `python`.

On Windows, you can add a desktop icon from the settings button at the top right. Keep the file where it is afterwards, because the icon points to it.

Closing the window stops the app after about 20 seconds.

## The buttons

| Button | What it does |
| --- | --- |
| Pin | Keeps the window on top of others (Windows only) |
| Globe | Turns translation to English on or off |
| Bell | Plays a sound when a new story arrives |
| Settings | Language, source status and the desktop icon (icon on Windows only) |

The first time you use translation, the browser downloads a language model.

## How it works

1. The app checks each world source about once a minute, using its public RSS feed.
2. It finds the countries named in each headline or brief and files the story under them.
3. It decides whether the story belongs on the world page.
4. If a feed leaves out the photo or summary, the app looks for them on the article page, where the site's `robots.txt` allows it.
5. When you open a country, the app reads Bing's news feed for it, then checks again every 3 minutes while you stay there.

Everything runs on your computer at `localhost:8785`, using only Python's standard library.

## Settings

Open `World Wire.pyw` in a text editor. The settings are near the top.

| Setting | Default | Meaning |
| --- | --- | --- |
| `CHECK_EVERY` | 60 | Seconds between checks of each source. Please don't go below 30. |
| `COUNTRY_EVERY` | 180 | Seconds between checks of the open country |
| `KEEP_HOURS` | 72 | How long world stories are kept |
| `BRIEF_LENGTH` | 240 | Longest brief, in characters |

### Adding a source

Add a line to the `SOURCES` list:

```python
{"name": "Example News", "url": "https://example.com/rss.xml"},
```

Optional keys:

| Key | Use |
| --- | --- |
| `"country": "BH"` | Country to use when a story doesn't name one |
| `"regional": True` | For sources that mostly cover one part of the world |
| `"feed_only": True` | Reads the feed but never opens the site's article pages |
| `"every": 300` | Seconds between checks for this source |

## Privacy

World Wire has no accounts, tracking or server of its own. It connects directly to the news sites, their image servers and Bing, so they can see your IP address as they would in a browser. Translation runs on your computer.

## Known limits

- News appears about a minute after a source publishes it, so don't rely on this app for emergency alerts.
- Stories are sorted by the names they mention, so some land in the wrong country.
- Smaller countries may have few recent stories.
- Machine translation makes mistakes. Use "Show the original" to check anything important.
- Sources can change or block their feeds. The settings button shows which ones are working.

## Content and fair use

Headlines, summaries and photos belong to their publishers. This project is an RSS reader for personal, non-commercial use, and it links to the original articles. It is not affiliated with any of the sources. Check each source's terms, including Bing's, before using it in any other way.

## Credits

- Flags: [country-flag-icons](https://www.npmjs.com/package/country-flag-icons), MIT License
- Country data: [world-countries](https://www.npmjs.com/package/world-countries), Open Database License (ODbL)
- Typeface: [Readex Pro](https://github.com/ThomasJockin/readexpro), SIL Open Font License 1.1
- Built with help from Claude

