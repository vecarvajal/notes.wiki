# Eclipse:

* Try to set higher Heap size using following options in your eclipse.ini file: -Xms1024m
-Xmx4000m
* Ctrl + Shift + P - match closing bracket
* Use Alt + LeftArrow/RightArrow to go back to previous tab.
# Visual Studio:
* F12 - jump to method, Ctrl+- (ctrl + minus) to navigate backwards.
* Ctrl-M, Ctrl-O will collapse all of the code to its definitions.
* Ctrl-M, Ctrl-L will expand all of the code (actually, this one toggles it).
* Ctrl-M, Ctrl-M will expand or collapse a single region
* CTRL + ]. goes to matching brace.
# Vim:
## Keyboard command Action
> Ctrl-] Jump to the tag underneath the cursor

> :ts <tag> <RET> Search for a particular tag

> :tn Go to the next definition for the last tag

> :tp Go to the previous definition for the last tag

> :ts List all of the definitions of the last tag

> Ctrl-t Jump back up in the tag stack
## Vimdiff
> ]c  - next difference

> [c  - previous difference

> do - diff obtain

> dp - diff put

> zo - open folded text

> zc - close folded text

> :diffupdate - re-scan the files for differences

## General Vim
* Copy filename paths to registers

`:let @" = expand("%")>` This will copy the file name to the unamed register, then you can use good old p to paste it. and of course you can map this to a key for quicker use. `:nmap cp :let @" = expand("%")<cr>` You can also use this for full path `:let @" = expand("%:p")`

# Linux
## SSH
> cd ~ ; install -d -m 700 ~/.ssh ;
cat ~/.ssh/id_rsa.pub | ssh <USERNAME>@<IP-ADDRESS> 'cat >>.ssh/authorized_keys'

## Git:
- merging/conflicts
if already in a conflicted state,
git checkout --theirs path/to/file
Branch related commands
Deleting a local and remote branch
git branch -d the_local_branch
1. git push origin :the_remote_branch
# update remote branch list
git remote update origin --prune
Navigate spacepush a new local branch to a remote git repo and track it too
1. create a new branch
a. git checkout -b feature_branch_name
2. Edit, add and commit your files.
3. Push your branch to the remote repository:
a. git push -u origin feature_branch_name
setting the origin URL
setting the origin URL
zhang@ubuntu:~/D2Sys/linux$ git remote -v
origin http://vcarvajal@stash.icumed.com:7990/scm/d2sys/linux.git (fetch)
origin http://vcarvajal@stash.icumed.com:7990/scm/d2sys/linux.git (push)
zhang@ubuntu:~/D2Sys/linux$ git remote set-url origin http://wzhang@st
ash.icumed.com:7990/scm/d2sys/linux.git
zhang@ubuntu:~/D2Sys/linux$ git remote -v
origin http://wzhang@stash.icumed.com:7990/scm/d2sys/linux.git (fetch)
origin http://wzhang@stash.icumed.com:7990/scm/d2sys/linux.git (push)
how to cherry-pick from a remote branch?
git remote add upstream REPO_YOU_WANT_THE_COMMIT_FROM
git fetch REPO_YOU_WANT_THE_COMMIT_FROM
git cherry-pick xxxxxxx
git remote add spm http://vcarvajal@stash.icumed.com:7990/scm/d2sys/
spm.git
git fetch spm
git cherry-pick 07f77f0294b596aa2a9f7717b202a4c2571e8363
how do I resolve cherry-pick conflicts using their conflicts?
git cherry-pick --abort
git cherry-pick --strategy=recursive -X theirs
{Imported_Commit}
Remove a file from a Git repository without deleting it from the local filesystem.
git rm --cached mylogfile.log
git rm --cached -r mydirectory
commits
to amend the last commit message
git commit --amend
how to revert a commit that is already pushed to a remote repo
git reset HEAD^ --hard # removes the last commit
git reset HEAD^3 --hard #removes the last three commits
git push -f # update the remote repo
http://christoph.ruegg.name/blog/git-howto-revert-a-commit-alrea
dy-pushed-to-a-remote-reposit.html
to discard any local commits and return to a pristine state without any changes
fetch the default remote origin and reset your current branch to origin's
master
git fetch
git reset --hard origin/master
stash
recover a dropped stash
a stash, is a commit, so to find the sha1 id, look for every commit.
gitk --all $( git fsck --no-reflog | awk '/dangling
commit/ {print $3}' )
git stash apply $stash_hash
http://stackoverflow.com/questions/89332/how-to-recover-a-dropped-stas
h-in-git
git stash list --date=local
status
if git status is taking a long time,
git gc - Cleanup unnecessary files and optimize the local repository
# fetch from the default remote, origin git fetch # reset your
current branch (master) to origin's master git reset --hard origin/
master
line-endingshttps://help.github.com/articles/dealing-with-line-endings/
Remove every file from Git's index.
git rm --cached -r .
Rewrite the Git index to pick up all the new line endings.
git reset --hard
tags, deleting
You just need to push an 'empty' reference to the remote tag name:
git push origin :tagname
Or, more expressively, use the --delete option (or -d if your git version is older
than 1.8.0):
git push --delete origin tagname
If you also need to delete the local tag, use:
git tag --delete tagname
Annotated Tags
git tag -a v1.4 -m "my version 1.4"
git push origin v1.5
log
git log --all --grep="RTC"
RPi:
Set the date
sudo date -s "May 10 15:10 2016"
copy image to new card
sudo dd bs=4MB if=pi_image.img of=/dev/sdb*
doing, "watch -n 15 sudo pkill -USR1 -n -x dd" in another terminal will show the
dd progress
regarding * /dev/sdb, make sure to check dmesg for the correct device
write to dmesg from command line
echo Hi | tee /dev/kmsg
mount a raspberry pi distro image
fdisk -l whatever.img
it will show two partitions, FAT32 and a Linux partition, take note of the
Units= sectors of 1 * info.
find the offset for the linux partition by multiplying the units by the start
block, 2nd partition 512 * 137216 = 70254592
mount -v -o offset=70254592 -t ext4 whatever.img
/mnt/img/two
http://raspberrypi.stackexchange.com/questions/13137/how-can-i-mount-
a-raspberry-pi-linux-distro-image
Apt-get
sudo apt-get --download-only install <package>
deb get put here: /var/cache/apt/archives
Linux:
Redis: https://www.shellhacks.com/redis-delete-all-keys-redis-cli/
sudo redis-cli FLUSHALL
Django-channels uses redis underneath, sometimes the websocket connections
are not restarted, so when daphne is restarted, it would be a good idea to clear
any stale connections.
find RPi's on the 172 network
sudo nmap -sP 172.16.127.9/24 | grep --before-context=3 pi
Samba:
sudo mount -t cifs //icufs1/share /mnt/share -o username=VC00010272,vers=1.0
Bash
copy and diff filescp /etc/httpd/conf/httpd.conf{,.bak}
diff /etc/httpd/conf/httpd.conf{.bak,}
find
to not include /proc in the search,
icu@dianaserver:~$ find / -path /proc -prune -o -name my.cnf
wifi
sudo iwconfig wlan0 essid network-essid
send messages to other terminal users
echo "hello" | wall
dhclient
renew/release IP address
sudo dhclient -r <interface> (i.e. eth0)
sudo dhclient <interface>
wget --no-check-certificate https://code.jquery.com/jquery-3.3.1.min.js .
systemd
systemctl list-units
admin
usermod -a -G ftp tony
# add an existing user to existing
group
sudo adduser hcohen
# add user
which process/thread is running on a specific CPU
ps -eLF, where PSR is the column of interest
Avoid sudo prompts
and add the following line to the sudoers list
icu ALL = NOPASSWD : ALL
Windows :
network shares; connect to domain shared computer from a computer not connected to the
domain but on the 172.* network
NET USE Z: \\SC-VCARVAJAL\linux /USER:icumed.com\vcarvajal
windows apps start to hang, delete the contents of the Temp folder.
In the Run window, type %temp% and hit enter. Temp Windows opens
Delete the contents of the Temp folder
