旧版免费版Final speed ，无法单独用，需配合其他加密一起使用

        rm -f install_fs.sh
        wget  http://fs.d1sm.net/finalspeed/install_fs.sh
        chmod +x install_fs.sh
        ./install_fs.sh 2>&1 | tee install.log

        sh /fs/restart.sh; tail -f /fs/server.log


失效可至wayback machine上找脚本和zip

        http://fs.d1sm.net/finalspeed/install_fs.sh
        http://www.tcpspeed.com/tcpspeed/tcpspeed_server.zip