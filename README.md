# cyber-notes
An area where I document my cyber journey including notes, labs, commands, and concepts.
# VLAN Basics

## What is a VLAN?
A VLAN is a logical network segment that separates traffic for security and organization.

## Why It Matters
- Reduces attack surface
- Improves performance
- Separates departments

## Security Takeaway
VLANs help prevent unauthorized access between network segments.

## History
My first introduction to VLANs was in my Networking I class, where I configured VLANs in Cisco Packet
Tracer. The lab involved subnetting the network, segmenting devices into separate VLANs, and verifying 
connectivity through ping tests. It was very much a trial-and-error process and required more planning 
ahead than I initially expected. Avoiding IP address overlap was challenging but after 
understanding the concept, the second configuration was much easier.

# Wireshark Basics

## What is Wireshark?  
Wireshark is a network detective tool. It captures packets of data moving through your network so you can see exactly what’s going on. I think of it like a microscope for network traffic that you can inspect and analyze everything in real time.

## Why It Matters  
- Lets you see what devices are actually saying to each other  
- Helps troubleshoot network problems  
- Can spot suspicious or malicious activity  
- Great for understanding how protocols really work  

## Security Takeaway  
Wireshark shows why encryption matters. If your data isn’t encrypted, anyone sniffing the network can see it. It’s a reminder that even small networks need some basic security measures.  

## History
The first time I opened Wireshark I was kind of overwhelmed. I began by filtering traffic for just one machine using its IP address. Then, I experimented with filters like TCP and DNS. 
It really opened my eyes to how much activity happens on a network every second. It also allowed me to appreciate VLANs and firewalls more.




