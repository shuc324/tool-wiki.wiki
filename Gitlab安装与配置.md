GitLab 是一个用于仓库管理系统的开源项目。使用Git作为代码管理工具，并在此基础上搭建起来的web服务。

	注意：建议内存1.5G以上，unicorn 8080端口冲突（修改/etc/gitlab/gitlab.rb）
## 1.需要的库和软件
更多详细的请参考官方的下载地址，里面有安装的介绍。 你也可以什么都不管直接执行下面的命令。需要注意的就是安装postfix的时候，需要进行一些选择 简单来说，就是postfix就是用来发送邮件的，由于需要发送验证邮件，所以这个是需要装的，至于具体装什么来发送邮件是可选的，这里选择了官方推荐的postfix，也许会坑比较少吧。 我觉得如果是postfix来配置SMTP服务器比较复杂，我这里就不做介绍了，你可以参照其他的资料。 我为了更方便的把邮件发出去，直接使用了企业邮箱的邮件服务，只需要设置smtp服务器就行了。
    
    sudo apt-get install curl openssh-server ca-certificates postfix  
    
## 2.下载并安装Gitlab
安装方式一：按照gitlab官网安装方式安装。`适合墙外`

	curl -s https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
	sudo apt-get install gitlab-ce=8.2.3-ce.0

安装方式二：下载一个Ubuntu 64位的版本放在百度云上面。然后，通过AXEL下载到本地。`适合墙内`

    sudo axel -n [线程数] url
    sudo dpkg -i [deb包]
    sudo apt-get install gitlab
    
## 3.修改配置文件
    sudo vim /etc/gitlab/gitlab.rb

```
...

## https://gitlab.com/gitlab-org/omnibus-gitlab/blob/629def0a7a26e7c2326566f0758d4a27857b52a3/README.md#configuring-the-external-url-for-gitlab
external_url 'http://gitlab.bileji.com:81/'


## Note: configuration settings below are optional.
## Uncomment and change the value.
############################
# gitlab.yml configuration #
############################

# gitlab_rails['gitlab_ssh_host'] = 'ssh.host_example.com'
gitlab_rails['time_zone'] = 'UTC'
gitlab_rails['gitlab_email_enabled'] = true
gitlab_rails['gitlab_email_from'] = 'master@bileji.com'
gitlab_rails['gitlab_email_display_name'] = 'Gitlab Master'
gitlab_rails['gitlab_email_reply_to'] = 'master@bileji.com'
# gitlab_rails['gitlab_default_can_create_group'] = true
# gitlab_rails['gitlab_username_changing_enabled'] = true
gitlab_rails['gitlab_default_theme'] = 2

...

# Use smtp instead of sendmail/postfix.

gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.exmail.qq.com"
gitlab_rails['smtp_port'] = 25
gitlab_rails['smtp_user_name'] = "master@bileji.com"
gitlab_rails['smtp_password'] = "2Cb7cc3c"
gitlab_rails['smtp_domain'] = "bileji.com"
gitlab_rails['smtp_authentication'] = "login"
gitlab_rails['smtp_enable_starttls_auto'] = true
gitlab_rails['smtp_tls'] = false

...

# gitlab_git_http_server['listen_addr'] = "/var/opt/gitlab/gitlab-git-http-server/socket"
gitlab_git_http_server['auth_backend'] = "http://localhost:9098"
# gitlab_git_http_server['pprof_listen_addr'] = "''" # put an empty string on the command line

...

## Advanced settings
# unicorn['listen'] = '127.0.0.1'
unicorn['port'] = 9098
# unicorn['socket'] = '/var/opt/gitlab/gitlab-rails/sockets/gitlab.socket'
# unicorn['pidfile'] = '/opt/gitlab/var/unicorn/unicorn.pid'
# unicorn['tcp_nopush'] = true
```
    
    sudo gitlab-ctl reconfigure
其它常用Gitlab命令

    sudo gitlab-ctl stop
    sudo gitlab-ctl uninstall
    sudo gitlab-ctl restart  
有些时候需要重启POSTFIX.

    sudo /etc/init.d/postfix restart
使头像可用.

	gitlab_rails['gravatar_plain_url'] = 'http://gravatar.duoshuo.com/avatar/%{hash}?s=%{size}&d=identicon'
	sudo gitlab-ctl reconfigure
	sudo gitlab-rake cache:clear RAILS_ENV=production
## 4.访问Gitlab
这样你就可以通过访问：http://gitlab.bileji.com:81 来进行GitLab的访问了。
默认管理员的账户密码：

    Username:root  Password:5iveL!fe