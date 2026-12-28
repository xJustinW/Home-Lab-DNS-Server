# Home Lab: Personal DNS Server

In this lab, I am documenting the steps I take in order to install AdGuard Home on a Raspberry Pi to create my own personal DNS server. The DNS server's main role is to increase privacy and security for any device on my network that is browsing the internet.

## Summary

- **Goal:** Filter ads, trackers, and known phishing sites for the devices on my home network.
- **Tools:** Raspberry Pi 5, AdGuard Home, SSH, and Wireshark.
- **What I did:** Installed AdGuard Home over SSH, pointed my devices at it, and set up upstream DNS servers, encryption, and blocklists.
- **Result:** Blocked ad domains now return 0.0.0.0 instead of a real address. I compared DNS responses in Wireshark before and after to confirm it.

## Why I Created My Own DNS Server

Creating my own DNS server allows me to control my network's domain name resolution process and gives me the ability to introduce better privacy and security practices. Some of the benefits are as follows:

- Ad blocking
- Reduced risk of malware and phishing
- Safe search
- Parental controls
- DNS rewrites
- A very slight performance boost

Through enforced rules, filters, and blocklists, certain security practices are automated by this project. It also offers a sleek dashboard reminiscent of a SIEM tool, where I can monitor the DNS requests and responses on my network. However, while the DNS server will block what I tell it to, users on the network still bear significant responsibility. Everyone on my network must adhere to safe practices.

Next, I'll demonstrate the difference between a standard response to an ad query and how my DNS server handles an ad query with specific features enabled.

## Wireshark: DNS Before My DNS Server Is Active

Wireshark is a packet analyzer. I can select the type of network traffic I want to monitor. In my case, I am viewing my Ethernet connection and all the packets that are coming through it. I will be reviewing the DNS responses to demonstrate a proof of concept: that having your own DNS server can provide better privacy and security and reduce the attack surface of your home network.

### Full view of my Wireshark instance

Here is an open instance of Wireshark capturing the traffic passing through my Ethernet connection. At the top, I have typed `dns` to filter for the DNS protocol records. Whenever I navigate to a website, my browser looks up the address of that site. It also looks up the addresses of the ad servers that the page loads from.

<img src="https://i.imgur.com/0CE8G4l.png" height="80%" width="80%" alt="Wireshark 1"/>

Wireshark labels every DNS answer "Standard query response". Some of those answers are for the website itself, and others are for ad servers. The ad responses are the ones I am looking at here.

### My target DNS query response

Highlighted is the DNS response record we are going to focus on. Without any protection, the response from my router gives the real address of the ad server, so the ad can load on the page. To quickly touch on the surface-level risks of ads, clicking one can put your computer at risk. You may be taken to a site that uses different tactics to get malware onto your system.

<img src="https://i.imgur.com/kEJXdEd.png" height="80%" width="80%" alt="Wireshark 2"/>

### The answer in detail (before)

Wireshark also lets me look at the response in depth. Take note of how the response's answer appears. More specifically, take note of the outside IP address that comes back.

<img src="https://i.imgur.com/hCDsIAV.png" height="80%" width="80%" alt="Wireshark 3"/>

## Wireshark: DNS After My DNS Server Is Active

### My target DNS query responses

Notice that many of the DNS query response records have a new "irregular" address of 0.0.0.0. That is because the DNS server is responding to the requests with what many would call a DNS sinkhole address. My DNS server answers with 0.0.0.0 instead of the ad server's real address, so my browser has nowhere to load the ad from.

<img src="https://i.imgur.com/LuZQx5A.png" height="80%" width="80%" alt="Wireshark 4"/>

### The answer in detail (after)

Here are the details (answer) of the query response. Notice that the highlighted address is now the "sinkhole" address. Next, I will dive into the physical and technical setup of the DNS server itself.

<img src="https://i.imgur.com/MVAe3yA.png" height="80%" width="80%" alt="Wireshark 5"/>

## Resources and Supplies Used

- Raspberry Pi 5
- microSD card
- microSD card reader
- Computer
- All-in-one modem

I would recommend buying third-party network equipment so you don't run into roadblocks like I did. Some routers provided by your ISP will block features such as manually adding DNS server addresses. This forces me to set the DNS addresses manually on each individual device that joins my network.

## DNS Server Setup

I will avoid showing how I set up my Raspberry Pi, as there are many tutorials that anyone can watch on YouTube. You will have to SSH into the Pi in order to complete the DNS server setup.

First, get your Raspberry Pi updated with the latest updates and patches. The first command refreshes the list of available packages, and the second installs the updates:

```bash
sudo apt update
sudo apt full-upgrade
```

Then run the following command, which downloads and installs AdGuard Home onto the Pi:

```bash
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
```

Once the download was finished, the CLI prompted me with an address for a landing page to complete the setup of AdGuard Home on the Pi.

<img src="https://i.imgur.com/ZyNaGXS.png" height="80%" width="80%" alt="AdGuard CLI Prompt"/>

The address led me to a login page where I had to update my password to a strong password, of course. Then, there was a setup page I had to follow in order to get my devices to connect to the DNS server.

<img src="https://i.imgur.com/R70mG4e.png" height="80%" width="80%" alt="Setup Page"/>

Since my ISP does not allow me to update the DNS settings of the provided all-in-one modem, I had to manually input the DNS server addresses in the network settings of each device. When I buy my own router, I will be able to set up the DNS addresses at the router level to avoid having to add the addresses on every new device.

## Configuring My DNS Server

AdGuard Home provides a variety of configuration settings so that I am able to fine-tune my server how I want it. I will quickly go over these settings.

### Dashboard

<img src="https://i.imgur.com/ZFbz74H.png" height="80%" width="80%" alt="AdGuard Dashboard"/>

### Settings

**General settings:** These cover log and statistics configuration. There are also quick options to turn on safe search and parental controls.

<img src="https://i.imgur.com/LzqEKZW.png" height="80%" width="80%" alt="General Settings"/>

**DNS settings:** I can define several upstream DNS servers and load-balance across the addresses. AdGuard Home will use the fastest address most often for better performance. I can also define fallback DNS servers, bootstrap DNS servers, and a private reverse DNS server. Lastly, there are DNSSEC, cache, and server configurations I can use to fine-tune my DNS server.

<img src="https://i.imgur.com/XAL7izG.png" height="80%" width="80%" alt="DNS Settings"/>

**Encryption settings:** Here, I can set up encrypted DNS, such as DNS over HTTPS (DoH). There are other settings for SSL certificate chains and private key paths.

<img src="https://i.imgur.com/DP2duz5.png" height="80%" width="80%" alt="Encryption Settings"/>

**Client settings:** This page shows my current persistent clients and runtime clients. I would need to set up persistent clients, but there is an automated runtime clients section that shows the addresses currently using my DNS server.

<img src="https://i.imgur.com/335kgwF.png" height="80%" width="80%" alt="Client Settings"/>

**DHCP settings:** If my router for whatever reason does not provide DHCP, I can use my DNS server to do it. I can also provide static leases if the DHCP server is set up.

<img src="https://i.imgur.com/RUQwqWA.png" height="80%" width="80%" alt="DHCP Settings"/>

### Filters

- **DNS blocklists:** I can block individual domains or choose some of the provided lists that are curated for filtering out commonly known phishing sites.
- **DNS allowlists:** I can allow certain domains if I am running tighter security on my network.
- **DNS rewrites:** I can assign custom DNS responses for specific domain names. The Linux equivalent would be to add the domain name and its IP address to `/etc/hosts`.
- **Blocked services:** I can block prominent sites and services with the flip of a toggle switch. This makes it easy to block services like gaming launchers so I can limit what games are played over the network.
- **Custom filtering rules:** I have the option to add specific rules for filtering as well.

<img src="https://i.imgur.com/eD4YWdH.png" height="80%" width="80%" alt="Filters"/>

### Query logs

Last but not least, I have a page where I can actively monitor the logs of each request and response that goes through my DNS server.

<img src="https://i.imgur.com/bhazQu8.png" height="80%" width="80%" alt="Query Logs"/>

## Final Thoughts

All in all, I had a great time learning about creating my own DNS server and how to protect it. There are many third-party applications that bundle some of these features up and make it easy for anyone to set up and learn. I am constantly learning something new every day, and there will be more to come!

Enjoy some pictures of my Raspberry Pi! PS: Ignore the wires! I am in the process of cleaning those up!

<img src="https://i.imgur.com/qvNowZO.jpeg" height="80%" width="80%" alt="Pi 5 1"/>

<img src="https://i.imgur.com/OXNc5Ep.jpeg" height="80%" width="80%" alt="Pi 5 2"/>
