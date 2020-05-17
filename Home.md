# Telegram terminal client

Should support telegram but implemented with abstraction in mind for other messengers.

## Features planned for 1.0 version

- [X] list chats
- [X] show message history for chat, load history (i mean older msgs)
- [ ] send/Edit/Delete(for everybody) message into chat
- [X] open multimedia via external program
- [ ] create new chat
- [ ] list users (needed to create new chat)
- [X] listen voice msgs
- [X] view video msgs
- [X] view video
- [X] view photos
- [X] receive msgs
- [X] show number of unread msgs in chat window
- [ ] show users in current chat/channel/group
- [ ] basic searching
- [X] emojies
- [ ] animojies (view in mpv but show in chat as text)
- [x] support muted chats
- [x] support pinned chats
- [ ] show if it is chat, channel or group
- [x] record audio msgs
- [X] ability to send files, videos, audio, pics, emojies, stickers by text :)
- [X] show read/unread msgs
- [ ] send typing, sending file, recording audio notification
- [X] vi keybindings

Features planned for future versions:

- secret chats
- full text search
- customizations (key bindings, editing name, changing password, email, etc)
- record video msgs
- new user registration

## Issues 

- will we support interactions with bots? Maybe later
  What is the problem with it, what do you mean? I think we will have basic support as we'll have chats support.
- What storage should we use?
  Sqlite looks like a best choice, it's built in, it's standard, has good performance.
  It might not allow full text search, need to investigate it, but I think that's our choice.


## Tools

- tdlib wrapper for Telegram API
- ncurses for user interface
- python +3.5, distribute via PIP


## Links

Useful links for developers:

- tdlib python wrapper: https://github.com/alexander-akhmetov/python-telegram
- tdlib official repo: https://github.com/tdlib/td/tree/master/example#python
- Build tdlib instructions: https://tdlib.github.io/td/build.html?language=Python

