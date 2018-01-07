参考元

        https://www.rosehosting.com/blog/install-and-configure-openvpn-on-ubuntu-16-04/


为配合Udp2raw + Udpspeeder

服务端配置文件设置：

        local 0.0.0.0
        port 1194
        proto udp
        dev tun
        
        key server-key.pem
        ca ca.pem
        cert server-cert.pem
        dh dh.pem
        
        server 10.222.2.0 255.255.255.0
        ifconfig 10.222.2.1 10.222.2.6

        client-to-client
        duplicate-cn 
        keepalive 10 60
        
        persist-key
        persist-tun
        
        push "redirect-gateway def1 bypass-dhcp"
        push "dhcp-option DNS 8.8.8.8"
        push "dhcp-option DNS 8.8.4.4"
        
        status openvpn-status.log
        
        verb 3
        mute 20  
        
        comp-lzo no
        
        fragment 1200
        mssfix 1200
        sndbuf 2000000
        rcvbuf 2000000




客户端配置文件设置

        client
        proto udp
        dev tun
        
        redirect-gateway def1 bypass-dhcp
        remote 45.67.89.10 1194
        resolv-retry infinite 
        nobind 
        persist-key 
        persist-tun  
        
        key client-key.pem
        cert client-cert.pem
        ca ca.pem
        
        dhcp-option DNS 8.8.8.8
        
        keepalive 3 20
        verb 3
        mute 20
        
        comp-lzo no
        
        fragment 1200
        mssfix 1200
        sndbuf 2000000
        rcvbuf 2000000
        
        <ca>
        -----BEGIN CERTIFICATE-----
        
        -----END CERTIFICATE-----
        </ca>
        
        <cert>
        -----BEGIN CERTIFICATE-----
        
        -----END CERTIFICATE-----
        </cert>
        
        <key>
        -----BEGIN RSA PRIVATE KEY-----
        
        -----END RSA PRIVATE KEY-----
        </key>


设置以下路由后能连接外网

        iptables -t nat -A POSTROUTING -s 10.222.2.0/24 -j SNAT --to-source 45.67.89.10