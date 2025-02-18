Welcome to the dulizhan_zhifu wiki!
一、购买服务器，2台，4核8G liunx服务器；
1、阿里云；
2、https://my.racknerd.com/

二、安装宝塔和服务



三、安装支付网关服务；
1、dns解析好；


2、宝塔新建网站

3、上传支付网关源码，解压并拷贝到网站目录下
tengqianyang.com_H2tYy.tar.gz

4、配置网站目录


5、配置ssl



6、配置唯表态
location ~* (runtime|application)/{
	return 403;
}
location / {
	if (!-e $request_filename){
		rewrite  ^(.*)$  /index.php?s=$1  last;   break;
	}
}


7、打开域名
https://你的域名.com/admxdnae.php/dashboard?ref=addtabs
admin
rlj,031229或者  fengrong,031229 或者fengfeng,031229

8、创建支付网关数据库，并导入sql文件：tengqianyang_com_2024-09-06_20-35-06_mysql_data_h8Dnk.sql.zip


9、修改支付网关数据库链接



10、登陆网关服务器
https://你的域名.com/admxdnae.php/dashboard?ref=addtabs
admin
rlj,031229或者  fengrong,031229 或者fengfeng,031229

二、网站搭建https://hpanel.hostinger.com/
1、A站，创建wordpress空白网站

2、安装安装 all in on wp migration和破解插件all-in-one-wp-migration-unlimited-extension-2.64.zip

3、上传网站恢复文件worldsoccerweb-com-20241220-122219-prmifbnv88m7.wpress


6、安装配置插件

联系我免费提供源码13764186307