        apt-get install software-properties-common
        add-apt-repository ppa:x2go/stable
        apt-get update
        apt-get install x2goserver x2goserver-xsession



如遇到root 登陆报错提示 stdin:is not tty 

        nano /root/.profile
        
        把mesg n 进行注释，增加一行 tty -s && mesg n