## How to setup a webhook for testing telegram bot integration?

You will find numerous guides online on how to expose a web url on your local development box using tunneling tools like ngrok. But TLS/SSL tunnel is not available on the ngrok free basic tier. You do have an option of starting a http tunnel which would expose both http and htts web addresses, but the TLS would terminate at ngrok and it would tunnel the call to your http localhost url. This setup didn't work for me, because the the telegram bot go api I was using mandated me to pass in a self signed certificate, which was not possible using NGROK.

## Port Forwarding/NAT
This is where I used Port Forwarding to expose a https webhook on internet.

You will need following 
* access to your wifi router admin console
* ip address/hostname  for your development box
* a domain name _(e.g. myorg.com)_
* access to change name servers for the domain _(you would get this in the email you recieved when you bought the domain)_
* basic understanding of router settings