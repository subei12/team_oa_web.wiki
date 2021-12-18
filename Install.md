## 安装
写这个项目的时候更多是在考虑功能，也只是我自己在用，安装起来也是比较麻烦的。

### 使用的环境

| 名称 | 版本 | 备注 |
| ---- | ---- | ---- |
|  OpenJDK    |   1.8.0_272   |    1.8+即可，Oracle or OpenJDK均可  |
|Nginx|1.19.1|理论上都可以|
|Mysql|5.6.49||
|Redis|6.2.6||
|xxl-job|2.3.0|截止目前还没有什么用处，不过快有用了|
|[Mirai](https://github.com/mamoe/mirai)|新版|使用[MCL](https://github.com/iTXTech/mirai-console-loader)+[httpApi](https://github.com/project-mirai/mirai-api-http)|

### 反向代理
```
#team-oa
server {
    listen       8082;
    server_name  localhost;

    charset utf-8;

    #access_log  logs/host.access.log  main;
    
    location / {
        root   D:/wordspace_idea/git/Team-OA-WEB;
        index  index.html index.htm;
    }
    location /api {
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $server_name;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        #开启错误拦截配置,一定要开启
        #proxy_intercept_errors on;
        #error_page 404 500 502 503 504 =200 http://localhost:8082/login.html;
        proxy_pass http://localhost:8081/api/;
        root   html;
        index  index.html index.htm;
    }
}
```
#### 后端集群
```
# oa配置的负载均衡
upstream team-oa-list{
       server localhost:8081;
       server localhost:18081;
}
	
	#team-oa
	server {
        listen       8082;
        server_name  localhost;

        charset utf-8;

        #access_log  logs/host.access.log  main;
		
        location / {
            root   D:/wordspace_idea/git/Team-OA-WEB;
            index  index.html index.htm;
        }
		
		location /api {
			#开启错误拦截配置,一定要开启
			#proxy_intercept_errors on;
			#error_page 404 500 502 503 504 =200 http://localhost:8082/login.html;
			proxy_pass http://team-oa-list/api/;
			root   html;
            index  index.html index.htm;
		}
	}
```
