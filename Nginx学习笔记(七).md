## 负载均衡

### session affinity问题
![session-affinity问题](attachment/img/7/session-affinity.png)

### 解决sessionaffinity示例
```
http {
	#配置负载均衡
	upstream MyUpstream {
		server 10.0.0.201 weight=3;   #可配置权重. 默认为1. 权重越高, 分配到的请求越多. 其他的配置参数还有 fail_timeout, max_fails, backup, down等等. 但这个仍不能解决session affinity问题
		server 10.0.0.202 weight=2;
		server 10.0.0.203;
		ip_hash;  #利用ip_hash来解决session affinity问题.
		# hash $cookie_username;	#还可以通过hash指令自定义key值. 这里使用username cookie作为key
	}
	[…]

	server {
		server_name example.com;
		listen 80;
		root /home/example.com/www;
		# Proxy all requests to the MyUpstream server group
		proxy_pass http://MyUpstream;
		[…]
	}
}


```