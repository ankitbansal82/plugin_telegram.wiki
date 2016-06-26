## How to setup a webhook for testing telegram bot integration?

You will find numerous guides online on how to expose a web url on your local development box using tunneling tools like ngrok. But TLS/SSL tunnel is not available on the ngrok free basic tier. You do have an option of starting a http tunnel which would expose both http and htts web addresses, but the TLS would terminate at ngrok and it would tunnel the call to your http localhost url. This setup didn't work for me, because the the telegram bot go api I was using mandated me to pass in a self signed certificate, which was not possible using NGROK.

## Port Forwarding/NAT
This is where I used Port Forwarding to expose a https webhook on internet.

You will need following 
* access to your wifi router admin console
* ip address/hostname  for your development box
* external ip of your router
* a domain name _(e.g. myorg.com)_
* access to change name servers for the domain _(you would get this in the email you received when you bought the domain)_
* basic understanding of router settings
* port no. that you would want to forward to your local dev machine _(e.g. 8443)_

### Step 1 : Figure out external IP of your router
I just use [Check external ip](http://whatismyipaddress.com/)
Please note this may change every time your router rebooted.

### Step 2 : Figure of development box IP address
On windows box use ipconfig /all from a command prompt to check your ip address, _It's usually like 192.168.x.y_

### Step 3 : Setup up forwarding 
Go to NAT or Port Forwarding settings on your router and setup.  
> Sample set of values I used to forward port 8443 on my D-Link DSL-2730U router
> * Custom service: Use any dummy name
> * external port start: 8443
> * external port end: 8443
> * internal port start: 8443
> * external port end: 8443
> * protocol: TCP
> * Remote IP: leave it blank

### Step 4 : Point your domain to your router external ip
Login to the domain management console (you would have details of this from the registrar you bought the domain)
And change the NS (Nameserver) to point to the external ip address of the router you figured out in step 1.


# Testing it out

1.Start a webserver on localhost port 8443
you can use either of the commands if you have Ruby or python 

`python -m SimpleHTTPServer 8443`

`ruby -run -e httpd . -p 8443`

2.Use your phone which is on mobile network to open http://myorg.com:8443
And this should show you same results as you would if you try  http://localhost:8443
It's important that you test it from a network out side your router, because some routers don't allow local loop backs.


Note: For my port forwarding setting to take effect I had to restart my router, which would mean the external IP of my router change. So if you do the same please do remember to repeat step 1 and 4.