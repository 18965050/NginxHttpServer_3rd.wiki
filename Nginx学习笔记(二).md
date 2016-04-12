## 基本配置
Nginx配置是有一系列指令(Directive)组成的.指令以分号(*;*)分隔. 
指令可以被分块(block),这被称为模块. 模块用大括号包裹.模块可以递归包含模块
include指令可以将配置分散到不同的文件中
指令可以继承和覆盖(即子模块可以继承父模块的指令, 也可以覆盖父模块的指令) 

单位可以有缩写形式. 比如
- k或K: 千字节
- m或M: 兆字节
- g或G: 千兆字节

- ms: 毫秒
- s: 秒(默认)
- m: 分
- h: 小时
- d: 天
- w: 周
- M: 月(30天)
- y: 年(365天) 

因此如下的配置相同:
```
client_max_body_size 2G;
client_max_body_size 2048M;
client_max_body_size 2097152k;

client_body_timeout 3m;
client_body_timeout 180s;
client_body_timeout 180;
```

变量在配置中使用$符号表示. 注意在有些地方变量并不会被替换, 比如
```
error_log logs/error-$nginx_version.log;  #错误日志文件名还是error-$nginx_version.log
```

字符串如果没有特殊符号或空格, 可以单引号或双引号表示. 如果有的话, 要么加单引号或双引号; 要么通过反斜杠(\)进行转义.
Nginx中, 单引号和双引号没有区别(这和shell对单双引号的含义不同)

### 核心模块(Core Module)指令
![核心模块指令-1](attachment/img/2/core-module-directives-1.png)
![核心模块指令-2](attachment/img/2/core-module-directives-2.png)
![核心模块指令-3](attachment/img/2/core-module-directives-3.png)
![核心模块指令-4](attachment/img/2/core-module-directives-4.png)
![核心模块指令-5](attachment/img/2/core-module-directives-5.png)
![核心模块指令-6](attachment/img/2/core-module-directives-6.png)

### 事件模块(Event Module)指令
Event Module用于配置网络通讯参数. 需要放置在event block中.

![事件模块指令-1](attachment/img/2/event-module-directives-1.png)
![事件模块指令-2](attachment/img/2/event-module-directives-2.png)

### 配置模块(Configuration Module)指令
配置模块指令只包含一个: include, 用于引入其他文件进来. 注意可以用绝对路径和相对路径. 相对路径是相对于本文件的路径.

### 必要的调整
nginx有些配置最好调整下. 包括:
- user root root; : 不要配置成这样. 这会让nginx worker process拥有root权限, 很不安全. 应该新建一个用户,并授予相应的权限
- worker_processes 1; : 这样,worker process只会有一个. 应该设置为 worker_processes auto, 这样让每个cpu一个worker process
- worker_priority 0; : 这完全依赖于系统的权重. nignx权重值越低,权重越高. 建议配置为 worker_priority -5;
- log_not_found on; 当资源不存在时(HTTP 404),在日志中进行记录. 当设置on时,会导致日志中记录很多404的错误
- worker_connections 1024; 如果机器性能足够强大(CPU,MEM),可调高此值