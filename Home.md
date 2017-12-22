Welcome to the Wechat-Integration wiki!
微信与C4C集成的实现
1.	背景
以一个简单的场景为例，用户通过关注相关的公众号，在C4C系统里，创建与之相关联的客户账号。然后客户可以根据需求通过公众号创  建ticket。管理员可以在C4C系统里回复ticket，然后回复信息将会推送给用户。
在这个集成过程中，C4C会提供相对应的接口，客户需要自己搭建一个中间服务器用以转接和转发微信服务器和C4C系统的信息。

2.	集成流程
2.1	流程图
 
2.2	流程说明
a.	用户关注公众号，中间服务器获取关注用户信息，在C4C系统创建用户信息；
b.	用户通过公众号创建客户账号，中间服务器接受用户请求，通过C4C提供的接口，在C4C系统创建客户账号；
c.	用户通过公众号创建ticket，中间服务器接受用户请求，通过C4C提供的接口，在C4C系统里创建ticket；
d.	管理员在C4C系统里回复信息，信息通过C4C配置的接口，转发给中间服务器，中间服务器将信息推送给用户。

2.3	流程开发内容
a.	中间服务器的开发
b.	C4C系统后台接口配置
c.	微信公众号交互网页开发

3.	设计实现
3.1	中间服务器
3.1.1	监听路径及功能
路径	请求	 功能
/wechat	GET	验证与微信公众号服务器的连接
/wechat	POST	接收公众号发来的信息及各种事件
/c4c/wechat	POST	接收C4C系统发来的信息
/getWXWebToken	POST	获取公众号网页所需token及openid
/web/create	POST	处理公众号网页发送的创建请求
/web/update	POST	处理公众号网页发送的更新请求
/web/get	GET	处理公众号网页发送的取数请求

3.1.2	处理公众号接口密钥
通过微信公众号接口：https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=APPID&secret=APPSECRET 获取访问其他接口所需的密钥；因为密钥的有效时间为2个小时，并且新的密钥一旦生成，旧的就会失效。所以为了避免多用户操作的密钥失效的问题，需要将密钥存在服务器里，并且定时刷新密钥，是所有用户都是用保存的密钥，避免密钥重复刷新。

3.1.3	验证微信公众号服务器
在公众号管理页面类，按如下格式配置公众号信息：
 
保存时，微信服务器会将配置的token和一些参数以GET方式发送到所配的服务器路径“/wechat”上，在中间服务器上用相同的token进行编码，并与签名比对，实现服务器的相互连接。中间服务器接收的参数有：token、timestamp、nonce、signature；
1）将token、timestamp、nonce三个参数进行字典序排序； 2）将三个参数字符串拼接成一个字符串进行sha1加密 ；3）开发者获得加密后的字符串可与signature对比，标识该请求来源于微信。

3.1.4	生成公众号自定义菜单
调用微信公众号接口：http请求方式：POST（请使用https协议） https://api.weixin.qq.com/cgi-bin/menu/create?access_token=ACCESS_TOKEN
ACCESS_TOKEN 用先前存在服务器的密钥。具体调用参数参考：https://mp.weixin.qq.com/wiki?t=resource/res_main&id=mp1421141013

3.2	C4C配置
3.2.1	创建定制通道类型
如下图所示，在C4C系统里创建一个通道类型微信：
 
3.2.2	创建Mashup Service
如下图所示，创建一个Mashup Service来跟你的中间服务器交互，url填的是：<你的中间服务器地址>/c4c/wechat，其他的与按图中提示填写：

 
3.2.3	创建订制通道
用先前创建的订制通道类型创建一个订制通道，这个订制通道就是相关公众号在C4C系统的体现。在创建时需要把先前创建的mashup service的ID填进去，如下图所示：
 
3.2.4	C4C对外接口
我们推荐使用ODATA接口来进行与C4C系统的交互，但是由于现在标准产品提供的ODATA接口有限，部分接口暂时需要使用soap协议的web service，在后续的开发中陆续开发ODATA接口。
3.2.4.1.1	ODATA接口
在C4C里，我们提供了标准的ODATA service：https://<host_url>/sap/c4c/odata/v1/c4codata,在这个service下边有各种entity，通过https://<host_url>/sap/c4c/odata/v1/c4codata/entityCollection来对数据进行增删改查。
3.2.4.1.2	Web Service接口
通过下图中的步骤，来配置和获取web service接口：
 
3.3	微信公众号网页
具体可以参考sample code。



备注：中间服务器的代码实践可以参考sample code；联系sean.li01@sap.com获取。

