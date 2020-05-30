## TODO

- [ ] add ability to delete chat `dd`
- [ ] get members of chat
  https://github.com/tdlib/td/issues/318
- [ ] move cursor to last unread msg
- [ ] fix error with writing msg to the last column
  Reproduce steps: send msg with window width
- [ ] fix delay in escape button
- [X] when sending msg and pressed esc, exit
- [ ] check can be deleted for everyone
- [X] Support arrow keys, 
- [ ] support alt+delete, etc
- [ ] Move cursor to the last read (unseen) msg
- [ ] when long msgs, show their tail if not fully fitted in screen
- [X] show message not download when trying to open
- [ ] improve voice recording and fix bug on android
- [ ] show help message on ?
- [ ] add caption in photos (messages send with photos or is it different?)
- [X] improve deleting msg, firstly
- [ ] play voice notes while there is any in current chat
  Not sure how to do it correctly, aside of binding to mpv
  Also, I would like to see photos and voices just like these
- [ ] Add check *can_be_deleted_for_all_users*, *can_be_deleted_only_for_self*
- [ ] remoe View and Model, it's useless, instead use it as base class
- [ ] text that is send with photos not shown
- [ ] if screen is too small, show only one pane, instead of 2?
- [ ] add method viewMessages for all messges, to support standart
- [ ] when sending file to someone, I can't open than this file, though it is marked as downloaded
- [ ] record and delete tmp voice msgs
- [ ] fix scrolling down, cursor left on the top
- [ ] shift+H sometimes not working when scrolling to the top
- [ ] remove useless abstraction get_chats, fetch_chats, leave one
- [ ] fix displaying sent message
  When sending this url, issue was reproduced
  https://cli-ck.io/lesser-known-commands-of-less/
- [ ] Bug on android alex, check probably sample rate is not right
- [ ] fix showing new line when msg len matches win length
- [ ] input msgs starts at msgs width (separate status for chats and msgs)
- [ ] listen next voice messages when current has finished (use can select multiple and open messages)
- [ ] test sending msg longer than current width is ok
- [ ] redirect stderr to log.error when calling notify_cmd and others?
- [ ] when sending msgs, check if can send msgs in chat
  chat['permissions']['can_send_messages']
- [ ] emojies can be shown with =emoji= python lib
- [ ] show upload progress (we have pending now, but can show percent of uploaded file in the future)
- [ ] show help with less for keybindings
- [ ] do not notify if muted chat and add shortcut to mute/unmute
- [ ] add pysort, isort -c
- [ ] Интересный кейс. Нужно как то понимать, что сообщений больше нет, а не просто ответил пустым
- [ ] Add status line (Loading, number of unread msgs, etc)
- [ ] Messaged history should be preloaded when scrolling up to older messages
- [ ] add shortcut to open file with given cmd, or choose?
- [ ] fix bug.txt
- [ ] if file not downloaded and pressed =l=, show in status msg
- [ ] secret chats
- [ ] full text search
- [ ] customizations (key bindings, editing name, changing password, email, etc)
- [ ] bot interactions (bot buttons)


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


