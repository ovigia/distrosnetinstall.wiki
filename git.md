# git
links, aplicações (_cli_ e _gui_) e dicas para usar o **git**

[![Tech Talk: Linus Torvalds on
git](http://img.youtube.com/vi/4XpnKHJAok8/0.jpg)](https://www.youtube.com/watch?v=4XpnKHJAok8 "VIDEO - Tech Talk: Linus Torvalds on git")

### índice
* [links](#links)
* [apps](#apps)
* [cloud](#cloud)
* [dicas](#)






#### links
1. [Git](https://git-scm.com/)
2. [Git Tutorial - Try Git](https://try.github.io/levels/1/challenges/1)
3. [Git - Book](https://git-scm.com/book/en/v2)

1. [git-cheat-sheet-education - git-cheat-sheet-education.pdf](https://education.github.com/git-cheat-sheet-education.pdf)
2. [Git cheat sheet | Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)
3. [Git cheat sheet zeroturnaround.com](https://zeroturnaround.com/rebellabs/git-commands-and-best-practices-cheat-sheet/)
4. [Git - Reference](https://git-scm.com/docs)
5. [Git Cheat Sheet for Beginners](https://www.cloudways.com/blog/git-cheat-sheet/)
6. [What is the best Git cheat sheet? - Quora](https://www.quora.com/What-is-the-best-Git-cheat-sheet)
7. [Uma Referência Visual de
   Git](https://marklodato.github.io/visual-git-guide/index-pt.html)
8. [Home // Think Like (a) Git](http://think-like-a-git.net/)
9. [git ready » learn git one commit at a time](http://gitready.com/)
10. [Git Magic -
    Preface](http://www-cs-students.stanford.edu/%7Eblynn/gitmagic/)
11. [tbaggery - A Note About Git Commit
    Messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
12. [$ command line ruby cheat sheets](http://cheat.errtheblog.com/s/git)
13. [git-fu | Where programmers learn from the
    masters](https://gitfu.wordpress.com/)
14. [Seth Robertson Project information](https://sethrobertson.github.io/)
15. [Git Immersion - Brought to you by Neo](http://gitimmersion.com/)



#### apps
1. [Git - Downloads](https://git-scm.com/downloads)
2. [Git - git-gui Documentation](https://git-scm.com/docs/git-gui)
3. [Introduction · Tig - Text-mode interface for Git](https://jonas.github.io/tig/)





#### cloud
1. [https://bitbucket.org/](https://bitbucket.org/)
2. [https://github.com/](https://github.com/)




#### dicas
 - [Set up an SSH key - Atlassian Documentation](https://confluence.atlassian.com/bitbucket/set-up-an-ssh-key-728138079.html)

_**Step 1. Set up your default identity**_

>1. From the terminal, enter ssh-keygen at the command line.
The command prompts you for a file to save the key in:
```
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/emmap1/.ssh/id_rsa):
```
>2. Press the Enter or Return key to accept the default location.
```
To create a key with a name or path other than the default, specify the full path to the key. For example, to create a key called my-new-ssh-key, enter a path like the one shown at the prompt:
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/emmap1/.ssh/id_rsa): /Users/emmap1/.ssh/my-new-ssh-key
```
>3. Enter and re-enter a passphrase when prompted.
The command creates your default identity with its public and private keys. The whole interaction will look similar to the following:
```
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/emmap1/.ssh/id_rsa):
Created directory '/Users/emmap1/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /Users/emmap1/.ssh/id_rsa.
Your public key has been saved in /Users/emmap1/.ssh/id_rsa.pub.
The key fingerprint is:
4c:80:61:2c:00:3f:9d:dc:08:41:2e:c0:cf:b9:17:69 emmap1@myhost.local
The key's randomart image is:
+--[ RSA 2048]----+
|*o+ooo.          |
|.+.=o+ .         |
|. *.* o .        |
| . = E o         |
|    o . S        |
|   . .           |
|     .           |
|                 |
|                 |
+-----------------+
```
>4. List the contents of ~/.ssh to view the key files.
```
$ ls ~/.ssh
id_rsa id_rsa.pub
```
>

- [Change the remote URL to your repository - Atlassian Documentation](https://confluence.atlassian.com/bitbucket/change-the-remote-url-to-your-repository-794212774.html)

>




