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
4. [Learn Git Branching](https://learngitbranching.js.org/)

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
16. [[EDIT] How to Move a Private Repository from Bitbucket to Github](https://medium.com/collaborne-engineering/how-to-migrate-a-private-repository-from-bitbucket-to-github-6cddedd5d73)
17. [Moving from GitHub to Bitbucket - Why and How - Top Draw](https://www.topdraw.com/blog/moving-from-github-to-bitbucket-why-and-how/)
18. [Transfer repo from Bitbucket to Github](https://gist.github.com/mandiwise/5954bbb2e95c011885ff)
19. [6 places to host your git repository | Opensource.com](https://opensource.com/article/18/8/github-alternatives)
20. [Learn Enough Git to Be Dangerous | Learn Enough to Be Dangerous](https://www.learnenough.com/git-tutorial)
21. [How to store dotfiles | Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/dotfiles)
22. [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)


#### apps
1. [Git - Downloads](https://git-scm.com/downloads)
2. [Git - git-gui Documentation](https://git-scm.com/docs/git-gui)
3. [Introduction · Tig - Text-mode interface for Git](https://jonas.github.io/tig/)





#### cloud
1. [https://bitbucket.org/](https://bitbucket.org/)
2. [https://github.com/](https://github.com/)




#### dicas
- [Subindo as configurações para o Github - YouTube](https://www.youtube.com/watch?v=9i8oWr-3vyY)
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
_**Step 2. Add the key to the ssh-agent**_

>1. If you don't want to type your password each time you use the key, you'll need to add it to the ssh-agent.
```
To start the agent, run the following:
$ eval `ssh-agent`
Agent pid 9700
```
>2. Enter ssh-add followed by the path to the private key file:
```
$ ssh-add ~/.ssh/<private_key_file>
```
_**Step 3. Add the public key to your Bitbucket settings**_

>From Bitbucket, choose Bitbucket settings from your avatar in the lower left.

>The Account settings page opens.
Click SSH keys.
If you've already added keys, you'll see them on this page.
In your terminal window, copy the contents of your public key file.

>On Linux, you can cat the contents:
```
$ cat ~/.ssh/id_rsa.pub
```
>Select and copy the key output in the clipboard.
If you have problems with copy and paste, you can open the file directly with Notepad. Select the contents of the file (just avoid selecting the end-of-file characters).

>From Bitbucket, click Add key.

>Enter a Label for your new key, for example, Default public key.
Paste the copied public key into the SSH Key field.
You may see an email address on the last line when you paste. It doesn't matter whether or not you include the email address in the Key.

>Click Save.
Bitbucket sends you an email to confirm the addition of the key.

>Return to the terminal window and verify your configuration and username by entering the following command:
```
ssh -T git@bitbucket.org

The command message tells you which of your Bitbucket accounts can log in with that key.

conq: logged in as emmap1.
You can use git or hg to connect to Bitbucket. Shell access is disabled.
```
>Now that you've got an SSH key set up, use the SSH URL the next time you clone a repository. If you already have a repository that you cloned over HTTPS, change the remote URL for your repository to use its SSH URL.

- [Change the remote URL to your repository - Atlassian Documentation](https://confluence.atlassian.com/bitbucket/change-the-remote-url-to-your-repository-794212774.html)

> To change the remote URL for a repository, you'll need to update the configuration file with the new URL. Otherwise, you'll get an error when attempting to push your repository. If you don't want to edit the configuration file, you can also clone the repository from the new location. If you clone, be aware that you'll lose any changes you made but had not pushed to Bitbucket before the transfer.

>The URL you use for a repository depends on which protocol you're using: HTTPS or SSH. You can find these URLs from the  Clone button on the Source page of your repository. 

>You can click back and forth between the SSH and the HTTPS protocol links to see how the URLs differ. The table below shows how the formats vary based on protocol.

_**Update the URL for Git repositories**_

>1. From a terminal, navigate to the repository.
```
$ cd ~/<path_to_repo>
```

>2. Run git remote -v to see the current remote URL.
```
$ git remote -v
origin https://emmap1@bitbucket.org/tutorials/tutorials.git.bitbucket.org.git (fetch)
origin https://emmap1@bitbucket.org/tutorials/tutorials.git.bitbucket.org.git (push)
```
>3. Update the remote URL with git remote set-url using the current and new remote URLs.
```
$ git remote set-url origin git@bitbucket.org/tutorials.git.bitbucket.org.git
```
>If you update your URL from HTTPS to SSH, next time you push or pull from your repository, the terminal responds that it is adding the Bitbucket host to the list of known hosts. You also won't have to enter a password.

