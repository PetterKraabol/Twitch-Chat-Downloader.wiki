Adding custom formats is easily done in `settings.json` by creating a unique format name within `formats`. Twitch Chat Downloader comes with the custom format `default`.

## Example
Let's say we want to create a new custom format called "kappa". We want to make everyone say Kappa instead of their actual message and save it all to a unique file, categorized by channel names.

We also want absolute timestamps, showing date, time and milliseconds with two digit precision.

```JSON
"kappa": {
  "comments": {
    "format": "{timestamp[absolute]} {commenter[display_name]} Kappa",
    "timestamp": {
        "absolute": "%x %X.%f"
    },
    "millisecond_precision": 2
  },
  "output": {
    "format": "{channel[display_name]}/{_id}.txt",
  }
}
```

We run the Twitch Chat Downloader

`python app.py -v 211243935 --format kappa -output ~/Desktop/Twitch`

```bash
# ~/Desktop/Twitch/Sodapoppin/211243935.txt

12/21/17 00:17:54.67 the_monkaS_grill Kappa
12/21/17 00:17:54.73 プッチパパ Kappa
12/21/17 00:18:01.69 Greeen___ Kappa
12/24/17 23:33:10.65 keshiny Kappa
12/21/17 00:18:02.03 Catbuttholes Kappa
```

*Notice how keshiny's comment was posted days after the other's. They have left this message while watching the VOD. Read more about this feature [here](https://blog.twitch.tv/chat-on-videos-feature-expanding-to-all-videos-9d71167d8b52).*


## Variables
`{commenter[display_name]}` is a formatting syntax, interpreted by Python. Twitch Chat Downloader converts JSON responses form the Twitch API into a Python dictionary. Any value in this dictionary can be referred to using this formatting syntax. JSON response examples are shown in [docs/examples](https://github.com/PetterKraabol/Twitch-Chat-Downloader/tree/master/docs/examples).

Comments are formatted based on the Twitch API response for comments, whereas output directory and filename is based on the response for the video.

### Custom variables
* `{timestamp[absolute]}` Date and time for when the comment or video was created.
* `{timestamp[relative]}` The time the comment was posted, relative to the beginning of the video.*
* `{commenter[irc_badge]}` IRC-like [badges](https://github.com/PetterKraabol/Twitch-Chat-Downloader/wiki/Formats#irc) for subscribers, moderators, staff, etc.*

**Not available for output formatting*

#### Notes
* Absolute timestamps use Python's datetime formatting. See [this table](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior) for formatting codes.
* Relative timestamps cannot be formatted, yet.
* Convert timestamps to other timezones with `--timezone`. [List of timezones](https://stackoverflow.com/questions/13866926/python-pytz-list-of-timezones).