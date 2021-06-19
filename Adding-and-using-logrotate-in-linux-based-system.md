Adding and using logrotate in linux based system :


**1. Create shell-script to push event:**
 
#cd <workspace>
#vi pushEvent.sh

_#!/bin/sh_
  
_a=0_
_while [ "$a" -lt 100 ]    # this is loop1_
_do_
  _date >> /<workspace>/access.log_
  _a=`expr $a + 1`_
_done_

#chmod 777 pushEvent.sh

**2. Create a logrotate conf**

#vi /etc/logrotate.d/test.conf

_/home/ANT.AMAZON.COM/saikatc/test/access.log {_
    _daily_
    _size 1k_
    _# Keep only 40 days worth of logs, or 40*1024k total size_
    _rotate 40_
    _dateext_
    _dateformat .%s_
    _nomail_
    _missingok_
    _notifempty_
_}_

**3. Create Crontab to push data to log file and then invoke logrotate at regular interval**

#vi /etc/crontab

`Add the following lines:`
_*/2 *     * * *   root  /home/ANT.AMAZON.COM/saikatc/test/push.sh_
_*/15 *     * * *   root  /usr/sbin/logrotate -s /<workspace>/logrotate.status -v /etc/logrotate.d/test.conf_


* need to pass the logrotate.status explicitly as we might run into permission issue if going with default logrotate status file(/etc/crontabs/root).
* the logfile is not curtailed to the size mentioned in logrotate conf, it is just used as a criteria to logrotate to new file or not 
