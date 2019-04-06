## Requirements
Twitch Chat Downloader requires [Python 3.7 or newer](https://www.python.org/downloads/) and a [Twitch Client ID](https://dev.twitch.tv/console/apps).

## Installation

```bash
pip install tcd
```

```bash
# If pip is not in your path
python3 -m pip install tcd
```

Non-Windows users should use `pip install --user tcd`
## Usage
```bash
tcd
tcd -v 1234567
tcd -v 1234567 --format irc
tcd -v 1234567 --format my_format --timezone America/New_York -o ~/Downloads
```

The video ID is found in the URL, for example `twitch.tv/videos/1234567`