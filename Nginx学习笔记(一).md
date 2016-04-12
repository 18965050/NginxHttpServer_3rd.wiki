## 安装Nginx
如果我们从源码进行nginx的安装, 安装步骤如下:

1. 确认安装gcc  

2. 安装pcre(Perl Compatible Regular Expression), 这是由于nginx rewrite和HTTP模块会使用到正则
	```
	yum list installed|grep pcre			#确认pcre是否安装
	yum list installed|grep pcre-devel		#确认pcre-devel是否安装

	yum install pcre						#安装pcre 
	yum install pcre-devel					#安装pcre-devel
	```

3. 安装zlib
	```
	yum list installed|grep zlib			#确认zlib是否安装
	yum list installed|grep zlib-devel		#确认zlib-devel是否安装

	yum install zlib						#安装zlib
	yum install zlib-devel					#安装zlib-devel
	```

4. 安装openssl
	```
	yum list installed|grep openssl			#确认openssl是否安装
	yum list installed|grep openssl-devel	#确认openssl-devel是否安装

	yum install openssl						#安装openssl
	yum install openssl-devel				#安装openssl-devel
	```	

5. 下载并解压缩nginx源码包, 这里使用的是 nginx-1.8.0.tar.gz

6. 配置(configuration), 编译(compilation)和安装(installation),这里我们采用默认方式
	```
	configure
	make
	make install
	```

安装过程中的任何异常可以在源码目录 objs/autoconf.err 文件记录

7. 配置环境变量. 在/etc/profile文件中添加
	
	```
	NGINX_HOME=/usr/local/nginx
	PATH=$PATH:$NGINX_HOME/sbin
	```

nginx 默认安装在 /usr/local/nginx, 配置文件默认为 $NGINX/conf/nginx.conf

### 配置参数
nginx安全配置参数(即在configure阶段设定的参数), 包括:

- 路径配置参数(Path Option)
	![路径参数-1](attachment/img/1/configure-path-option-1.png)
	![路径参数-2](attachment/img/1/configure-path-option-2.png)

- 必要配置参数(Prerequisites Option)
	![必要参数-1](attachment/img/1/configure-prerequisite-option-1.png)
	![必要参数-2](attachment/img/1/configure-prerequisite-option-2.png)

- 模块配置参数(Module Option), 又包括:
	- 默认为enable, 可disable的参数
		![disable模块参数-1](attachment/img/1/configure-module-disable-option-1.png)
		![disable模块参数-2](attachment/img/1/configure-module-disable-option-2.png)

	- 默认为disable, 可enable的参数
		![enable模块参数-1](attachment/img/1/configure-module-enable-option-1.png)
		![enable模块参数-2](attachment/img/1/configure-module-enable-option-2.png)
		![enable模块参数-3](attachment/img/1/configure-module-enable-option-3.png)

- 杂项配置参数(Miscellaneous Option)
	![杂项参数-1](attachment/img/1/configure-miscellaneous-option-1.png)
	![杂项参数-2](attachment/img/1/configure-miscellaneous-option-2.png)

## Nginx启动, 停止
直接运行 nginx, nginx就会作为daemon进程启动. 再次运行时,会报错

nginx进程分为一个主进程(main process)和多个工作进程(worker process).主进程在启动nginx的时候启动, 工作进程由主进程创建, 负责用户具体的请求转发(产生数由指令 worker_processes 设定)

nginx操作命令通过 -s 来指定:
![命令参数](attachment/img/1/nginx-command.png)

**注意: nginx命令执行前都会解析配置文件,判断是否有效.因此当无效的情况下, nginx命令会执行不了. 比如停止命令如果配置文件有误则可能停止不了nginx, 这可以通过kill或killall命令来停止nginx进程**

可以通过 `nginx -t` 来验证配置文件的有效性

nginx -V: 显示nginx版本以及**配置参数**

nginx -g: 添加其他的配置项