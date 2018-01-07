        apt-get install language-pack-ja-base language-pack-ja
        update-locale LANG=ja_JP.UTF-8 LANGUAGE="ja_JP:ja"

        source /etc/default/locale


        nano ~/.bashrc


        case $TERM in
             linux)LANG=C ;;
             *)LANG=ja_JP.UTF-8 ;;
        esac
        
        以上内容添加到最后并保存


        source ~/.bashrc

        apt-get install fbterm

        apt-get install unifont


参考元
ttp://www.alb.jp/%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF/ubuntu%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%96%EF%BC%8D%E6%96%87%E5%AD%97%E5%8C%96%E3%81%91%E3%81%AB%E5%AF%BE%E5%87%A6%E3%81%99%E3%82%8B%EF%BC%81/