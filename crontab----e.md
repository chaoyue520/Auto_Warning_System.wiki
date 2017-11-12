crontab 文件的格式

      {minute} {hour} {day-of-month} {month} {day-of-week} {full-path-to-shell-script}

举个栗子：
      
      # 每天12点01执行
      1 0 * * * /root/bin/backup.sh  

      # 每天11点59执行
      59 11 * * * /root/bin/backup.sh  

      # 每周一11点半执行一次
      30 11 * * 1 /root/bin/backup.sh  



[参考](https://www.cnblogs.com/aminxu/p/5993769.html)