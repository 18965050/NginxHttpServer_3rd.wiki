## HTTP 配置
HTTP 模块是Nignx中的一个基础模块, 也是最重要的一个模块

HTTP 模块包含三个部分:
- http: 顶层block
- server: 放在http block中, 代表虚拟主机(virtual host)配置
- location: 用于匹配url路径. 放在server中, 可递归(location套location)

他们之间的关系示例如下:
![HTTP Module示例](attachment/img/3/http-module.png)

### 参数配置说明

#### listen
- 说明: 绑定IP地址和端口, 用于socket连接
- 范围: server
- 格式: listen [address][:port] [additional options];
	additional option包括: 
	- default_server: 配置时,则当使用IP和Port请求,指到此虚拟主机
	- ssl: 通道走ssl连接
	- spdy: 当nginx spdy模块存在,则激活*spdy*协议
	- proxy_protocol: 对所有连接激活*PROXY*协议
- 示例

	```
	listen 192.168.1.1:80;
	listen 127.0.0.1;
	listen 80 default;
	listen [:::a8c9:1234]:80; # IPv6 addresses must be put between square brackets
	listen 443 ssl;
	```

#### server_name
- 说明: 配置虚拟主机名称. 支持正则表达式配置. 如果没有一个server_name和请求域名匹配. 则根据listen指令的配置找到第一个匹配项.比如如下的配置项:
	```
	server{
		listen 80;
		server_name www.aaa.com;
	}

	server{
		listen 80;
		server_name www.bbb.com;
	}
	```
	请求为 `http://www.ccc.com:80/index.html`, 按照上面说明, 匹配第一个虚拟主机
- 范围: server
- 格式: server_name hostname1 [hostname2…];
- 示例：

	```
	server_name www.website.com;
	server_name www.website.com website.com;
	server_name *.website.com;
	server_name .website.com; # combines both *.website.com and website.com
	server_name *.website.*;
	server_name ~^(www)\.example\.com$; # $1 = www
	```

#### server_name_in_redirect
- 说明: 用于内部的重定向. 当设置为on时, nginx使用server_name指令中配置的第一个hostname; 当设置为off时, nginx使用HTTP请求中的Host Header. 默认为off
- 范围: http, server, location
- 格式: server_name_in_redirect on | off;

#### recursive_error_pages
- 说明: 有时候, 我们通过error_page指令重定向到错误页面可能也会异常抛出.如果此指令设置为on, 则会继续使用error_page指令.默认为off 
- 范围: http, server, location 
- 格式: recursive_error_pages on | off;

#### try_files
- 说明: 当请求的页面不存在时, 按照指定的规则重试
- 范围: server, location
- 格式: try_files param1 param2 ... paramN;
- 实例
	```
	location / {
	try_files $uri $uri.html $uri.php $uri.xml @proxy;
	}
	# the following is a "named location block"
	location @proxy {
	proxy_pass 127.0.0.1:8080;
	}

	当请求的资源不存在时, 会在请求链接加.html再次请求; 还不存在,加.php再次请求;以此类推. 直到最后,通过proxy location
	```

#### keepalive_requests
- 说明:　对于一个连接支持的最大请求数. 默认100;
- 范围: http, server, location
- 格式: keepalive_requests <sec>;

#### keepalive_timeout
- 说明: nginx对请求连接等待超时. 单位:秒. 可带两个参数. 第二个参数作为HTTP响应头Keep-Alive: timeout 的参数值. 默认75秒
- 范围: http, server, location
- 格式: keepalive_timeout time1 [time2];

#### keepalive_disable
- 说明: 是否禁用浏览器长连接. 默认msie6
- 范围: http, server, location
- 格式: keepalive_disable browser1 browser2;

#### send_timeout
- 说明: nginx发送超时. 单位秒. 默认60s
- 范围: http, server, location
- 格式: send_timeout <sec>;

#### client_body_in_file_only
- 说明: client请求体(指的是request去除Header的内容)是否存储在磁盘上. on表示存储; clean表示先存储并在请求处理完后删除; off表示不存储
- 范围: http, server, location
- 格式: client_body_in_file_only on | clean | off

#### client_body_in_single_buffer
- 说明: client请求体是否保存在单一内存缓存中
- 范围: http, server, location
- 格式: client_body_in_single_buffer on | off

#### client_body_buffer_size
- 说明: client请求体放在缓存中的大小.默认是8k或16k. 如果超出,会被存放在磁盘中. 注意: 如果设置了client_body_in_file_only, 则client请求体会直接存放在磁盘而不是缓存中. 
- 范围: http, server, location
- 格式: client_body_buffer_size <size>

#### client_body_temp_path
- 说明: client请求体存放磁盘路径. 默认为 client_body_temp. 后面可最多再加3个参数用于区分目录
- 范围: http, server, location
- 格式: client_body_temp_path path [level1] [level2] [level3]
 
#### client_body_timeout
- 说明: 对client请求读取超时. 单位:秒. 默认60s. 超时后nginx会抛出 408 Request timeout 错误码
- 范围: http, server, location
- 格式: client_body_timeout <sec>

#### client_header_buffer_size
- 说明: client请求头缓存大小. 默认1k. 
- 范围: http, server, location
- 格式: client_header_buffer_size <size>

#### client_header_timeout
- 说明: 对client头请求读取超时. 单位:秒. 默认60s.超时后nginx会抛出 408 Request timeout 错误码
- 范围: http, server, location
- 格式: client_header_timeout <sec>

#### client_max_body_size
- 说明: 请求体大小设置. 默认1m. 超出后nginx会抛出 413 Request entity too large 错误码
- 范围: http, server, location
- 格式: client_max_body_size <size> 

#### large_client_header_buffers
- 说明: 当client_header_buffer_size不能满足client header大小时, 通过此值的设置来限制. 默认4*8k. 超出后, nginx汇报414或400异常
- 范围: http, server, location
- 格式: large_client_header_buffers <size>

#### lingering_time
- 说明: 当请求体超出max_client_body_size指令设置的大小限制时, nginx会抛出413 Request entity too large错误码. 但很多浏览器会忽略此告警继续上传. 这个指令让nginx出现这种情况后, 在等待一段时间后关闭连接.默认30秒
- 范围: http, server, location
- 格式: lingering_time <sec>

#### lingering_timeout
- 说明: nginx在关闭client连接前等待两个读操作的时间. 默认5秒
- 范围: http, server, location
- 格式: lingering_timeout <sec> 

#### lingering_close
- 说明: 此指令用于控制nginx关闭client连接的方式. 当设置为off时, nginx收到client请求就立刻关闭连接; 当设置为on(默认值)时, nginx会等到处理完成; 当设置为always时, nginx会在等待 lingering_timeout 指令设置的值之后关闭连接. 
- 范围: http, server, location
- 格式:  lingering_close on | off | always

#### ignore_invalid_headers
- 说明: 设置 off 时, 当请求头不能解析会抛出 400 Bad Request. 默认为on
- 范围: http, server
- 格式: ignore_invalid_headers on | off 

#### chunked_transfer_encoding
- 说明: 是否允许HTTP1.1协议中的chunked transfer encoding
- 范围: http, server, location
- 格式: chunked_transfer_encoding on | off 

#### max_ranges
- 说明: 当client请求包括文件上传等, 大小限制. 默认不限制
- 范围: http, server, location
- 格式: max_ranges <size> 

#### types
- 说明: 用于建立MIME type和文件扩展名之间的关联. MIME type被设置为HTTP响应的头中, 用于浏览器对资源的处理. 比如一个资源MIME type为 application/pdf, 这浏览器会找相应的pdf插件来打开这个文件, 而不仅仅是下载文件. types可以被覆盖. 比如下面的代码:

	```
	http {
		include mime.types;
		[…]
		location /downloads/ {
		# removes all MIME types, 使所有文件均下载
		types { }
		default_type application/octet-stream;
		}
		[…]
		}
	``` 
- 范围: http, server, location
- 格式:  
	types{
		<MIME type> <file extension>;
		...... 
	}

#### default_type
- 说明: 设置默认的MIME type. 默认为: text/plain
- 范围: http, server, location
- 格式: default_type <MIME type> ;  

#### types_hash_max_size
- 说明: 设置MIME types 哈希表大小. 默认4k或8k
- 范围: http, server, location
- 格式: types_hash_max_size <size> 

#### types_hash_bucket_size
- 说明: 设置MIME types 哈希表bucket大小. 默认为64
- 范围: http, server, location
- 格式: types_hash_bucket_size <size> 

#### limit_except
- 说明: 除了HTTP某个method访问方式外, 其他都禁止(抛出 403 Forbidden 错误码). 比如

	```
	#对/admin的访问只能是GET方式, 且只允许192.168.1.0/24网段访问
	location /admin/ {
		limit_except GET {
		allow 192.168.1.0/24;
		deny all;
		}
	}	
	```
- 范围: location
- 格式:  
	limit_except METHOD1 [METHOD2…] {
		allow | deny | auth_basic | auth_basic_user_file | proxy_pass |
		perl;
	}

#### limit_rate
- 说明: 每个client连接的传输速率. 默认不限制
- 范围: http, server, location, if
- 格式: limit_rate <size>; 

#### limit_rate_after
- 说明: 在传输多大数据后, 启用 limit_rate 指令. 默认None
- 范围: http, server, location, if
- 格式:  limit_rate_after <size> ;

#### satisfy
- 说明: 对于访问显示是否都满足还是只需要满足一个. 比如:
	```
	location /admin/ {
	allow 192.168.1.0/24;
	deny all;
	auth_basic "Authentication required";
	auth_basic_user_file conf/htpasswd;
	}
	```
	上述有两访问限制. allow-deny和auth_basic. 当配置为any时, 只需要满足一个即可; 当配置为all时, 需要全部满足. 

- 范围: location
- 格式:  satisfy any | all

#### internal
- 说明: 用于说明location外不能被外部请求直接访问,只能内部转发或重定向
- 范围: location
- 格式: internal;

#### disable_symlinks
- 说明: 对符号链接的处理. 当请求url部分对应符号链接, 如果设置为on则,直接拒绝, 返回 403错误码; 如果设置为if_not_owner, 则如果用户不是符号链接创建用户, 拒绝; 如果设置from=<directory>,则直到<directory>目录路径的符号链接均可以访问. 
- 范围: http, server, location
- 格式: disable_symlinks on | if_not_owner | from= <directory>

#### directio
- 说明: 当enable时, 文件在规定的范围内使用direct I/O. 默认off
- 范围: http, server, location
- 格式: directio on | off 

#### directio_alignment
- 说明: 结合directio指令, 设置限制大小. 默认512
- 范围: http, server, location
- 格式: directio_alignment <size> 

#### open_file_cache
- 说明: 打开文件的缓存配置. 注意, 这个指令不缓存文件, 只缓存文件的元数据信息. 包括: 文件描述符, 后缀, 目录, 访问权限等等. 默认off. 此指令有两个参数
	- max=X: 存储的记录条数限制. 超过会进行FIFO删除
	- inactive=Y: Y是失效时间.
- 范围: http, server, location
- 格式: open_file_cache max=X [inactive=Y] | off 

#### open_file_cache_errors
- 说明: 结合open_file_cache指令, 是否激活打开文件缓存配置的错误处理 
- 范围: http, server, location
- 格式: open_file_cache_errors on | off 

#### open_file_cache_min_uses
- 说明: open_file_cache有个选项inactive=Y, 指的是当多长时间没有更新, cache失效. open_file_cache_min_uses用于说明进过几次后, cache永远不失效. 默认为1.  
- 范围: http, server, location
- 格式: open_file_cache_min_uses <times> 

#### open_file_cache_valid
- 说明: file cache验证等待时间
- 范围: http, server, location
- 格式: open_file_cache_valid <sec> 

#### read_ahead
- 说明: 从文件中预先读取的字节数. 默认为0, 表示不预读
- 范围: http, server, location
- 格式: read_ahead <num> 

#### log_not_found
- 说明: 当发生404错误时是否进行日志记录. 默认为on
- 范围: http, server, location
- 格式: log_not_found on | off 

#### log_subrequest
- 说明: 对内部子请求是否进行日志记录. 内部子请求指定是比如通过rewrite指令重定向的请求等等
- 范围: http, server, location
- 格式: log_subrequest on | off  

#### merge_slashes
- 说明: 是否合并右斜杠. 比如当设置为on时, http://website.com//documents/会变成 http://website.com/documents/
- 范围: http, server, location
- 格式: merge_slashes on | off 

#### msie_padding
- 说明: 这个指令针对msie和google chrome浏览器. 当出现错误时, 是否会对响应体补足至512个字节
- 范围: http, server, location
- 格式: msie_padding on | off 

#### msie_refresh
- 说明: 针对msie浏览器. 当出现 301 Moved permanently 和 302 Moved temporarily 响应码时nginx会在响应体中加上 `(<meta httpequiv="Refresh"…>` 标签, 用于msie浏览器重定向
- 范围: http, server, location
- 格式: msie_refresh on | off 

#### resolver
- 说明: 指明哪个服务器作为DNS服务器.
- 范围: http, server, location
- 格式: resolver <ip> valid=<time>; 

#### resolver_timeout
- 说明: 域名解析超时时长限制. 单位:秒. 默认30秒
- 范围: http, server, location
- 格式: resolver_timeout <sec> 

#### server_tokens
- 说明: nginx是否告知client运行的版本号. 默认on
- 范围: http, server, location
- 格式: server_tokens on | off; 

#### underscores_in_headers
- 说明: 是否允许http头名称带下划线. 默认off
- 范围: http, server
- 格式: underscores_in_headers on | off ; 

#### variables_hash_max_size
- 说明: nginx变量哈希表大小
- 范围: http
- 格式: variables_hash_max_size <size> 

#### variables_hash_bucket_size
- 说明: nginx变量哈希表bucket大小
- 范围: http
- 格式: variables_hash_bucket_size <size> 

#### post_action
- 说明: 定义在此指令后的url会在请求完成后被调用
- 范围: http, server, location, if
- 格式: post_action <url> 

### 模块变量
HTTP 模块支持许多变量的设置. 需要注意的是, 如果指令不接受某些变量, 这这些变量则会作为字面量输出. 

#### 请求头变量
![请求头变量](attachment/img/3/request-header-variables.png)

#### 响应头变量
![响应头变量](attachment/img/3/response-header-variables.png)

#### Nginx变量
![Nginx变量-1](attachment/img/3/nginx-variables-1.png)
![Nginx变量-2](attachment/img/3/nginx-variables-2.png)
![Nginx变量-3](attachment/img/3/nginx-variables-3.png)
![Nginx变量-4](attachment/img/3/nginx-variables-4.png)
![Nginx变量-5](attachment/img/3/nginx-variables-5.png)
![Nginx变量-6](attachment/img/3/nginx-variables-6.png)

### Location Modifier
- **<font color="blue">=</font>**: 完全匹配. 举例:
	```
	server {
		server_name website.com;
		location = /abcd {
			[…]
		}
	}	

	# http://website.com/abcd  --> 匹配
	# http://website.com/ABCD  --> 如果系统大小写区分, 不匹配; 否则, 匹配
	# http://website.com/abcd?param1&param2 --> 匹配. 不管查询字符串
	# http://website.com/abcd/ --> 不匹配. 后面多个/
	# http://website.com/abcde --> 不匹配
	```

- **<font color="blue">无</font>**: 以指定的模式开头. 举例:
	```
	server {
		server_name website.com;
		location  /abcd {
			[…]
		}
	}	

	# http://website.com/abcd  --> 匹配
	# http://website.com/ABCD  --> 如果系统大小写区分, 不匹配; 否则, 匹配
	# http://website.com/abcd?param1&param2 --> 匹配. 不管查询字符串
	# http://website.com/abcd/ --> 匹配. 以abcd开头
	# http://website.com/abcde --> 匹配. 以abcd开头
	```
- **<font color="blue">~</font>**: 大小写区别匹配. 举例:
	```
	server {
		server_name website.com;
		location ~ ^/abcd$ {
			[…]
		}
	}	

	# http://website.com/abcd --> 匹配
	# http://website.com/ABCD --> 不匹配(大写)
	# http://website.com/abcd?param1&param2 --> 匹配. 不管查询字符串
	# http://website.com/abcd/ --> 不匹配
	# http://website.com/abcde --> 不匹配
	```
- **<font color="blue">~*</font>**: 大小写区别正则匹配. 举例:
	```
	server {
		server_name website.com;
		location ~* ^/abcd$ {
			[…]
		}
	}	

	# http://website.com/abcd --> 匹配
	# http://website.com/ABCD --> 不匹配(大写)
	# http://website.com/abcd?param1&param2 --> 匹配. 不管查询字符串
	# http://website.com/abcd/ --> 不匹配
	# http://website.com/abcde --> 不匹配
	```
- **<font color="blue">^~</font>**: 大小写区别的以某某开头的正则匹配. 举例:

- **<font color="blue">@</font>**: 对location block 名称的引用. 这个标识符不能用在外部, 只能内部使用. 

### 搜索顺序和优先级
匹配精度越高, 优先级越高. 在匹配精度一致的情况下, 按照:
- 先搜索**<font color="blue">=</font>**标识符, 因为此标识符代表完全匹配
- 再搜索**<font color="blue">无</font>**标识符, 如果能精确匹配的话. 
- 接着搜索**<font color="blue">^~</font>**标识符
- 最后搜索**<font color="blue">~</font>**和**<font color="blue">~*</font>**标识符
顺序来