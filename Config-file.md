# tg.conf

Location: `~/.config/tg/tg.conf`

Example:

```ini
[DEFAULT]
# api_id and api_hash can be taken from telegram
api_id = [api_id]
api_hash = [api_hash]
# phone number
phone = [phone]
# encryption key for tdlib database
enc_key = [encryption key for db]
# if you have problems with invalid linking libraries, you can specify your own path to tdlib
library_path = /usr/local/Cellar/tdlib/1.6.0/lib/libtdjson.dylib
# accepts any executable and replaces variable like {title} with correct values
notify_cmd = /usr/local/bin/terminal-notifier -title "{title}" -subtitle "{subtitle}" -message "{msg}" -appIcon "{icon_path}" -sound default -execute 'kitty @ --to unix:/path/to/kitty/socket focus-tab --no-response -m title:tg'
```