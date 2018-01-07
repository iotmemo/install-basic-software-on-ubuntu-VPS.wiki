        apt-get install git

        git clone -b manyuser https://github.com/Ssrbackup/shadowsocksr.git

执行完毕后此目录会新建一个shadowsocksr目录，其中根目录的是多用户版（即数据库版，个人用户请忽略这个），子目录中的是单用户版(即shadowsocksr/shadowsocks)。

根目录即 ./shadowsocksr
子目录即 ./shadowsocksr/shadowsocks

初始化配置

        cd shadowsocksr
        # 进入ShadowsocksR根目录
        bash initcfg.sh
        # 初始化ShadowsocksR服务端

然后我们需要修改一下API接口和本服务器IP(用于生成SSR链接)，默认是 sspanelv2 改为 mudbjson 即可。

下面第一行代码就是替换API模式，第二行代码则是生成SSR链接用的，需要服务器的外网IP，代码会自动检测并替换。

        sed -i "s/API_INTERFACE = 'sspanelv2'/API_INTERFACE = 'mudbjson'/" userapiconfig.py
        sed -i "s/SERVER_PUB_ADDR = '127.0.0.1'/SERVER_PUB_ADDR = '$(wget -qO- -t1 -T2 ipinfo.io/ip)'/" userapiconfig.py

添加用户和端口12345

        python mujson_mgr.py -a -u 12345 -p 12345 -k passwd -m none -O auth_chain_b -G 5 -o tls1.2_ticket_auth

添加用户和端口23456

        python mujson_mgr.py -a -u 23456 -p 23456 -k passwd -m none -O auth_chain_b -G 5 -o tls1.2_ticket_auth

查看所有用户信息

        python mujson_mgr.py -l

后台运行 且 记录日志（ssh窗口关闭后也继续运行）

        ./logrun.sh

查看 SS日志（用 logrun.sh 脚本启动才会打开日志）

        ./tail.sh

停止运行

        ./stop.sh



参考元

ShadowsocksR多用户的 mudbjson模式

        ttps://doub.io/ss-jc57

ShadowsocksR 服务端安装教程

        ttps://github.com/Ssrbackup/shadowsocks-rss/wiki/Server-Setup
