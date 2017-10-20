`mutt` 用于发送或批量发送邮件

* 安装mutt

      jumbo install mutt

* 设置配置文件

      vim ./.muttrc
      set charset="utf-8"
      set rfc2047_parameters=yes
      set from=xxx@xx.com  --设置发件人信息

* 发送邮件，举例
      date_a=`date "+%Y-%m-%d"`  --设置年月日的时间格式
      MAIL='xxx@xx.com'  --收件人
      mutt -s "JXJ_simivalue_score_monitor - $date_a" -F ./.muttrc -e 'set content_type="text/html"' $MAIL < ./auto_monitor_mail/[simi_a.html](https://github.com/chaoyue520/Auto_Warning_System/wiki/%E9%82%AE%E4%BB%B6%E6%AD%A3%E6%96%87-simi_a.html)

      -s 是邮件的主旨
      -F 指定mutt程序的配置文件
      -e 如果邮件内容是html格式，可通过-e参数设置

* 自动化

      crontab -e    ----添加 crontab 定时任务执行即可


* 备注

      date_y=`date "+%Y%m%d%H%M%S"`