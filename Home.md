# Telegram CLI Client (DRAFT)

## 1.0 version

Should support telegram but implemented with abstraction in mind

Features:

- list chats
- show message history for chat
- load history (?), i mean older msgs 
- send/Edit/Delete(for everybody) message into chat
- open multimedia via external program
- create new chat
- list users (needed to create new chat)
- listen voice msgs
- view video msgs
- view video
- view photos
- receive msgs
- show number of unread msgs in chat window
- show users in current chat/channel/group
- basic searching
- emojies
- animojies (view in mpv but show in chat as text)
- support muted chats
- show if it is chat, channel or group
- record audio msgs
- emojies, animojie are supported, but could be disabled
- ability to send files, videos, audio, pics, emojies, stickers by text :)
- show read/unread msgs
- send typing, sending file, recording audio notification
- vi keybindings
- ncurses user interface

What we might not support for 1.0 version:

- secret chats
- full text search
- customizations (key bindings, editing name, changing password, email, etc)
- record video msgs
- new user registration


## Issues 

- how to record audio\video messages?
  I think we should support recording audio, cause this is what people might use on laptop, but as for me I haven't used video recording at all on laptop. We might leave it for next version.
- will we support interactions with bots? Maybe later
  What is the problem with it, what do you mean? I think we will have basic support as we'll have chats support.
- Should we share API_KEY and API_HASH with everybody? It is safe?
  We should definitely have ability to let users set their own keys.
  But how is iOS, android, desktop apps implementing this, are they hardcoding it?
- What storage should we use?
  Sqlite looks like a best choice, it's built in, it's standart, has good performance.
  It might not allow full text search, need to investigate it, but I think that's our choice.

## Interface

- TUI. Telegram desktop like UI. I can see all chat and unread messages on the e.g left side of the screen
- no mouse support

## Keybindings

Chats:

- j,k: move up/down
- l: open msgs of the chat
- /: search
- ?: help
- m: mute/unmute current chat
- d: delete chat

Msgs:
- j,k: move up down for each messages
- l: if video, pics or audio then open app specidfied in mailcap file
  for example:
  ```
  # Images
  image/png; icat %s && read
  ```
- e: edit current msg
- d: delete msg for everybody
- i: insert mode, you can type message
- s: attach and send pic, video or file
- /: search
- ?: help
- r: record audio msg
- i: shows info about chat/group/channel and list of users
- ]: next chat
- [: prev chat
- 1..9: goto chat number 1..9 (?)


## Tools

- tdlib for Telegram API
- ncurses for user interface
- python +3.5, distribute via PIP
- optional docker distribution (easier to debug, test, develop)

## Links

Useful links for developers:

- tdlib python wrapper: https://github.com/alexander-akhmetov/python-telegram
- tdlib official repo: https://github.com/tdlib/td/tree/master/example#python
- Build tdlib instructions: https://tdlib.github.io/td/build.html?language=Python

