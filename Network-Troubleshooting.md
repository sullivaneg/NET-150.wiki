# Introduction
In this lab I was given 5 challenges with associated packet tracer files. The goal was to troubleshoot my way to finding the problem in the network. I was to apply the principles of troubleshooting we were taught and start with a specific method. 

***
# Challenge 1: 
Foster Laptop should be able to ping Skiff Laptop - but something is wrong! Pick one of the Troubleshooting Methods to start troubleshooting. Take notes of what you try. Solve the problem
## Description of Troubleshooting Approach you started with and the steps your took
* I just started by checking to make sure the foster laptop really couldn’t ping skiff laptop. It failed.
* I started with a divide and conquer approach because there are 2 sides. 
* I checked to make sure the foster laptop could ping the router. This was successful.
* Then I checked if the skiff laptop could ping the router. That was successful. 
* So both sides could ping the router.
* Then I went in and checked that the router had two default gateway IP addresses and double checked that each other computers had the default gateway IP address correct and that their own IP was in the same network as the default gateway.
> * I found that the Skiff laptop didn’t have a default gateway put into it’s settings. 
> * I corrected this by putting 192.168.1.1 in for the default gateway since that was the IP of the Fa0/1 interface which the Skiff switch was connected to. 
* Then I tried to ping from the Foster Laptop to the Skiff laptop again and it was successful.
## Description of any issues you encountered, mistakes you made, whether another approach would have been better and/or did you combine methods
I didn’t really run into any issues with this challenge, I also didn’t really combine methods for this one because it was a pretty small network. 
## Screenshot of successful ping between Foster Laptop and Skiff Laptop
<img width="480" alt="Screenshot 2025-04-12 at 5 34 42 PM" src="https://github.com/user-attachments/assets/861e454c-2a3d-4a02-ae9d-6ae2df68504f" />    


***

# Challenge 2:
Once again - Foster Laptop should be able to ping Skiff Laptop - but something different is wrong! Pick one of the Troubleshooting Methods to start troubleshooting. Take notes of what you try. Solve the problem.

## Description of Troubleshooting Approach you started with and the steps you took
* Right away I noticed that one of my wires has the red triangles above them. I still decided to start by dividing and conquering just because I don’t think in a real life scenario there would be those red triangles. 
> * Ping from Foster Laptop to CNCS Router: Successful
> * Double checked Foster Laptop’s config and the CNCS Router config on the Fa0/0 interface because that is the interface that was connected to the Foster Switch: No problems found
> * Ping from Skiff Laptop to CNCS Router: Failed
> * Double checked Skiff Laptop’s config and the CNCS Router config on the Fa0/1 interface because that is the interface that was connected to the Foster Switch: There was no IPv4 address put in for the Fa0/1 interface. 
> * I put in 192.168.1.1 for the IPv4 address 
> * I tried to ping from Skiff laptop to the CNCS router again: Failed
> * I went back to the Router and turned on the Fa0/1 interface. 
> * I tried to ping from Skiff laptop to the CNCS router again: Successful
* I tried to ping from Foster Laptop to Skiff laptop: Successful

## Description of any issues you encountered, mistakes you made, whether another approach would have been better and/or did you combine methods
I didn’t run into any issues with this challenge either. I’m not sure if another approach would have worked better. I liked dividing and conquering because it helped me narrow down where the problem could have come from and then I can check the config on that side. With a bigger network dividing and conquering wouldn’t be enough to super narrow down where the problem is coming from, so for a bigger network I could see combining divide and conquer with following the path to figure out where the broken link is. One mistake I almost made in this lab was thinking that me putting the IPv4 address in wasn’t enough to fix the network but really it was I just also had to turn on the interface.

## Screenshot of successful ping between Foster Laptop and Skiff Laptop

<img width="691" alt="Screenshot 2025-04-12 at 5 36 43 PM" src="https://github.com/user-attachments/assets/f50b70c2-6dd6-4dee-a6a2-233b796b9535" />

***

# Challenge 3: 
PC0, PC1, PC2, PC3 should all be able to ping PC4. Pick one of the Troubleshooting Methods to start troubleshooting. Take notes of what you try. Solve the problem.

## Description of Troubleshooting Approach you started with and the steps your took
* I started with a divide and conquer approach and also I guess it could be considered following the path. 
> * Ping PC0 to Router: Failed
> * Ping PC1 to Router: Failed
> * Ping PC2 to Router: Failed
> * Ping PC3 to Router: Failed
> * Ping Router to PC4/PC4 to Router: Failed
* So the problem is on both sides. So I started with examining the Router’s configuration and making sure that everything was turned on and that the interfaces matched with the PC’s default gateways.
> * Fa0/0: 10.10.10.1 which is the interface that the 20.20.20.0/24 network is connected to. 
> * Fa0/1 20.20.20.1 which is the interface that the 10.10.10.0/24 network is connected to. 
> * All of the PCs in the 10.10.10.0/24 network had 10.10.10.1 as their default gateway and appropriate IP addresses in their network. 
> * I rewired from the 10.10.10.0 switch to the CNCS router 0/1 port. 
> * I rewired from the 20.20.20.0 switch to the CNCS router 0/0 port. 
* Ping from PC0 to PC4: Failed
* I’m going to start my following the path again to see if the problem is still in the same place: 
> * Ping PC0 to Router: Successful
> * Ping PC1 to Router: Successful
> * Ping PC2 to Router: Successful
> * Ping PC3 to Router: Successful
> * Ping Router to PC4/PC4 to Router: Successful
* Because both sides were successful I’m going to try pinging across again. I think I might not have given enough time: 
* * Ping from PC0-PC4: Successful
* * Ping from PC1-PC4: Successful
* * Ping from PC2-PC4: Successful
* * Ping from PC3-PC4: Successful


