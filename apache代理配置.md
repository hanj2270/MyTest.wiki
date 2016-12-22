使用apache设置代理

---

一、apache代理服务器端配置
(1)下载apache2.4并安装
(2)在/conf/http.conf开启代理模块
```
ServerRoot "C:/Apache"
Listen 1994
ServerName 192.168.41.70:1994  //或者使用名称地址，并在system32/etc/host中设置dns解析

DocumentRoot "C:/Apache/htdocs"    //代理服务器资源地址


LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_connect_module modules/mod_proxy_connect.so
LoadModule proxy_ftp_module modules/mod_proxy_ftp.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```
引入vhost文件
```
Include conf/extra/httpd-vhosts.conf
```
如果你想监听别的端口, 修改Listen参数
```
Listen 80
Listen 8087
Listen 8088
```

将想监听的端口全都写上,相应的, 在vhost文件里写上

```
NameVirtualHost *:80
NameVirtualHost *:8087
NameVirtualHost *:1994
```

NameVirtualHost表示vhost匹配的请求的ip和端口那些会取扫描vhost

2.vhost配置
```
<VirtualHost *:1994>
    DocumentRoot "C:/Apache/htdocs"
    ServerAdmin hanjianu@koal.com
    ServerName 192.168.41.70
    ServerAlias test.com
    ErrorLog "logs/test.com-error.log"
    CustomLog "logs/test.com-access.log" common    
    Alias /sublook "C:/Apache24/htdocs"
    <Directory "C:/Apache/htdocs">
        Options FollowSymLinks
        AllowOverride All
        Order allow,deny
        Allow from all
    </Directory>
    
    #正向代理设置
    ProxyRequests On
    ProxyVia On
 
    <Proxy *>
        Order deny,allow
        Allow from all
    </Proxy>
</VirtualHost>

```
备注：
-１.VirtualHost 后面的参数表示的是该VHost的IP/域名/和端口, 你可以写 :
(1) IP: port, 例如 <VirtualHost 175.2.22.65:8088>, 访问的时候通过IP访问
(2) Domain, 例如 <VirtualHost www.test1.com>, 访问的时候通过域名访问, 也可以指定里面的ServerName来指定域名
(3) *, 表示匹配所有对Apache监听主机的请求, 只要是apache监听到的请求都可以匹配该虚拟主机
此处表示的就是监听所有80端口的请求, 但是由于ServerName里写了www.test.com, 所以这个vhost匹配的是www.test.com:80,

　　
2.ProxyRequests On：开启Apache正向代理
ProxyVia On：控制位于代理服务器链中的代理请求的流向
引用Apache2.2官方文档中对ProxyVia的解释如下：
如果设置为默认值Off ，将不会采取特殊的处理。如果一个请求或应答包含"Via:"头，将不进行任何修改而直接通过。
如果设置为On每个请求和应答都会对应当前主机得到一个"Via:"头。
如果设置为Full ，每个产生的"Via:"头中都会额外加入Apache服务器的版本，以"Via:"注释域出现。
如果设置为Block ，每个代理请求中的所有"Via:"头行都将被删除。且不会产生新的"Via:"头。

```
<Proxy *>...</Proxy>：
```

用来控制谁可以访问你的代理

3.android端ｃｌｉｅｎｔ代码

```
    private final static String proxyStr = "192.168.41.70"; 
	private final static int proxyPort=1994;
	private static DefaultHttpClient httpClient;
	
	public HttpUtils() {
		httpClient = new DefaultHttpClient();
		 httpClient.getCredentialsProvider().setCredentials(
				  new AuthScope(proxyStr, proxyPort),
				  new UsernamePasswordCredentials("userName", "password"));//此处可以随意写，但不能为null
		HttpHost proxy = new HttpHost(proxyStr,proxyPort);
		httpClient.getParams().setParameter(ConnRouteParams.DEFAULT_PROXY, proxy);	 
	}
	
	public HttpResponse httpGet(String url){
		HttpGet httpGet = new HttpGet(url);
		try {
			HttpResponse response = httpClient.execute(httpGet);
			if (response.getStatusLine().getStatusCode() == 200) {
			
			    return response;
                
			} else{
				Log.d("test", "网络请求失败");
			}
		} catch (ClientProtocolException e) {
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace();
		}
		return null;
		
	}
```


