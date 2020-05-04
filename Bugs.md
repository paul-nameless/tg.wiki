# Bugs

- [X] show time in local time
- [ ] split big file in sub modules
- [X] remove flickering
- [ ] remove stderr from output
- [X] chats with new messages do not reorder
- [ ] terminal-notifier required, add to README
- [ ] set notify command in config (any notification program can be used)
- [x] JK - jump 10 lines up/down
- [ ] fix color on selected msgs with Alex's setup
- [ ] \n in messages are not shown
- [ ] Add status line (Loading, number of unread msgs, etc)
- [ ] use name highlighted only name, not surname (show nickname insted?)
- [ ] show number of unread msgs, highligh unread msgs in history with some color
- [ ] loop idea
  ```
  def loop(self):
      while True:
          self.events()
          self.update()
          self.render()
  ```
- [ ] Messaged history not fully loaded when selecting chat for the first time
- [ ] Messaged history should be preloaded when scrolling up to older messages
