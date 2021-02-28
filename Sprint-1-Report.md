# Deliverable Statement: 
As stated in my first page I made for this sprint, Brandon and I will be completing sprints at a 3 week basis, creating Lab Environments and Lab guides for the CyberPatriot students to use. Brandon worked on Port Service Enumeration for Windows, while I worked on Packet Tracer labs for the students to use, rather than my normal focus on Linux labs. I was assigned with four individual labs to make for the students, that involved setting up basic router communication, static routing between two routers and hosts, RIP/OSPF implementation and usage of an ASA firewall to have a DMZ with a webserver than can be accessed from a LAN, both attached to a firewall. Not only would I make a lab guide for the students, but also record videos for the students touse as reference.

# Objectives:
The objectives here are also going to be the same from the last time we talked about them:
* Research Topic (Packet Tracer Networking)
* Begin to work on lab once well versed enough within the topic
* While working on the lab, make sure to write the documentation at the same time to put freshly completed concepts and ideas down onto paper. For Ryan’s case recording videos would need to be completed as well.
* Continue this process until we view it as complete enough
* Meet up with each other to see what we have completed thus far, usually a week prior to meeting with Duane
* Complete any small fixes with the Lab or the Lab Guide before meeting with Duane
* Meet with Duane to go over the lab and lab guide, take his comments to make any fixes that he sees before handing it into our Google Drive

#References
I knew the majority of this information going into my section of the sprint, as I have been working with Networking and Packet Tracer for the last 6 years. However, I did not know a lot about the ASA firewall at all, so a lot of my research was spent on trying to figure out how they operate. Ultimately, these two links helped me the most for what I needed to accomplish for that part of the sprint, both going over set up of an ASA, how to add a DMZ, and how to allow HTTP connections to work with the firewall. Everything else covered in this lab I already knew, meaning a lot of research time did not need to be done to complete my section of the sprint.

http://resources.intenseschool.com/ccna-security-lab-practice-with-cisco-packet-tracer-introduction-to-the-cisco-adaptive-security-appliance-asa/
https://www.packettracernetwork.com/labs/lab-19-deep-packet-inspection-with-asa-5505.html

# Discrete Tasks:
Unlike other teams, Brandon and Ryan do not necessarily have tasks that they need to split up for both of them to complete a sprint in a normal sense. Rather, this Capstone overall is designed to have the work split up evenly between the both of us between usually two different Operating Systems or tools. Not only that, but the discrete tasks that both of us would need to complete end up being pretty similar at a quick glance. In essence it boils down to a lot of research, implementation, documentation and then presenting. Besides a discrete due date of February 19th 2021 to be the day we present our work to Duane, we pretty much work at our own pace due to our vastly different schedules. However, we have agreed to some dates ahead of time such as these. Once again these are very loose and can be completed or started whenever, but these our rough guidelines for tasks for this sprint:

# Trello Board
We used a Trello Board for most of our note taking/reserach for our sprints. The link to it is right below:
https://trello.com/b/x3pZ0opX/sprint-dashboard
Most of the notes I took were directly into the description tab of the Packet Tracer Notes section. Here will be a listing of the problems that I faced along the way, while also talking about how the process has been going for me overall.

# Documentation for each part of the Sprint
This will look very similar to how it appears on the Trello Board, as I took most of my quick notes on there while working. However, I also have the full lab guide documentation and the videos I recorded via a Google Drive Link that I will put at the end of the section. I believe you should have access to this already, but I will link it just incase you would like to see what the guides look like themselves.

REQUIREMENT #1:
This tutorial Has taken me no time at all and will probably be the easiest out of all of the ones that I need to do. All we need to do for this to to place down two 1841 routers, double click on them to go into configuration and set an IP from there. I showing it two ways however, after doing it via configuration, the CLI method is also being shown, so going into the separate interfaces and setting the IP that way. I put both IP’s for the routers in the same subnet, and once I added a cable, we are set. I am planning on also showing adding the serial port connectors in this, as that is what I am used to in PacketTracer.

REQUIREMENT #2:
This one starts off in a similar vein to the last by setting up the routers. However both routers will have a different IP with a hose attached to each of them. This is to show that they can communicate with each other without all being the same IP. This would also require me showing them how to route information, which is fine because the next requirement also would need that along with OSPF/RIP and I feel like it’s better to split that up a bit so it’s not information overload. Anyway, routing would be the most advanced topic for this tutorial, but besides that, it’s smooth sailing.

REQUIREMENT #3:
Much like the previous requirement, this one ultimately was not the hardest to look into doing. I already knew a lot about Static Routing/OSPF and RIP, so the difficult part for me was trying to find a way to convey this information to the students in a concise manner. This requires three routers, each with a host attached to them, meaning the routers will need serial connections to connect to each other, with regular copper wires to connect to the hosts. Once this is done, I first covered RIP, specifically RIPv2, going over how it uses HOP count and how it sends its information across a network using routing/RIP tables. Once that was done with RIP, I then had them remake the network, this time using OSPF. For this I went into the usage of instances and areas for OSPF, as you could use multiple instances of OSPF in a singular network if you would like. I also briefly covered the static routing, but since that was accomplished in the last task, I did not feel as if this was ultimately needed here.

REQUIREMENT #4:
This was the hardest Packet Tracer Demo that I needed to complete here. I have never worked with Cisco Firewalls before, so I needed to do some research to complete this section, which will be listed below here. Essentially, PIX firewalls are no longer being used, and CISCO is now using ASA, which I will have to go over in my tutorials as well. Once I brought in the ASA firewall, I found out that it comes with some default configurations that I need to fix, mainly one of the VLANS having DHCP functions built in. Once I get rid of that though, I go through the process of the two pre built VLANS, for inside and outside connections, and configure them with IPs that would make sense for the LAB. Once that was done, I went ahead and made a new VLAN, which I needed to configure so it would not interact or forward information to the inside VLAN, which is fine since this would be the DMZ of the firewall/network and most things on the DMZ do not need to connect to the Inside/LAN, the LAN would need to connect to the DMZ though, which this can still do. Once I fixed that up, I gave it a security level, an IP and then messed with the switchports of the Firewall to assign one of the Inside interfaces to be a DMZ one. Lastly, in order to actually apply the security level, I needed to change some policies in order to let HTTP connections from Inside to the DMZ to happen. This was done via Class and Policy maps, which I followed other online resources to get an understanding on how to use. However, once that was done, the firewall was all set up so only thing that needed to be done here was set up the DMZ with a web server and have the Inside have a PC that can connect to the web server. With that, this project is done.

Link to Drive: https://drive.google.com/drive/u/1/folders/1kf9CS8Gfi2DdJn66g8OXFRG3vFW-XGaa

# Outcomes of Project
Based off of the meeting Brandon and I had with Devin and Duane, I assume our project was a success. We were both able to accomplish the goals that were asked of us, and that we set for ourselves. With this accomplished, the CyberPatriots now have some tutorials that they can fall back onto if they need any Packet Tracer assistance. Not only that, but even more Windows Vulnerabilities/Exploits that they can practice on. I just hope that we can continue this process for the future.

