To update, simply run command below from your `Twitch-Chat-Downloader` directory.

```bash
git pull && pip install --upgrade -r requirements.txt && python app.py --update
```

### Settings versioning
Twitch Chat Downloader depends on `settings.json` to be up to date with correct structure. Thus, a version number is added to the settings JSON data and checked against `settings.example.json`, which is always assumed to be up to date.

If your settings file happens to be outdated, you will be prompted for an update. The program asks to overwrite your current `settings.json` with the new `settings.example.json`. Your Twitch client ID and custom formats will be transferred and your old settings will be backed up.