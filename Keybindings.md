## Chats:

- `j,k`: move up/down
- `l`: open msgs of the chat
- `/`: search
- `?: help
- `m`: mute/unmute current chat
- `dd`: delete chat
- `u`: mark read/unread

## Msgs:

- `j,k`: move up down for each messages
- `u`: mark read/unread
- `l`: if video, pics or audio then open app specified in mailcap file, for example:
  ```
  # Images
  image/png; icat %s && read
  ```
  if text, open in less (to view multiline msgs)
- `e`: edit current msg
- `dd`: delete msg for everybody
- `i or a`: insert mode, you can type message
- `I or A`: open $EDITOR to edit big msg and send
- `s`: attach and send pic, video or file
- `/`: search
- `?`: help
- `r`: record audio msg
- `i`: shows info about chat/group/channel and list of users
- `]`: next chat
- `[`: prev chat
- `1..9`: goto chat number 1..9 (?)
- `yp`: copy path of the attached file, photo, video, sticker, etc.
- `yy`: copy msg
