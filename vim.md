# vim
>Vim (/vɪm/;[4] a contraction of Vi IMproved) is a clone of Bill Joy's vi text editor program for Unix. It was written by Bram Moolenaar based on source for a port of the Stevie editor to the Amiga[5] and first released publicly in 1991. Vim is designed for use both from a command-line interface and as a standalone application in a graphical user interface. Vim is free and open source software and is released under a license that includes some charityware clauses, encouraging users who enjoy the software to consider donating to children in Uganda.[6] The license is compatible with the GNU General Public License through a special clause allowing distribution of modified copies "under the GNU GPL version 2 or any later version".[7]  
[Vim (text editor) - Wikipedia](https://en.wikipedia.org/wiki/Vim_(text_editor)#/media/File:Vim-(logiciel)-console.png)

[![vim](https://cdn-images-1.medium.com/max/2000/1*CEdyNOAVJQknQkLvPHBgIQ.png)](https://medium.com/campuscode/como-e-por-que-eu-uso-vim-7cd03df0211b)


## índice
- [links](#links)
- [dicas](#dicas)






#### links
* [welcome home : vim online](https://www.vim.org/)
* [Vim Awesome](https://vimawesome.com/)
* [Newest - Vim Colors](http://vimcolors.com/)
* [Graphical vi-vim Cheat Sheet and Tutorial](http://www.viemu.com/a_vi_vim_graphical_cheat_sheet_tutorial.html)
* [Tutorial | Vim Tips Wiki | FANDOM powered by Wikia](http://vim.wikia.com/wiki/Tutorial)
* [Best Vim Tips | Vim Tips Wiki | FANDOM powered by Wikia](http://vim.wikia.com/wiki/Best_Vim_Tips)
* [Vimcasts - Free screencasts about the text editor Vim](http://vimcasts.org/)
* [Interactive Vim tutorial](http://www.openvim.com/tutorial.html)
* [How To Learn Vim: A Four Week Plan – Actualize – Medium](https://medium.com/actualize-network/how-to-learn-vim-a-four-week-plan-cd8b376a9b85)
* [Vim Introduction and Tutorial - IMHO](https://blog.interlinked.org/tutorials/vim_tutorial.html)
* [Vim Cookbook](http://www.oualline.com/vim-cook.html)
* [Ultimate Vim Config - spf13.com](http://spf13.com/post/ultimate-vim-config/)
* [Why I love Vim: It’s the lesser-known features that make it so amazing](https://medium.freecodecamp.org/learn-linux-vim-basic-features-19134461ab85)
* [What is your favorite colorscheme? : vim](https://www.reddit.com/r/vim/comments/6rf9z6/what_is_your_favorite_colorscheme/)
* [15 Best VIM color-schemes as of 2018 - Slant](https://www.slant.co/topics/480/~best-vim-color-schemes)
* [rafi/awesome-vim-colorschemes: Collection of awesome color schemes for Neo/vim, merged for quick use.](https://github.com/rafi/awesome-vim-colorschemes)
* [How to control/configure vim colors | alvinalexander.com](https://alvinalexander.com/linux/vi-vim-editor-color-scheme-syntax)
* [editor - What are the benefits of learning Vim? - Stack Overflow](https://stackoverflow.com/questions/597077/what-are-the-benefits-of-learning-vim)
* [Why, oh WHY, do those #?@! nutheads use vi?](http://www.viemu.com/a-why-vi-vim.html)
* [Vim Cheat Sheet - English](https://vim.rtorr.com/)
* [My vi/vim cheatsheet](http://www.worldtimzone.com/res/vi.html)
* [Vim Text Objects: The Definitive Guide](https://blog.carbonfive.com/2011/10/17/vim-text-objects-the-definitive-guide/)
* [Newest - Vim Colors](http://vimcolors.com/)
* [Vim: Tabs and Buffers | Terminally Incoherent](http://www.terminally-incoherent.com/blog/2013/05/01/vim-tabs-and-buffers/)
* [thefrugalcomputerguy || VIM](https://thefrugalcomputerguy.com/linux/seriespg.php?ser=10002)
* [Vimways ~ From .vimrc to .vim](https://vimways.org/2018/from-vimrc-to-vim/)




#### dicas
>vimtutor
```
:! vimtutor
```

[![Graphical vi-vim Cheat Sheet and Tutorial](http://www.viemu.com/vi-vim-cheat-sheet.gif)](http://www.viemu.com/a_vi_vim_graphical_cheat_sheet_tutorial.html)

[How to make Vim understand that *.md files contain Markdown code, and not Modula-2 code? - Stack Overflow](https://stackoverflow.com/questions/23279292/how-to-make-vim-understand-that-md-files-contain-markdown-code-and-not-modula)

>Add the following statement to **~/.vimrc to set filetype=markdown** for all .md files.
```
autocmd BufNewFile,BufRead *.md set filetype=markdown
```
>This statement says that when starting to edit a new file that doesn't exist or when starting to edit a new buffer, after reading the file into the buffer, if the file matches the pattern *.md then set filetype=markdown.

>To understand which script was setting this filetype, I executed the following command after editing foo.md.
```
:verbose set filetype?
```
>I found the following output.
```
  filetype=modula2
        Last set from /usr/share/vim/vim74/filetype.vim
```
>In /usr/share/vim/vim74/filetype.vim, I found the following lines.
```
au BufNewFile,BufRead *.markdown,*.mdown,*.mkd,*.mkdn,*.mdwn,README.md  setf markdown
au BufNewFile,BufRead *.m2,*.DEF,*.MOD,*.md,*.mi setf modula2
```

>ou no ficheiro a editar
```
set vi:filetype=markdown
```
* [Using Vim for writing Prose | Terminally Incoherent](http://www.terminally-incoherent.com/blog/2013/06/17/using-vim-for-writing-prose/)

>These are the settings I typically recommend you set up when working with text documents:
```
setlocal formatoptions=ant
setlocal textwidth=80
setlocal wrapmargin=0
```

* [(9) Why I use FreeBSD (Part 1): Blogging workflow - YouTube](https://www.youtube.com/watch?v=sS4j9gYC8DM)
>[junegunn/goyo.vim: Distraction-free writing in Vim](https://github.com/junegunn/goyo.vim)
>Run ':set noshowmode' in vim to turn off the INSERT status when typing distraction-free.
>[junegunn/limelight.vim: All the world's indeed a stage and we are merely players](https://github.com/junegunn/limelight.vim)
>[suan/vim-instant-markdown: Instant Markdown previews from VIm!](https://github.com/suan/vim-instant-markdown)

* [Using Vim with the System Clipboard on Linux | Linux.com | The source for Linux information](https://www.linux.com/learn/using-vim-system-clipboard-linux)
* [In line copy and paste to system clipboard | Vim Tips Wiki | FANDOM powered by Wikia](http://vim.wikia.com/wiki/In_line_copy_and_paste_to_system_clipboard)
```
vmap <C-c> :<Esc>`>a<CR><Esc>mx`<i<CR><Esc>my'xk$v'y!xclip -selection c<CR>u
map <Insert> :set paste<CR>i<CR><CR><Esc>k:.!xclip -o<CR>JxkJx:set nopaste<CR>
```

* [How to enable and use code folding in Vim? - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/141097/how-to-enable-and-use-code-folding-in-vim)

```
That's it. The most useful commands for working with folds are:

    zo opens a fold at the cursor.
    zShift+o opens all folds at the cursor.
    zc closes a fold at the cursor.
    zm increases the foldlevel by one.
    zShift+m closes all open folds.
    zr decreases the foldlevel by one.
    zShift+r decreases the foldlevel to zero -- all folds will be open.

```

* [Using the Vim editor](http://www.tldp.org/LDP/intro-linux/html/sect_06_02.html)
* [Display output of shell commands in new window | Vim Tips Wiki | FANDOM powered by Wikia](https://vim.fandom.com/wiki/Display_output_of_shell_commands_in_new_window)

```
:read !command
```

- [How to set and use a vim color scheme | alvinalexander.com](https://alvinalexander.com/linux/vi-vim-editor-color-scheme-colorscheme)
- [vim editor: How do I enable and disable vim syntax highlighting? | alvinalexander.com](https://alvinalexander.com/linux/vi-vim-editor-syntax-highlighting)









# vim set ft=md: #