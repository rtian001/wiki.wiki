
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
<img width="898" height="1222" alt="image" src="https://github.com/user-attachments/assets/f4356eac-6b06-47bf-a564-f2f7fcec184c" />
<img width="888" height="642" alt="image" src="https://github.com/user-attachments/assets/e9b668cd-8238-4d72-80fb-69c817de6790" />
<img width="849" height="948" alt="image" src="https://github.com/user-attachments/assets/31d1ddda-2cc6-4972-8264-104e2fce9ebf" />


2. 选择创建服务器，进入服务器管理页面
<img width="884" height="407" alt="image" src="https://github.com/user-attachments/assets/39efb988-c091-4895-8155-a9b046eab678" />
> 提示：每15天登录该页面
<img width="891" height="984" alt="image" src="https://github.com/user-attachments/assets/91a10358-c7cb-4aa8-af2e-78d76ed40d04" />


# 2.服务器管理面板
> [ctrl.lunes.host](https://ctrl.lunes.host/)

## 配置服务器步骤
1. 导航栏---Dashboard---选择服务器
<img width="1552" height="311" alt="image" src="https://github.com/user-attachments/assets/46ee0302-bf7f-4d94-9a0b-d541bda355a4" />
<img width="1538" height="1076" alt="image" src="https://github.com/user-attachments/assets/1cbf4b30-ad28-4a6f-9b77-8b525e064454" />

2. ***配置服务器---Startup---Variables【Startup Command】填写： `bash`***
<img width="1516" height="706" alt="image" src="https://github.com/user-attachments/assets/e8104a4e-d967-40aa-b526-0f6d1430b2a9" />

3. 启动服务器---Console---Start
<img width="1519" height="1069" alt="image" src="https://github.com/user-attachments/assets/032e02b9-4591-4f3e-b562-67bf7313dd76" />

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
<img width="1521" height="1063" alt="image" src="https://github.com/user-attachments/assets/5380160a-39a4-4f3f-851c-5d80b1c5d61a" />

> 根据服务器Address:node11.lunes.host:3333 访问web页面；正常访问则安装成功。  
> http://node11.lunes.host:3333/running 查看节点运行状态（默认未启动Hysteria2服务）   
> http://node11.lunes.host:3333/start 启动Hysteria2服务  
> http://node11.lunes.host:3333/stop 停止Hysteria2服务  

