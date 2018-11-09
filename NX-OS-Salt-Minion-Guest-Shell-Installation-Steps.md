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
Take a note of the key in the output of this command:
```
salt-call --local key.finger
```
On the Salt Master, the key request from the switch should now appear:
```
salt-key -F master
```
Make sure that the key is right, and accept it:
```
salt-key -a <switch hostname>
```
Verify that the switch minion can now be controlled by the master. For example:
```
# salt 93180-EX-2 test.ping
93180-EX-2:
    True
#

# salt 93180-EX-2 nxos.show 'show version'
93180-EX-2:
    - Cisco Nexus Operating System (NX-OS) Software
      TAC support: http://www.cisco.com/tac
      Copyright (C) 2002-2018, Cisco and/or its affiliates.
      All rights reserved.
...
root@8675b64bad69:/#
```
If you run into any issues, run the minion in foreground with logging enabled:
```
salt-minion -l info
```




