## Requirements
Twitch Chat Downloader requires [Python 3.7 or newer](https://www.python.org/downloads/) and a [Twitch Client ID](https://glass.twitch.tv/console/apps).

## Installation

```bash
pip install tcd
```

```bash
# Alternative
python3 -m pip install tcd
```

## Usage
```bash
python app.py --help
python app.py
python app.py -v 1234567
python app.py -v 1234567 --format irc
python app.py -v 1234567 --format my_format --timezone America/New_York -o ~/Downloads
```

The video ID is found in the URL, for example `twitch.tv/videos/1234567`