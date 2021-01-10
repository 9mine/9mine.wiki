9mine demo FQA (FREQUENTLY QUESTIONED ANSWERS)

![](https://i.imgur.com/ME8uskN.png)
### 0. [Intro](#intro)
### 1. [I want to try](#i-want-to-try)
### 2. [What is 9mine](#what-is-9mine)
### 3. [What is 9minegrid](#what-is-9minegrid)

### 3.1 [Architecture](#9minegrid-architecture)
       
### 3.1.1 registry
  
### 3.1.2 user registry
  
### 3.1.3 gridfiles     

### 3.2 Kubernetes
 
### 3.2.1 helm charts

   3.3 puff.a-b.xyz

### 4. [User namespaces](#9mine-user-namespace) 

   4.1 Inferno namespace

   4.2 9front namespace

### 4.3 cmdchan

### 5. Feature list

### 5.1 [Registry browser](#registry-browser) 

### 5.2 [Execute shell commands](#execute-shell-commands)

### 5.3 [File I/O operations](#file-io-operations)

### 5.4 [Whereis tool](#whereis-tool)

### 5.5 [Change directory](#change-directory)

### 5.6 [Reading man pages](#reading-man-pages)

### 5.7 [Copy](#copy)

### 5.8 [Move](#move)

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

# Intro

Greetings!

For half of the year, our small team was working on research project 9mine, and finally, we've reached the point, when we can share with you our intermediate results!

The current state of 9mine - it's a deep Proof of Concept stage, but at this moment the basic stuff works. We really want you to try it and give us your feedback

_**But before continuing, we must warn you:**_

1. Don't store IMPORTANT data in 9mine. The user-data will be erased on every 9minegrid restart, this can happen at any time because 9mine is in the active stage of development and we often fix critical problems
2. Don't use passwords and other sensitive data in 9mine, at this moment, 9mine does not use encrypted data channels between client and server, all data is transmitted in PLAIN TEXT(!!!)
3. Please, don't hack our public services and servers, we don't have any security protection.
4. If the server suddenly crashes with an error, please wait 2-3 minutes and log in again - the server restarts automatically.

  
# I want to try


Just install minetest client [in any way convenient for you](https://www.minetest.net/downloads/), the client is available for Win/OSX/Linux/BSD platforms, and connect to the **demo.metacoma.io:30000** server. That's all!

# What is 9mine

9mine is a [minetest module](https://wiki.minetest.net/Mods), written in [lua programming language](http://www.lua.org/about.html), that uses [lua9p library](https://github.com/iru-/lua9p/) to connect to remote [9p](http://9p.cat-v.org/) [fileservers](http://doc.cat-v.org/plan_9/4th_edition/papers/net/) over TCP protocol. 

9mine provides basic graphical tools and mechanisms for interacting with 9p world, like attach remote filesystem, create, write, read files and directories, [ndb/registry](http://man.cat-v.org/inferno/4/registry) browser and [read manuals](http://man.cat-v.org/)


# What is 9minegrid

# 9minegrid architecture
![9minegrid arch](https://i.imgur.com/R9X5F6b.png)

# 9mine user namespace




```
# ------ How to create account in 9mine 

# First of all mount registry to obtain newuser fileserver

; mount -A tcp!registry.dev.metacoma.io!30100 /mnt/registry 

# Then, get address for newuser fileserver

; ndb/regquery description 'user management' 
tcp!user.dev.metacoma.io!30101 description 'user management'

# Okay, let's mount this fileserver
; mkdir /n/tcp!user.dev.metacoma.io!30101
; mount -A tcp!user.dev.metacoma.io!30101 /n/tcp!user.dev.metacoma.io!30101
; cd /n/tcp!user.dev.metacoma.io!30101
; ls
user

# Cool! Now, we are ready to create 9mine account, just echo -n your_username to user file
; echo -n alice >> user

# Now, you can check how it's going
; cat user

# And then your personal namespace is ready and you can obtain 9p fileserver address from registry with using ndb/regquery

; ndb/regquery user alice
tcp!alice.users.dev.metacoma.io!30102 user alice

; mount -A tcp!alice.users.dev.metacoma.io!30102 /n/9mine

That's it!
```

# Registry browser

_Click to watch the video_

[![registry browser](https://img.youtube.com/vi/BxfSDycasUM/0.jpg)](https://youtu.be/BxfSDycasUM)

# Execute shell commands

_Click to watch the video_

[![execute shell commands](https://img.youtube.com/vi/Dij_8cabiuk/0.jpg)](https://youtu.be/Dij_8cabiuk)

# File IO operations

_Click to watch the video_

[![file i/o operations](https://img.youtube.com/vi/G6STDcJwY5w/0.jpg)](https://youtu.be/G6STDcJwY5w)

# Whereis Tool
_Click to watch the video_

[![whereis tool](https://img.youtube.com/vi/9WdsyV7rMGA/0.jpg)](https://youtu.be/9WdsyV7rMGA)


# Change directory 
_Click to watch the video_

[![change directory](https://img.youtube.com/vi/9cImbCQHH7k/0.jpg)](https://youtu.be/9cImbCQHH7k)


# Reading man pages
_Click to watch the video_

[![reading manuals](https://img.youtube.com/vi/3IgiMnMyFfs/0.jpg)](https://youtu.be/3IgiMnMyFfs)

# Copy
_Click to watch the video_

[![copy](https://img.youtube.com/vi/HN5oSXqCk6A/0.jpg)](https://youtu.be/HN5oSXqCk6A)

# Move
_Click to watch the video_

[![move](https://img.youtube.com/vi/p_Lw2uuyJHg/0.jpg)](https://youtu.be/p_Lw2uuyJHg)


