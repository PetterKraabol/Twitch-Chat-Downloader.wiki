A neat Python script to download chat messages from past broadcasts.

`pip install tcd`

Twitch Chat Downloader provides [custom formatting](Custom-formats) that can be easily added by anyone to format Twitch messages and their output directory, without writing Python code. Special [formats](formats), such as subtitles, are available and configurable.

### Examples
```bash
tcd
```
```bash
tcd --video 123456789,234567891
```
```bash
tcd --format irc,json --channel sodapoppin,lirik
```
```bash
tcd -v 123456789 --format all --timezone America/New_York --output ~/Downloads/Twitch
```