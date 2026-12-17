# Wireshark-packets-frame-lab
Exploring network packets, frames, encapsulation and port 80 using Wireshark

Both the OSI (Open System Interconnection) and TCP/IP (Transmission Control Protocol/Internet Protocol) models explain how data travels across a network,
breaking communication down into manageable layers

## Objective learning
* Capture live network packets from a network interface (enp2s0)
* Apply display filter to isolate specific traffic ('ip.addr==192.168.0.193' or 'http.request.method==POST')
* Inspect packet details to understand frame, packet, encapsulation

# I will capture the packets for 5 mins in this lab and stop to analyse the network traffic 
<img width="3075" height="1591" alt="image" src="https://github.com/user-attachments/assets/7ad6c7e7-dd9b-4d57-8c86-75955f9d0b17" />

* when I filter out traffic to "http.request.method==POST" the display is showing only the IP address concentrated on HTTP which is port 80.
<img width="3087" height="1591" alt="image" src="https://github.com/user-attachments/assets/ba33f6b2-1d43-4903-9f4a-a34a5c146d9f" />

## Now I will go through each layer in the Wireshark explaining & analyzing what is happening
<img width="1995" height="57" alt="image" src="https://github.com/user-attachments/assets/c227ab7a-1ef5-4b81-b33e-dcc171ae24df" />
* 👆This is called layer 1, transmission of raw binary "bits" over the cable which is "RJ45 cable" in other instance the bits can also travel through "Wlan0" which is a Wireless transmission (WIFI)

<img width="2293" height="147" alt="image" src="https://github.com/user-attachments/assets/a777fafa-6e75-4fdd-9640-85d1b1bccbdc" />
* 👆This is called layer 2, this is known by "Data link layer" or to simplify it the layer that deals with MAC Address PDU "frames". We see that source MAC (00:00:1b:22:33:55) is sending/transmitting a frame to Destination MAC (00:00:1c:aa:bb:dd). The process will be helped by "ARP" that will pass the frame to layer 3.

<img width="1587" height="372" alt="image" src="https://github.com/user-attachments/assets/9bdacb67-ca3f-4370-8fb1-c430733a87b8" />
* 👆This is called layer 3, this is known by "Network layer" PDU "Packets". This is where now introduction of IPv4 will be found in this layer, some people call it routing. src MAC (00:00:1b:22:33:55 now is IP is 192.168.0.193) & Dst MAC (00:00:1c:1c:aa:bb:dd now its IP is 62.200.135.84). Now "TTL of 163" indicates that the packet has travelled through a number of router hops and still has 163 remaining before it expires, each router decrements it by one when it passes. (NB: Use tool "tracert" or "traceroute" to check how your packet travels on WAN internet) 

<img width="1362" height="142" alt="image" src="https://github.com/user-attachments/assets/ad4d83ec-56a9-424e-9826-dde8695e1037" />
* 👆This is called layer 4, this is known by "Transport layer" how your packet will decide to use "TCP or UDP" PDU "TCP segment" & "UDP Datagram". In the picture above it shows that TCP was chosen as a transportation of this packet where "Src IP (192.168.0.193) sent the packet from src port 54014 to port Dst port 80 which is HTTP.

<img width="1247" height="349" alt="image" src="https://github.com/user-attachments/assets/0c91efad-560f-4ce9-8e76-a2e054016e05" />
* 👆This is called layer 7, this is known by "Application layer", where protocols like HTTP,DNS,FTP,SMTP are found, PDU "Data". Overall this is where this Src Ip (192.168.0.193) will be interacting with Dst IP (62.200.135.84) through the process of Encapsulation and De-encapsulation process.

## As upcoming enthusiastic Cybersecurity SOC Analyst I have spotted a flaw where the MITM / black hat attacker can exploit this packet because of the use of Port 80. 
* 👇Vulnerability number one Src IP 192.168.0.193 on the Application layer I see "POST" request. where ever I HTTP request that says "POST" I know someone is Submitting new data on the server and HTTP is plaintext where username and passwords can be seen👇
<img width="1247" height="349" alt="image" src="https://github.com/user-attachments/assets/0d3fa12a-c5a2-49db-bcbb-8ae3fc60ac52" />
<img width="1260" height="158" alt="image" src="https://github.com/user-attachments/assets/5abc9bc1-cb16-42d1-acfc-723a200fea00" />


* 👇👇Vulnerability number two, that port 80 can oppose to the attacker is "Session Hijacking because of the "Set Cookies that are visible to the attacker on the network sniffing. This exploit can trick the server into thinking that the attacker is the authenticated user, granting them unauthorized access to the account.👇👇 
<img width="3027" height="1173" alt="image" src="https://github.com/user-attachments/assets/9e90ff99-99ee-4fd0-a436-a721466a2a53" />


## LESSON LEARNED ON THIS LAB
* Never use port 80 as it leaves data not encrypted on the network. Again educating users about this risk can help the organisations to mitigate cyber breaches.  



