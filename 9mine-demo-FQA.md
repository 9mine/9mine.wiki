9mine demo FQA (FREQUENTLY QUESTIONED ANSWERS)

### 1. [I want to try](#i-want-to-try)
### 2. [What is 9mine](#what-is-9mine)
### 3. [What is 9minegrid]

  3.1 [Arch](#9minegrid-arch)
       
     # 3.1.1 registry
  
     # 3.1.2 user registry
  
     # 3.1.3 gridfiles     

   ## 3.2 Kubernetes
 
     3.2.1 helm charts

   3.3 puff.a-b.xyz

4. User namespaces

   4.1 Inferno namespace

   4.2 9front namespace

5. Feature list

   5.1 [Registry ](https://youtu.be/BxfSDycasUM) 

   5.2 Console

   5.3 Read/Write

   5.4 Whereis

   5.5 Cd 

   5.6 Man pages

   5.7 Copy 

   5.8 Mv

6. Limitations

   6.1 Blocking I/O operations
  
   6.2 No auth

7. Use 9mine at localhost
   
   7.1 Install 9mine 

   7.2 Install 9minegrid

8. Feedback
   
   8.1 Github issue flow
   
   8.2 I want to contribute!

***
  
# I want to try


Just install minetest client [in any way convenient for you](https://www.minetest.net/downloads/), the client is available for Win/OSX/Linux/BSD platforms, and connect to the **demo.metacoma.io:30000** server. That's all!

# What is 9mine

9mine is a [minetest module](https://wiki.minetest.net/Mods), written in [lua programming language](http://www.lua.org/about.html), that uses [lua9p library](https://github.com/iru-/lua9p/) to connect to remote [9p](http://9p.cat-v.org/) [fileservers](http://doc.cat-v.org/plan_9/4th_edition/papers/net/) over TCP protocol. 

9mine provides basic graphical tools and mechanisms for interacting with 9p world, like attach remote filesystem, create, write, read files and directories, [ndb/registry](http://man.cat-v.org/inferno/4/registry) browser and [read manuals](http://man.cat-v.org/)

# 9minegrid arch

![9minegrid arch](https://i.imgur.com/R9X5F6b.png)
