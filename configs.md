# configs

diversas dicas sobre algumas das configurações usadas.

#### acrescentar novo disco ssd com xfs (criadas partições GPT e filesystem XFS)

* depois de instalado ver como aparece (*)

```
$ lsblk 
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0 223.6G  0 disk 
├─sda1   8:1    0  19.5G  0 part /
├─sda2   8:2    0  19.5G  0 part /home
├─sda3   8:3    0     1K  0 part 
├─sda5   8:5    0  97.7G  0 part /backup
└─sda6   8:6    0  78.1G  0 part /storage
sdb      8:16   0 223.6G  0 disk 
├─sdb1   8:17   0 111.8G  0 part /lusitania*
└─sdb2   8:18   0 111.8G  0 part /viriato*
zram1  253:1    0 982.9M  0 disk [SWAP]
zram2  253:2    0 982.9M  0 disk [SWAP]
zram3  253:3    0 982.9M  0 disk [SWAP]
```

* criar os mount point, neste caso /lusitania e /viriato

```
mkdir /lusitania
mdkdir /viriato
```

* acrescentar ao fstab

```
$ blkid 
/dev/sda1: LABEL="rootMX17" UUID="98e10ca8-9fa7-40f5-b524-550f01b531ee" TYPE="ext4" PARTUUID="1f824a03-01"
/dev/sda2: LABEL="homeMX" UUID="36c4fa5c-73a9-40f4-9907-a507791273c3" TYPE="ext4" PARTUUID="1f824a03-02"
/dev/sda5: UUID="e51420ec-6464-4fde-bb54-1e184afaa9dc" TYPE="ext4" PARTUUID="1f824a03-05"
/dev/sda6: UUID="f330b401-97b5-4e38-9fb0-ef5d16f3ce78" TYPE="ext4" PARTUUID="1f824a03-06"
/dev/sdb1: UUID="da26aa55-9e73-490a-8b45-4790a1d41194" TYPE="xfs" PARTUUID="762fe33a-5ec5-4273-aef1-2efaab9481d8"
/dev/sdb2: UUID="1c30536f-6ce4-41fd-b363-db8c57f76b3d" TYPE="xfs" PARTUUID="465f98b7-cba5-47dc-97b1-93d36fe027d8"
```

```
rik@flatearth:~
$ cat /etc/fstab
# /etc/fstab: static file system information
#
# Created by make-fstab on Sun Apr 22 14:24:51 EDT 2018

# <file system>                            <mount point>                               <type>     <options>                       <dump/pass>

#-> /dev/sda1  label=rootMX17
UUID=98e10ca8-9fa7-40f5-b524-550f01b531ee  /                                       ext4       defaults     1 1
#-> /dev/sda2  label=homeMX
UUID=36c4fa5c-73a9-40f4-9907-a507791273c3  /home                                   ext4       defaults     1 2

#-> /dev/sda5 label=backupMX
UUID=e51420ec-6464-4fde-bb54-1e184afaa9dc /backup                                  ext4       defaults                        1 2
#-> /dev/sda6 label=storageMX
UUID=f330b401-97b5-4e38-9fb0-ef5d16f3ce78 /storage                                 ext4       defaults                        1 2

/dev/sdb1                                /lusitania                                xfs        defaults     0 0
/dev/sdb2                                /viriato                                  xfs        defaults     0 0
```

* mudar as permissões dos mount point

```
chmod -R rik:rik /lusitania
chmod -R rik:rik /viriato
```










