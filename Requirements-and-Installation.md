For install this script you need to do some steps:

1. Install HP Smart Array Configuration Utility. It can be downloaded from HP web site for free. For example, here a link to latest for now version 9.40.12, x64. Also you may use to HP Smart Storage Administrator (ssacli.exe), but in my case it works more slowly than HP Smart Array Configuration Utility (hpacucli.exe);
2. Copy the script to folder where zabbix_agentd.exe installed. For example, in the template I'm using it's C:\Program Files\Zabbix Agent\HPSMARTARRAY;
3. Add new UserParameter to zabbix_agentd.conf (you can find in zabbix_agentd_userparameter.txt file):

`UserParameter=hp.smartarray[*],powershell -NoProfile -NoLogo -File "%ProgramFiles%\Zabbix Agent\HPSMARTARRAY\Zbx-HPSmartArray.ps1" $1 $2 $3 $4
`

4. Restart Zabbix Agent service on the computer with Smart Array Controller:
`PS C:\> Restart-Service "Zabbix Agent"`

5. Make a test from a new items with zabbix_get utility:

`[root@zabbix ~]# zabbix_get -s server01 -k 'hp.smartarray[lld,ctrl]'
{"data":[{"{#CTRL.MODEL}":"Smart Array P800","{#CTRL.SN}":"P98690G9SVA0BE"},"{#CTRL.SLOT}":"0"}]}`

6. Now it works, so you need to configure new discovery rules, items and trigger. You may use my template from sources as example, or use it out of box.