### NX-OS
```
guestshell disable
guestshell resize rootfs 1000
guestshell resize memory 1000
guestshell enable
guestshell
```
### Guest Shell
Set your DNS, proxy if any, and hostname. Then:
```
chvrf management
pip install certifi
curl -o bootstrap-salt.sh -L -x "$PROXY" https://bootstrap.saltstack.com
sh bootstrap-salt.sh -f -H "$PROXY" git develop
```
Verification:
```
[root@93180-EX-2 ~]# salt-minion --version
salt-minion 2018.3.0-n/a-d8a2ef4 (Oxygen)
[root@93180-EX-2 ~]#
```
On the Salt master, execute `salt-key -F master` and note the `master.pub` key. Back on the Guest Shell, edit `/etc/salt/minion` and make those changes:
```
- #master: salt
+ master: <my master IP>
- #master_finger: ''
+ master_finger: '<the master's public key>'
```
Kill any salt-minion processes running. Start the minion:
```
chvrf management salt-minion -d
```



