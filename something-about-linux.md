Welcome to the cer wiki!

# tshark

1. tshark -i eth2 

eth2是cer的服务器的网卡，这个命令抓取了这个服务器网卡的信息

2. tshark -i eth2 -f "dst port 80"

-i：捕获网卡； 
-f： 捕获80端口；如果在dst前添加tcp，则捕获协议为tcp;