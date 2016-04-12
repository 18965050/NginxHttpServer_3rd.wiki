## Nginx和Apache结合
nginx作为前置服务器处理静态请求, 将动态请求转发给Apache进行处理.
![nginx-apache结合实例](attachment/img/5/nginx-apache-together.png)

### Nginx 代理模块
- 代理模块指令:
![nginx代理模块-1](attachment/img/5/nginx-proxy-module-1.png)
![nginx代理模块-2](attachment/img/5/nginx-proxy-module-2.png)
![nginx代理模块-3](attachment/img/5/nginx-proxy-module-3.png)
![nginx代理模块-4](attachment/img/5/nginx-proxy-module-4.png)

- Caching,Buffer和Temporary file 指令:
![nginx代理模块其他参数-1](attachment/img/5/nginx-proxy-module-cache-1.png)
![nginx代理模块其他参数-2](attachment/img/5/nginx-proxy-module-cache-2.png)
![nginx代理模块其他参数-3](attachment/img/5/nginx-proxy-module-cache-3.png)
![nginx代理模块其他参数-4](attachment/img/5/nginx-proxy-module-cache-4.png)

- limit, timeout和error
![nginx代理模块limit,timeout和error参数-1](attachment/img/5/nginx-proxy-module-limit-1.png)
![nginx代理模块limit,timeout和error参数-2](attachment/img/5/nginx-proxy-module-limit-2.png)

- ssl指令
![nginx代理模块ssl参数-1](attachment/img/5/nginx-proxy-module-ssl-1.png)
![nginx代理模块ssl参数-2](attachment/img/5/nginx-proxy-module-ssl-2.png)

- 其他指令
![nginx代理模块其他参数-1](attachment/img/5/nginx-proxy-module-other-1.png)
![nginx代理模块其他参数-2](attachment/img/5/nginx-proxy-module-other-2.png)

### 变量
HTTP代理模块有些内建的变量, 包括:
- $proxy_host: 被代理server的主机名
- $proxy_port: 被代理server的端口
- $proxy_add_x_forwarded_for: 对应X-Forwarded-For请求头,多个值以逗号分隔
- $proxy_internal_body_length: 请求体的长度