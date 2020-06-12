## TODO

- [ ] add ability to delete chat `dd`
- [ ] get members of chat
  https://github.com/tdlib/td/issues/318
- [ ] move cursor to last unread msg
- [x] fix error with writing msg to the last column
  Reproduce steps: send msg with window width
- [X] fix delay in escape button
- [X] when sending msg and pressed esc, exit
- [X] check can be deleted for everyone
- [X] Support arrow keys, 
- [ ] support alt+delete, etc
- [x] when long msgs, show their tail if not fully fitted in screen
- [X] show message not download when trying to open
- [X] improve voice recording and fix bug on android
- [ ] add caption in photos (messages send with photos or is it different?)
- [X] improve deleting msg, firstly
- [ ] play voice notes while there is any in current chat
  Not sure how to do it correctly, aside of binding to mpv
  Also, I would like to see photos and voices just like these
- [X] Add check *can_be_deleted_for_all_users*, *can_be_deleted_only_for_self*
- [X] add method viewMessages for all messages, to support standard
- [ ] when sending file to someone, I can't open than this file, though it is marked as downloaded
- [ ] record and delete tmp voice msgs
- [ ] fix scrolling down, cursor left on the top
- [X] fix displaying sent message
  When sending this url, issue was reproduced
  https://cli-ck.io/lesser-known-commands-of-less/
- [ ] input msgs starts at msgs width (separate status for chats and msgs)
- [ ] redirect stderr to log.error when calling notify_cmd and others
- [ ] when sending msgs, check if can send msgs in chat
  chat['permissions']['can_send_messages']
- [ ] show upload progress (we have pending now, but can show percent of uploaded file in the future)
- [X] show help with less for keybindings
- [X] do not notify if muted chat and add shortcut to mute/unmute
- [X] add pysort, isort -c
- [X] Messaged history should be preloaded when scrolling up to older messages
- [ ] add shortcut to open file with given cmd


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


