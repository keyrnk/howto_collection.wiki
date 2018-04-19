git clone via https requires tls handshake. This can be a problem in case of server proxy and may lead to some errors, e. g.: _gnutls_handshake() failed: Error in the push function_

To avoid such a problem cntlm daemon can be set up.

1. Install cntlm <br>
`sudo apt-get install cntlm`

2. Edit cntlm config<br> 
`sudo vim /etc/cntlm.conf`<br>
erase _Password_ line, you will generate and fill in hash a little bit later<br><br>
_Username your_username<br>_
_Domain your_domain<br>_
_Proxy host:port<br>_
_#it's my case, you can add any<br>_
_NoProxy localhost, 127.0.0.* <br>_
_Listen 3128<br>_

3. Launch cntlm as daemon<br>
`sudo /usr/sbin/cntlm -c /etc/cntlm.conf -M http://ya.ru`<br><br>
It will ask your password, type it
You'll get PassNTLMv2 hash, copy it and uncomment PassNTLMv2 line in /etc/cntlm.conf, inserting your own

4. Set up {http, https}_proxy. Notice that from console it will be installed for current and inherit session<br><br>
`export http_proxy=http://localhost:3128`<br>
`export https_proxy=http://localhost:3128`<br><br>
and for git<br><br>
`git config --global --unset http.proxy`<br>
`git config --global --unset https.proxy`<br>
`git config --global --add http.proxy http://localhost:3128`<br>
`git config --global --add https.proxy http://localhost:3128`<br>

