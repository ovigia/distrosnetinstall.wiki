# backups
página dedicada a tools de backup, como o rsync

## índice
- [links](#links)
- [tools](#tools)
- [dicas](#dicas)
- [comandos](#comandos)





### links






### tools
- [rsync](https://rsync.samba.org/)
- [OPByte: Grsync rsync GUI interface frontend for Linux, Windows and Mac OS X](http://www.opbyte.it/grsync/)









### dicas
- [Rsync guide & tutorial](https://www.dedoimedo.com/computers/rsync-guide.html)
>You should never run rsync without using the **`--dry-run`** option first. This will give a detailed list of what would have happened had you run for real. You can combine the output with the **`--incremental`** option to get the list of all changes. Finally, use the **`--log-file=FILE`** option to write all changes to a report.

>You should start testing with a dummy source and destination directory. You should make sure that you do not overwrite existing data or that you can afford to lose the pieces of your information if the commands go wrong. 

>**`-avs`** - All objects, verbose output, do not allow remote shell to interpret characters; in other words, file names with spaces and special characters will not be translated, which is what you want most likely, especially if you have Windows files, too.

>**`--delete`** will delete files at the target (destination), if they do not exist in the source. This means you will always keep an up to date list of files and the source and destination will match, plus the destination will not slowly grow in size with older, perhaps irrelevant content. 










### comandos
```
rsync -avvzh -P --progress --stats --exclude '.cache' --exclude 'software' --include 'myscripts' --include 'outros' --include 'mysecrets' --include 'msys' --include 'lssecfixes' . /run/media/ptcpt072/bak2/ibm-t470-rhel7x/
```












