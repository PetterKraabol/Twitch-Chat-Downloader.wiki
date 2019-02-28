## Requirements
Twitch Chat Downloader requires [Python 3.7 or newer](https://www.python.org/downloads/) and a [Twitch Client ID](https://glass.twitch.tv/console/apps).

## Installation

To install Twitch Chat Downloader, run the following commands in your console.
```bash
git clone https://github.com/PetterKraabol/Twitch-Chat-Downloader.git && cd Twitch-Chat-Downloader
```

Install requirements using pip
```bash
pip install --user -r requirements.txt
```

Alternatively, install requirements in a virtual environment using [Pipenv](https://github.com/pypa/pipenv)
```
pipenv install
```

Create config file with `--init`
```bash
python app.py --init
```

* If you have Python 2 and 3 installed, you may need to use `python3` instead of `python`.
* If you don't have git, download it form [here](https://git-scm.com).

## Usage
```bash
python app.py --help
python app.py
python app.py -v 1234567
python app.py -v 1234567 --format irc
python app.py -v 1234567 --format my_format --timezone America/New_York -o ~/Downloads --quiet
```

The video ID is found in the URL, for example `twitch.tv/videos/1234567`