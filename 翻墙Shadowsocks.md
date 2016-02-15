## 服务端
### Install

	apt-get install python-pip
	pip install shadowsocks
### Usage
creat a config file /etc/shadowsocks.json
	
	{
		"server": "my_server_ip",
		"server_port": 8388,
		"local_address": "127.0.0.1",
		"local_port": 1080,
		"password": "mypassword",
		"timeout": 300,
		"method": "aes-256-cfb",
		"fast_open": false
	}
to run in the foreground:

	ssserver -c /etc/shadowsocks.json
to run in the background:

	ssserver -c /etc/shadowsocks.json -d start
	ssserver -c /etc/shadowsocks.json -d stop	 
##客户端
### Mac
	wget http://dl.chenyufei.info/shadowsocks/latest/shadowsocks-local-mac64-1.1.4.gz
### Linux
	wget http://dl.chenyufei.info/shadowsocks/latest/shadowsocks-local-linux64-1.1.4.gz
	
### Mac or Linux
	gunzip shadowsocks-local-linux64-1.1.4.gz
	
	mv shadowsocks-local-linux64-1.1.4 ~/shadowsocks
	
	chmod a+x shadowsocks
	
	alias shadowsocks="shadowsocks -d=true -k='socks5密码' -m='aes-256-cfb' -l=本地端口 -p=服务器的端口 -s='服务器的ip' > /dev/null &"	
example
	
	alias shadowsocks="shadowsocks -d=true -k='shuchao' -m='aes-256-cfb' -l=1080 -p=8388 -s='49.213.11.59' > /dev/null &"
	
	shadowsocks
shutdown

	ps -ef|grep shadowsocks|awk '{print $2}'|xargs kill
## 终端使用代理
### Mac
	brew install proxychains-ng
	
	vi /usr/local/Cellar/proxychains-ng/4.10/etc/proxychains.conf(socks5 	127.0.0.1 1080)
	
	ln -s /usr/local/Cellar/proxychains-ng/4.10/bin/proxychains4 /usr/local/bin/proxychains
	
	proxychains brew update