
# 1.注册地址【推荐：★★★★】
> [betadash.lunes.host](https://betadash.lunes.host)
> Lunes托管服务平台  
> 免费  
> ***15天主页登录（有Cloudflare人机验证,暂自动登录无脚本）***  
> 多区域可选  
> 支持多种开发环境  
> 共享IP，仅开发1个端口（支持TCP和UDP）  
> 可部署Hysteria2、Tuic、V2ray等节点；无流量限制，无高负载限制

## 创建服务器步骤
1. Create Server-- 
> name：自定义；  
> Node：选择区域 1德国,2美国东,6美国西  
> Software：选择 Python generic  

2. 选择创建服务器，进入服务器管理页面


# 2.服务器管理面板
> [ctrl.lunes.host](https://ctrl.lunes.host/)

## 配置服务器步骤
1. 导航栏---Dashboard---选择服务器
2. ***配置服务器---Startup---Variables【Startup Command】填写： `bash`***
3. 启动服务器---Console---Start
4. 安装Hysteria2：命令栏中输入
```
bash <(curl -sL https://128877.xyz/lunes.sh)
```
5. 启动服务：命令栏输入
> exit退出当前命令，相当于注销重新登录当前用户环境；
> 系统会自动进入虚拟机环境执行app
```
exit
```
6. 测试: 访问web
> 根据服务器Address:node11.lunes.host:3333 访问web页面；正常访问则安装成功。  
> http://node11.lunes.host:3333/running 查看节点运行状态（默认未启动Hysteria2服务）   
> http://node11.lunes.host:3333/start 启动Hysteria2服务  
> http://node11.lunes.host:3333/stop 停止Hysteria2服务  

