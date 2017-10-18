`mutt` 用于发送或批量发送邮件

* 安装mutt

      jumbo install mutt

* 设置配置文件

      vim ./.muttrc
      set charset="utf-8"
      set rfc2047_parameters=yes
      set from=xxx@xx.com  --设置发件人信息

* 发送邮件，举例

      MAIL='jiwenchao01@baidu.com'
      mutt -s "JXJ_simivalue_score_monitor - $date_f" -F ./.muttrc -e 'set content_type="text/html"' $MAIL < ./auto_monitor_mail/simi_a.html

* 自动化

      crontab -e    --添加任务

