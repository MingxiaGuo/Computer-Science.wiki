
# Openvpn

```
sudo apt-get update
apt-get install openvpn
cd /etc/openvpn
把你的文件直接复制进去就行,比如你的在windows 下面的 XXX.open文件和ca.crt文件  key.txt文件
service openvpn status  查看状态
service openvpn start  启动
service openvpn stop  关闭
openvpn --config /etc/openvpn/XXX.ovpn
ctrl+C 关闭或者在window上面登录，然后账号就会被顶掉，然后用windows关闭
```

