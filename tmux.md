# Tmux
>tmux is a terminal multiplexer, allowing a user to access multiple separate terminal sessions inside a single terminal window or remote terminal session. It is useful for dealing with multiple programs from a command-line interface, and for separating programs from the Unix shell that started the program.[2] It provides much of the same functionality as GNU Screen, but it is distributed under a BSD-like license.  
[tmux - Wikipedia](https://en.wikipedia.org/wiki/Tmux)

[![Tmux Wikipedia]()]()

## índice
- [links](#links)
- [dicas](#dicas)






#### links
[![tmuxinator](https://f.cloud.github.com/assets/141213/916084/065fef7c-fe82-11e2-9c23-a9622c7d83c3.png)](https://github.com/tmuxinator/tmuxinator)

* [Home · tmux/tmux Wiki](https://github.com/tmux/tmux/wiki)
* [tmuxinator/tmuxinator: Manage complex tmux sessions easily](https://github.com/tmuxinator/tmuxinator)
* [Read The Tao of tmux | Leanpub](https://leanpub.com/the-tao-of-tmux/read)
* [tmux - ArchWiki](https://wiki.archlinux.org/index.php/tmux)
* [tmux - Gentoo Wiki](https://wiki.gentoo.org/wiki/Tmux)
* [A tmux Crash Course](https://robots.thoughtbot.com/a-tmux-crash-course)
* [A Quick and Easy Guide to tmux](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/)
* [Tmux for GNU Screen Refugees and Vim Users | hobo.house](https://hobo.house/2016/07/16/tmux-for-gnu-screen-refugees-and-vim-users/)
* [Conhecendo o Tmux — Parte 1 – Renato Suero – Medium](https://medium.com/@renatosuero/conhecendo-o-tmux-parte-1-a8edd8669bd8)
* [Conhecendo o Tmux — Parte 2 – Renato Suero – Medium](https://medium.com/@renatosuero/conhecendo-o-tmux-parte-2-14986421294a)
* [A Gentle Introduction to tmux – Hacker Noon](https://hackernoon.com/a-gentle-introduction-to-tmux-8d784c404340)
* [Tmux in practice: local and nested remote tmux sessions](https://medium.freecodecamp.org/tmux-in-practice-local-and-nested-remote-tmux-sessions-4f7ba5db8795)
* [Why You Should Try tmux Instead of screen](https://dominik.honnef.co/posts/2010/10/why_you_should_try_tmux_instead_of_screen/)
* [A beautiful Terminal](https://ntag.fr/a-beautiful-terminal/)
* [Tmux - A Great Terminal Multiplexer](https://lgfang.github.io/mynotes/utils/tmux-intro.html)
* [tmux cheatsheet](https://devhints.io/tmux)
* [Tmux Cheat Sheet & Quick Reference](https://tmuxcheatsheet.com/)
* [dayid's tmux & screen cheat-sheet](http://www.dayid.org/comp/tm.html)
* [tmux - terminal multiplexer - jasonwryan.com](http://jasonwryan.com/blog/2010/01/07/tmux-terminal-multiplexer/)
* [tmux cheatsheet](https://gist.github.com/henrik/1967800)
* [Tmux | Arabesque](https://sanctum.geek.nz/arabesque/category/tmux/)





#### dicas
>loads the _**vi**_ keymap
```
set-window-option -g mode-keys vi
```

> editing mode  
[etc/.tmux.conf at 4c856eb8db63012b8fd319a404420f3a08f564ec · josuah/etc](https://github.com/josuah/etc/blob/4c856eb8db63012b8fd319a404420f3a08f564ec/tmux/.tmux.conf#L137-L140)
```
set -g status-keys vi
```

>If you want to always create two windows when a session is created, you can put this into your configuration  

```
new-window -n some_name
new-window -n another_name
```
> tmux com bash_completion  
[srsudar/tmux-completion: Better tmux tab completion](https://github.com/srsudar/tmux-completion)
```
sudo cp Downloads/tmux /etc/bash_completion.d/

vi .bash_profile

source ~/etc/bash_completion.d/tmux
```

>If you have a Tmux window divided into panes, you can use the synchronize-panes window option to send each pane the same keyboard input simultaneously:  
[Sync tmux panes | Arabesque](https://sanctum.geek.nz/arabesque/sync-tmux-panes/)
```
Ctrl-A
:setw synchronize-panes {on/off}
```

>Copy mode:

>Pressing PREFIX [ places us in Copy mode. We can then use our movement keys to move our cursor around the screen. By default, the arrow keys work. we set our configuration file to use Vim keys for moving between windows and resizing panes so we wouldn’t have to take our hands off the home row. tmux has a vi mode for working with the buffer as well. To enable it, add this line to .tmux.conf:

    setw -g mode-keys vi

>With this option set, we can use h, j, k, and l to move around our buffer.

>To get out of Copy mode, we just press the ENTER key. Moving around one character at a time isn’t very efficient. Since we enabled vi mode, we can also use some other visible shortcuts to move around the buffer.

>For example, we can use "w" to jump to the next word and "b" to jump back one word. And we can use "f", followed by any character, to jump to that character on the same line, and "F" to jump backwards on the line.

       Function                vi             emacs
       Back to indentation     ^              M-m
       Clear selection         Escape         C-g
       Copy selection          Enter          M-w
       Cursor down             j              Down
       Cursor left             h              Left
       Cursor right            l              Right
       Cursor to bottom line   L
       Cursor to middle line   M              M-r
       Cursor to top line      H              M-R
       Cursor up               k              Up
       Delete entire line      d              C-u
       Delete to end of line   D              C-k
       End of line             $              C-e
       Goto line               :              g
       Half page down          C-d            M-Down
       Half page up            C-u            M-Up
       Next page               C-f            Page down
       Next word               w              M-f
       Paste buffer            p              C-y
       Previous page           C-b            Page up
       Previous word           b              M-b
       Quit mode               q              Escape
       Scroll down             C-Down or J    C-Down
       Scroll up               C-Up or K      C-Up
       Search again            n              n
       Search backward         ?              C-r
       Search forward          /              C-s
       Start of line           0              C-a
       Start selection         Space          C-Space
       Transpose chars                        C-t

>Configurations Options:

    # Mouse support - set to on if you want to use the mouse
    * setw -g mode-mouse off
    * set -g mouse-select-pane off
    * set -g mouse-resize-pane off
    * set -g mouse-select-window off

    # Set the default terminal mode to 256color mode
    set -g default-terminal "screen-256color"

    # enable activity alerts
    setw -g monitor-activity on
    set -g visual-activity on

    # Center the window list
    set -g status-justify centre

    # Maximize and restore a pane
    unbind Up bind Up new-window -d -n tmp \; swap-pane -s tmp.1 \; select-window -t tmp
    unbind Down
    bind Down last-window \; swap-pane -s tmp.1 \; kill-window -t tmp
