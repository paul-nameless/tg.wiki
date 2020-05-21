# Telegram terminal client

Should support telegram but implemented with abstraction in mind for other messengers.

## Features planned for 1.0 version

- [X] list chats
- [X] show message history for chat, load history (i mean older msgs)
- [X] send/Edit/Delete(for everybody) message into chat
- [ ] show replies and reply to msg
- [X] open multimedia via external program
- [ ] create new chat
- [ ] list users (needed to create new chat)
- [X] listen voice msgs
- [X] view video msgs
- [X] view video
- [X] view photos
- [X] receive msgs
- [X] show number of unread msgs in chat window
- [ ] show list of users in current chat/channel/group and their status (typing, online, offline, etc)
- [ ] basic searching
- [X] emojies
- [ ] animojies (view in mpv but show in chat as text)
- [x] support muted chats
- [x] support pinned chats
- [ ] show if it is chat, channel or group
- [x] record audio msgs
- [X] ability to send files, videos, audio, pics, emojies, stickers by text :)
- [X] show read/unread, seen/unseen msgs
- [ ] send typing
- [X] sending file, recording audio notification
- [X] vi keybindings

Features planned for future versions:

- secret chats
- full text search
- customizations (key bindings, editing name, changing password, email, etc)
- record video msgs
- new user registration
- bot interactions (bot buttons)


## Links for developers

- list of update msgs: https://airgram.io/api-reference/tdlib-updates
- tdlib python wrapper: https://github.com/alexander-akhmetov/python-telegram
- tdlib official repo: https://github.com/tdlib/td/tree/master/example#python
- Build tdlib instructions: https://tdlib.github.io/td/build.html?language=Python
- gotdlib: https://github.com/Arman92/go-tdlib/blob/master/methods.go
- airgram, tdlib documentation: https://airgram.io/api-reference/api-methods/setChatNotificationSettings
- wide character counting: https://github.com/ulfalizer/readline-and-ncurses/blob/master/rlncurses.c
- emoji and unicode:
    https://medium.com/@gullevek/python-output-formatting-double-byte-characters-6d6d18d04be3
    https://stackoverflow.com/questions/54983257/curses-certain-emoji-flags-deform-terminal-output
- code tdlib doc: https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1_input_message_content.html
- voice waveforms: https://github.com/tdlib/td/issues/346
- toggleChatIsMarkedAsUnread: https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1toggle_chat_is_marked_as_unread.html
- readAllChatMentions: https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1read_all_chat_mentions.html
- Sources of tg app: http://gitlab.unique-conception.org/sailfish-app/telegra-me/blob/b9e0614d8e4f31b18b176f024223bc76b8e8545b/src/QtTdLibGlobal.cpp
- Input msgs types: https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1_input_message_content.html
- Python tg sources: https://github.com/alexander-akhmetov/python-telegram/blob/master/telegram/client.py
- curses doc: https://docs.python.org/3.8/library/curses.html#curses.window.noutrefresh


