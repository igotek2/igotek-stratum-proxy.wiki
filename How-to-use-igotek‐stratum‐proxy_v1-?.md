
***
Welcome to the igotek-stratum-proxy_v1 wiki!

-Install HiveOS to SSD.
-Run HiveOS with your worker informations.
-Update HiveOS.
-Set static local IP for your worker.
-Install node.js 

`wget https://nodejs.org/dist/v18.19.0/node-v18.19.0-linux-x64.tar.xz`
`tar -xf node-v18.19.0-linux-x64.tar.xz `
`sudo mv node-v18.19.0-linux-x64 /opt/nodejs `
`sudo ln -s /opt/nodejs/bin/node /usr/local/bin/node `
`sudo ln -s /opt/nodejs/bin/npm /usr/local/bin/npm `

_cd /home/user && mkdir proxy && cd proxy_
_wget ---github-link---_
_node stratum-proxy.js_

All done !

-Now, point your mining rigs to your local proxy !

Benefits:
-Lower or no any rejected shares.
-Lower internet traffic.
-No dublicated shares.

Mining Rig > Proxy > Pool
Pool > Proxy > Mining Rig

You can use your wallets and pools settings.
Each worker can use any wallet address, worker name and pool.

Up to 10 rigs. Just contact me if you have higher than 10 rigs.
I have different verisons. This is one is free to use. No dev fee.
