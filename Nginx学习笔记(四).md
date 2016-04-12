## 模块配置

### Rewrite 模块

#### PCRE (Perl Compatible Regular Expression)

- PCRE Syntax:
![pcre语法-1](attachment/img/4/pcre-syntax-1.png)
![pcre语法-2](attachment/img/4/pcre-syntax-2.png)

- PCRE Quantifiers:
![pcre量词](attachment/img/4/pcre-quantifier.png)
**注意: 正则中的{和}与block块的语法相冲突. 因此使用中需要加单引号或双引号**

- PCRE Captures:
![pcre capture](attachment/img/4/pcre-capture.png)

#### 内部请求
对于location中定义的是外部client请求, 内部请求指的是比如rewrite, error_page等指令定义的.

- error_page: 定义错误页面. 注意: 并不是给client直接返回错误页面, 而是在内部发起一个新的请求. 比如:

	```
	server {
	server_name website.com;
	root /var/www/vhosts/website.com/httpdocs/;
	error_page 404 /errors/404.html;   				#内部发起新的请求,url为/errors/404.html
		location /errors/ {							#匹配上面的错误请求
			alias /var/www/common/errors/;
			internal;
		}
	}	
	```
- rewrite: rewrite需要注意一个问题. **避免出现死循环**. 当然,nginx会检测死循环,默认死循环10次,之后就会抛出500错误.

	rewrite指令如下:
	![rewrite指令-1](attachment/img/4/rewrite-1.png)
	![rewrite指令-2](attachment/img/4/rewrite-2.png)
	![rewrite指令-3](attachment/img/4/rewrite-3.png)

if语句支持的操作符:
![if操作符-1](attachment/img/4/if-operator-1.png)
![if操作符-2](attachment/img/4/if-operator-2.png)


### 其他模块

#### index
- 说明:配置初始页面. 类似于web.xml中的welcome-file. 默认为index.html. 可配置多个, 第一个匹配的生效. 如果没有匹配, nginx返回 403 Forbidden 错误码
- 格式：　index file1 [file2…] [absolute_file];

#### autoindex
- 说明: 针对上面没有匹配的情况. 配置后不返还403, 而是返回目录结构
- 格式:
	![autoindex说明](attachment/img/4/autoindex.png)

#### random_index
- 说明: 随机匹配个index页面.
- 范围: location

### access log
![accesslog-1](attachment/img/4/accesslog-1.png)
![accesslog-2](attachment/img/4/accesslog-2.png)

日志参数包括:
![accesslog-变量](attachment/img/4/accesslog-variable.png)

#### Auth_basic module
- 说明: 激活基本认证功能. 包括auth_basic, auth_basic_user_file两个指令

#### Access
- 说明: 包括两个指令: allow, deny
- 举例:
	```
	location {
		allow 127.0.0.1; # allow local IP address
		allow unix:; # allow UNIX domain sockets
		deny all; # deny all other IP addresses
	}
	```

#### limit_conn_zone
- 说明: 限制某个域名的或IP的最大并发连接数

#### limit_req_zone
- 说明: 限制某个域名的或IP的最大请求数

#### empty_gif
- 说明: 从内存中创建个1*1的gif文件

# <font color="red">后续内容太多, 不列举了, 直接看文档</font>
