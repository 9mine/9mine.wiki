9mine demo FQA (FREQUENTLY QUESTIONED ANSWERS)

![](https://i.ibb.co/PTMPqBH/9mine-propaganda.png)

### 0. [Hello!](#hello)
### 1. [Try it out](#try-it-out)
### 2. [What is 9mine?](#what-is-9mine)
### 3. [What is 9minegrid?](#what-is-9minegrid)
### 3.1 [Architecture](#9minegrid-architecture)
### 3.2 [Public registry of registries](#public-registry-of-registries)
### 3.3 [Grid user registry](#9minegrid-user-registry)
### 3.4 [User platforms/namespaces](#9minegrid-user-platforms)
### 3.4.1 [Cmdchan](#cmdchan)
### 3.4.2 [Inferno-based home platform](#inferno-platforms)
### 3.4.3 [9front-based home platform](#9front-platforms)
### 4. [Execfuse-jinja2](#execfuse-jinja2)
### 5. [Feature list](#9mine-feature-list)
### 5.1 [Registry browser](#registry-browser) 
### 5.2 [Execute shell commands](#execute-shell-commands)
### 5.3 [File I/O operations](#file-io-operations)
### 5.4 [Whereis tool](#whereis-tool)
### 5.5 [Change directory](#change-directory)
### 5.6 [Reading man pages](#reading-man-pages)
### 5.7 [Copy](#copy)
### 5.8 [Move](#move)
### 6. [Limitations](#Limitations)
### 7. [Feedback](#feedback)
### 7.1 [I want to contribute!](#i-want-to-contribute)
### 8. [Acknowledgements](#acknowledgements)

***

# Hello!

After half a year of working on a research project we've called 9mine we reached the point where we want to share some of our results with you.

9mine is in a deep proof of concept stage but the basic functionality is there and works well enough that we'd like more people to play with it and provide feedback to help us direct our future work.

Before continuing **we must warn you** of the caveats that you should be aware of prior to interacting with 9mine:

1. Don't use 9mine to store important data as all data goes away after a restart of our services -- which happens all the time during development.
2. Don't use 9mine to store or use sensitive data such as passwords, since most of our data channels aren't encrypted at the moment.
3. If you witness a server crashing, please wait 2-3 minutes for the server to restart and try to log in again.
4. Finally, we kindly ask you not to meddle with our public services.

We hope you have a fun experience.

# Try it out

All you need to connect to connect to our demo server `demo.metacoma.io:30000` is a minetest client, available for [download](https://www.minetest.net/downloads/) and installation on all of the major platforms.

# What is 9mine

9mine is a research project with the goal of providing a visual environment for collaborative interaction with entities living in the 9p universe. The basic toolset provides familiar operations on files and trees, like mounting remote file trees, creating and removing files, and reading and writing (editing) their contents. This may not sound like much, but with the appropriate file servers the possibilities are almost endless. The basic tools are complemented with a convenient [service registry browser](http://man.cat-v.org/inferno/4/registry), a manual page reader, and many more to come.

Technically, 9mine is a [minetest game](https://wiki.minetest.net/Mods) written in Lua programming language. It uses [9p2000](http://9p.cat-v.org/) protocol through the [lua9p library](https://github.com/iru-/lua9p/) for connecting to and interacting with many 9p services, with the internal file world represented by the [graphviz](https://graphviz.org/) library.

![](https://i.imgur.com/Kk51qmG.jpg)

# What is 9minegrid

The infrastructural core of our solution is made up of the Inferno and 9front operating systems, using Kubernetes as a deployment platform.

9minegrid is our public 9p grid specially created for public access and demo purposes. It consists of a dynamic set of Inferno instances running inside Docker containers running inside Kubernetes pods, and a single shared 9front instance running in its own virtual machine.

Many different services are provided, some of which are directly visible and usable by users, while others form different parts of the backend.

Most important service is the one providing on-demand namespaces for 9mine users. A namespace is a base working environment based on either Inferno or 9front operating systems which provides the ability to run arbitrary shell commands from within that namespace. This functionality is provided by the so-called `cmdchan` interface. Users can select between either of these environments as their home platform, depending on where they feel more comfortable.

User namespaces (represented as 9p services) are enumerated by an internal 9p service registry. Another registry is used to enumerate various other public services that 9mine users can mount and use. Some of these services are offered by the 9minegrid itself while others are hosted externally by many different people and organizations.

Some examples of 9minegrid services include:

1. Gridfiles — a storage server for 9minegrid files,
2. Manualfs — a server of preformatted Inferno manual pages,
3. User management file server — a driver used to create users' namespaces

Some examples of external and services include:

1. RFC file server — providing reading access to RFC documents,
2. [TODO add some more interesting ones]

# 9minegrid architecture

As we said above, most of the 9minegrid services are running inside Inferno emulator instances running inside Docker running inside Kubernetes pods. Additionally, the 9front namespaces are provided by a separate 9front machine.

We are using `helm` for deployment of core 9minegrid services.
The helm charts can be found in our [charts](https://github.com/9mine/charts) repository.

A commit in the charts repository will trigger a [release pipeline](https://github.com/9mine/charts/blob/main/.github/workflows/release.yaml) that builds and publishes the helm repo to a [github pages site](https://9mine.github.io/charts)

[9minegrid-infra](https://github.com/9mine/9minegrid-infra) repository contains helm values for helm deployment charts.

The full 9minegrid deployment procedure looks like:

```bash
$ helm repo add 9mine https://9mine.github.io/charts
$ helm repo update
# install global registry
$ helm upgrade --install registry 9mine/inferno --version 0.4.1 -f registry.yml
# install user registry
$ helm upgrade --install user-registry 9mine/inferno --version 0.4.1 -f user-registry.yml
# install gridfiles
$ helm upgrade --install gridfiles 9mine/inferno --version 0.4.2 -f ./gridfiles.yml
# install manuals
$ helm upgrade --install manuals 9mine/inferno --version 0.4.3 -f ./manuals.yml
# install minetest server with 9mine mod
$ helm upgrade --install minetest 9mine/minetest --version 0.2.1 -f ./minetest.yml
```

All Docker images we use are available on the Docker Hub: [https://hub.docker.com/u/9mine](https://hub.docker.com/u/9mine)

![9minegrid arch](https://i.imgur.com/R9X5F6b.png)

# Public registry of registries

In order to simplify the introduction into the amazing 9p world, we made a public registry of registries or "meta registry" that contains a list of all 9p public fileservers (without authentication) 

The registry is based on [ndb/registry(4)](http://man.cat-v.org/inferno/4/registry) inferno tool and you can easily mount it straight form 9front/inferno

```
; mount -A tcp!registry.demo.metacoma.io!30099 /mnt/registry
```
And then you have able to get a list of public 9p fileserver
```
; cat /mnt/registry/index
tcp!registry.demo.metacoma.io!30099 icon https://avatars0.githubusercontent.com/u/5146707?s=460&u=e6f304251aeaf8e719f6f1a41cc536f89aba317f&v=4 description 'Global registry' contact 9mine type registry
tcp!registry.demo.metacoma.io!30100 icon https://avatars0.githubusercontent.com/u/5146707?s=460&u=e6f304251aeaf8e719f6f1a41cc536f89aba317f&v=4 description '9mine user registry' contact 9mine type registry
tcp!registry.9gridchan.org!6675 icon https://safebytes.com/wp-content/uploads/2017/02/registry-icon.jpg description '9gridchan registry' contact mycroftiv type registry
tcp!registry.9gridchan.org!7675 icon https://camo.githubusercontent.com/3f0e8eeb989a431168db50524198fddd4b31c25dbc88f8a3d66090bd0b6096b4/68747470733a2f2f7777772e646f636b65722e636f6d2f73697465732f64656661756c742f66696c65732f6f79737465722d72656769737472792d332e706e67 description '9gridchan public registry' contact mycroftiv type registry
tcp!docs.a-b.xyz!909 icon https://image.flaticon.com/icons/png/512/2415/2415130.png description docs contact kvik type fileserver
tcp!oat.nine.sirjofri.de!564 icon http://oat.nine.sirjofri.de/share.png description 'sirjofri fileserver' contact sirjofri type fileserver
tcp!ftrv.se!564 icon https://pbs.twimg.com/media/DfQ5r3GW0AAwqQj.png:larg description 'sigrid fileserver' contact sigrid type fileserver
tcp!9p.io!564 icon https://pspodcasting.net/dan/blog/2019/images/bunny_white.png description 9p.io contact 9p.io type fileserver
tcp!postnix.pw!564 icon https://avatars2.githubusercontent.com/u/1994498?s=460&u=b518fec9fae7d02f3d12028f1c7ec8aa7bf9cdb9&v=4 description postnix contact henesy type fileserver
tcp!postnix.pw!626 icon https://avatars2.githubusercontent.com/u/1994498?s=460&u=b518fec9fae7d02f3d12028f1c7ec8aa7bf9cdb9&v=4 description 'Audio manuals' contact henesy type fileserver
tcp!postnix.pw!465 icon https://avatars2.githubusercontent.com/u/1994498?s=460&u=b518fec9fae7d02f3d12028f1c7ec8aa7bf9cdb9&v=4 description 'The web mirrors of misc (9) projects' contact henesy type fileserver
tcp!contrib.9front.org!564 icon http://iwp9.org/glenda.png description contrib contact 9front type fileserver
tcp!9front.org!7734 icon http://iwp9.org/glenda.png description contrib contact 9front type fileserver
tcp!coeus.antares-labs.eu!65009 icon http://iwp9.org/glenda.png description gridbiblia contact gridbiblia type fileserver
tcp!kamalatta.ddnss.de!999 icon https://photos.smugmug.com/PAGES/Webitems/i-D574vN4/1/739083c8/L/STOCK_IMAGES-1-L.png description guestbook contact kamalatta type fileserver
tcp!kamalatta.ddnss.de!9997 icon https://www.pngfind.com/pngs/m/285-2855578_png-file-svg-icon-chat-png-transparent-png.png description chat contact kamalatta type fileserver
```

Also, you can use [ndb/regqery(4)](http://man.cat-v.org/inferno/4/registry) tool to filter that list, for example, let's find the 9p fileservers with type "registry" 
```shell
; ndb/regquery -n type registry
tcp!registry.demo.metacoma.io!30099
tcp!registry.demo.metacoma.io!30100
tcp!registry.9gridchan.org!6675
tcp!registry.9gridchan.org!7675
```

# 9minegrid user registry

User registry is a public registry, listen on `tcp!registry.demo.metacoma.io:30100`, this registry contains a list of 9minegrid users namespaces.

Using user-registry, 9minegrid determines which 9p namespace belongs to which user.

For example, the following commands executed when user `alice` connects to the 9minegrid first time
```sh
# mount registry
; mount -A tcp!registry.demo.metacoma.io!30100 /mnt/registry
; cat /mnt/registry/index
tcp!user.demo.metacoma.io!30101 description 'user management'
tcp!alicen3.users.demo.metacoma.io!30102 user alicen3
tcp!9front.demo.metacoma.io!40006 is sashko mountpoint unknown service exportfs sys puff
tcp!9front.demo.metacoma.io!40007 is alicsn mountpoint unknown service exportfs sys puff
tcp!manuals.demo.metacoma.io!30088 description manuals
tcp!alicsn.users.demo.metacoma.io!30103 user alicsn
tcp!9front.demo.metacoma.io!40008 is arch mountpoint unknown service exportfs sys puff
tcp!arch.users.demo.metacoma.io!30104 user arch
tcp!9front.demo.metacoma.io!40009 is bc2 mountpoint unknown service exportfs sys puff
tcp!alice.users.demo.metacoma.io!30105 user alice
# find 9p namespace for user alice
; ndb/regquery -n user alice
tcp!alice.users.demo.metacoma.io!30105
```


# 9minegrid user platforms
![](https://i.imgur.com/ME8uskN.png)

At the first login, each user is offered a choice in what OS he wants to use as a home platform, at this moment 9minegrid support only two namespaces types - 9front and inferno.

The terms `home platform`/`home 9p namespace` should be understood as public 9p fileservers with "special" `cmdchan` fileserver and hosted on 9minegrid side without authentication. 

After the user selected the type of home platform, 9mine minetest server-side mod will perform the following actions

First of all, 9mine server-side connect to user-registry to find `user management` 9p fileserver
```shell
# mount
; mount -A tcp!registry.demo.metacoma.io!30100 /n/9minegrid/user-registry
# and find user management fileserver
; ndb/regquery -n user management
tcp!user.demo.metacoma.io!30101
```
Then, connect user management fileserver
```shell
; mount -A tcp!user.demo.metacoma.io!30101 /n/9minegrid/user
; ls -ltr /n/9minegrid/user
--rw-rw---- M 16 root root 0 Dec 17 11:05 /n/9minegrid/user/9front
--rw-rw---- M 16 root root 0 Dec 17 11:05 /n/9minegrid/user/user
```

Let's assume that user `alice` has  selected inferno platform, it leads to that 9mine minetest server-side mod will write `alice` username to `/n/9minegrid/user/user` file, and then `alice` 9p namespace will appear in user-registry, and it can be found using ndb/registry grid tool with `user alice` filter

In shell commmands it's looks like:
```shell
; echo -n alice >> /n/9minegrid/user/user
; ndb/reguqery -n user alice
tcp!alice.users.demo.metacoma.io!30105
```

In the case when the user (`bob` for example) has selected 9front-based home platform, then 9mine serverside module will perform the same actions with `/n/9mindgrid/user/9front` file and ndb/regquery(4) filter will be changed to to `is bob`

```shell
; echo -n bob >> /n/9minegrid/user/9front
; ndb/reguqery -n is bob
tcp!9front.demo.metacoma.io!40011 
```

Also, you can mount these fileservers on your local workstation too!
```shell
; mount -A tcp!alice.users.demo.metacoma.io!30105 /n/9minegrid/users/alice
; mount -A tcp!9front.demo.metacoma.io!40011 /n/9minegrid/users/bob
;
```

# Cmdchan

cmdchan fileserver originally was created to provide the ability to run shell commands inside 9minegrid user namespaces without using [rcpu(1)](http://man.cat-v.org/9front/1/rcpu) or [rstyxd(8)](http://man.cat-v.org/inferno/8/rstyxd) programs

Inferno implementations is a bit ugly and based on file2chan utility
``` shell
CMD_CHAN_DIR = /n/cmdchan/chan
test -d $CMD_CHAN_DIR || mkdir -p $CMD_CHAN_DIR
output_file := /n/cmdchan/tmp_output_file
# add cmdchan
file2chan $CMD_CHAN_DIR^/cmd {
 if {~ ${rget offset} 0} {
   cat $output_file | putrdata
   rm $output_file
 } {
   rread ''
 }
} {
  sh -n -c ${rget data} >$output_file >>[2]$output_file
}
```
Cmdchan implementation for 9front uses [mq](http://src.a-b.xyz/mq) (thank again to [@okvik](https://github.com/okvik) kvik) 
```shell
NAME=$1
SESSION=cmdchan-$NAME
      
CMDCHAN_ROOT = /n/cmdchan/
     
      
cd /usr/glenda/mq
./mq -s $SESSION
mount -c /srv/$SESSION /n/$SESSION
      
rm -rf $CMDCHAN_ROOT
ramfs -m $CMDCHAN_ROOT
mkdir -p $CMDCHAN_ROOT/chan
CMDCHAN_IN = $CMDCHAN_ROOT/chan/cmd
mkdir -p /n/$SESSION/rc
touch /n/$SESSION/rc/fd0 $CMDCHAN_IN
      
rc -i < /n/$SESSION/rc/fd0 &
      
bind /n/$SESSION/rc/fd0 $CMDCHAN_IN
```

Let's take a looks at how it works with alice (inferno) and bob (9front) home namespaces

```shell
# alice
; mount -A tcp!alice.users.demo.metacoma.io!30105 /n/9minegrid/users/alice
; echo 'echo this command will be executed in inferno shell >> /n/cmdchan/output' >> /n/9minegrid/users/alice/n/cmdchan/chan/cmd
; cat /n/9minegrid/users/alice/n/cmdchan/output
this command will be executed in inferno shell
# bob 
; mount -A tcp!9front.demo.metacoma.io!40014 /n/9minegrid/users/bob
; echo 'echo this command will be executed in 9front rc shell >> /n/cmdchan/output' >> /n/9minegrid/users/bob/n/cmdchan/chan/cmd
; cat /n/9minegrid/users/bob/n/cmdchan/output
this command will be executed in 9front rc shell
```

How it looks in 9mine. _Click to watch the video_

[![minetest console](https://img.youtube.com/vi/GQvHky-NoCM/0.jpg)](https://youtu.be/GQvHky-NoCM)

# Inferno platforms

Let's take a look at what happens when 9mine write username to 'user' file

As described in [9minegrid user platforms](#9minegrid-user-platforms) chapter, the inferno platforms were created by writing a username to  `/n/9minegrid/user/user` file.

Let's look at it in more detail
```shell
# mount user management filesystem
; mount -A tcp!registry.demo.metacoma.io!30099 /mnt/registry
; ndb/regquery -n user management
tcp!user.demo.metacoma.io!30101 
; mount -A tcp!user.demo.metacoma.io!30101 /n/9minegrid/user
; echo -n alice >> /n/9minegrid/user/user
```
`/n/9minegrid/user/user` file served by [sh-file2chan(1)](http://man.postnix.pw/inferno-oS/1/sh-file2chan) application, that handle "write" operations and execute `os /usr/inferno-os/9mine/newuser.sh` bash script

```shell
file2chan $CMD_CHAN_DIR^/user {
 if {~ ${rget offset} 0} {
 # ...
} {
  os /bin/sh /usr/inferno-os/9mine/newuser.sh ${rget data} >$output_file >>[2]$output_file 
}
```
[`/usr/inferno-os/9mine/newuser.sh`](https://github.com/9mine/9minegrid-infra/blob/master/gridfiles.yml#L82) creates a new file tree, finds a free TCP port to export] 9p filesystem, and starts a new instance of linux inferno emulator. As you can remember, all these actions happen in docker container, inside kubernetes pod.

```shell
# create a file tree 
mkdir -p ${USER_ROOT}
cd ${USER_ROOT}
mkdir -p net dev prog chan fd env mnt
cp -r ${INFERNO_ROOT}/lib ${INFERNO_ROOT}/dis .
# ....
# find a free TCP port
DEFAULT_TCP_PORT=30103
TCP_PORT=`netstat -nlp | awk '/:30[12].. / {print $4}' | sort -r | awk -F: '{print $NF+1; exit}'`
# .... 
# export filesystem and register 9p fileserver in user-registry at tcp!registry.demo.metacoma.io!30099
grid/reglisten -A -r user $USERNAME 'tcp!*!'^$PORT { export / & }
# ....
# start new inferno emulator
/usr/bin/emu-g -r $USER_ROOT < /dev/null > /dev/null &
```
Also, the full workflow you can find here
https://github.com/9mine/9minegrid-infra/blob/055cd293a993b5d9850e29a87c2e9b8c0b6714d8/user-registry.yml#L66

# 9front platforms

Let's take a look at what happens when 9minegrid user has selected 9front os as the home platform.

```
; echo -n bob >> /n/9minegrid/user/9front
```

`/n/9minegrid/user/9front` file served by [sh-file2chan(1)](http://man.postnix.pw/inferno-oS/1/sh-file2chan) application and execute [drawterm](https://code.9front.org/hg/drawterm) for create a new 9front namespace.

Thanks for [@Tevo45](https://github.com/Tevo45), he provides a [patch](https://github.com/9mine/inferno-os/commit/5b877f0b69b7a95c7d326133382d26dafecdb73b) to compile [drawterm](https://code.9front.org/hg/drawterm) for Linux without GUI dependencies. 

The drawterm command looks like
```shell
export CPU_HOST=9front.demo.metacoma.io
export GRIDFILES='tcp!files.demo.metacoma.io!30098
echo $CPU_PASSWORD | drawterm -G -h $CPU_HOST -a $CPU_HOST -u $CPU_USER -c "      # connect to 9front.demo.metacoma.io and authenticate under $CPU_USER
  rm /srv/$GRIDFILES; 
  9fs $GRIDFILES /n/gridfiles;                                                    # mount tcp!file.demo.metacoma.io!30098
  auth/newns -n /n/gridfiles/9mine/files/9front/9mine.ns rc -c '                  # create new ns 
    echo rc start;              
    rm /srv/$GRIDFILES; 
    9fs $GRIDFILES /n/gridfiles;                                                  # mount gridfiles inside new ns 
    . /n/gridfiles/9mine/files/9front/newuser.rc $USERNAME;                       # execute rc ns entrypoint script
    echo rc-end
  '
" &
```
The [`/n/gridfiles/9mine/files/9front/newuser.rc`](https://github.com/9mine/9minegrid-infra/blob/master/gridfiles.yml#L82) rc script is used for configure the new namespace, find free TCP port to export 9p fileserver, and registrer it in user-registry at `tcp!registry.demo.metacoma.io!30099` using 9front implementation of [gridlisten1](http://wiki.9gridchan.org/gridlisten1/index.html) by [@microftiv](http://wiki.9gridchan.org/Mycroftiv_dev_notes/index.html)

```shell
MIN_PORT=40000
MAX_PORT=50000
      
PORT=`{netstat -n | awk -v 'MIN_PORT='$MIN_PORT -v 'MAX_PORT='$MAX_PORT '/Listen/ && ($5 >= MIN_PORT && $5 <= MAX_PORT) { print $5 }' | sort -rn | awk -v 'MIN_PORT='$MIN_PORT 'BEGIN { port = MIN_PORT} { port = $0 + 1; exit } END { print port }'}
      
rm /srv/registry.demo.metacoma.io!30100 /srv/tcp!root.9gridchan.org!564
9fs tcp!registry.demo.metacoma.io!30100 /mnt/registry
9fs tcp!root.9gridchan.org!564 /n/gridfs/
myip=9front.demo.metacoma.io
/n/gridfs/amd64/bin/gridlisten1 -d $NAME -tv 'tcp!*!'$PORT exportfs -r / &
```

[`/n/gridfiles/9mine/files/9front/9mine.ns`](https://github.com/9mine/9minegrid-infra/blob/a741a31ffbe6e319c52bf59a2415b86b55bd1e41/gridfiles.yml#L46) is a typical 9front namespace
```shell
bind  /root /root
mount -aC '#s/boot' /root
bind  / /
bind -a /root /
mount -a '#s/boot' /
bind -c #s /srv
bind  '#c' /dev
bind  '#d' /fd
bind -c '#e' /env
bind  '#p' /proc
bind  '#σ' /shr
bind -a '#¤' /dev
bind -a '#¶' /dev
bind  /mnt /mnt
mount -b '#s/factotum' /mnt
bind  /n /n
mount -a '#s/slashn' /n
mount -a '#s/slashmnt' /mnt
bind  /mnt/exportfs /mnt/exportfs
mount -a '#s/mntexport' /mnt/exportfs
bind  /amd64/bin /bin
bind -a /rc/bin /bin
bind  /net /net
bind -a '#l' /net
bind -a '#I' /net
mount -a '#s/cs' /net
mount -a '#s/dns' /net
```

# execfuse-jinja2

[Execfuse-jinja2](https://github.com/9mine/execfuse-jinja2) is a tool that provided the ability to prototype and deploy in 9minegrid abstract filesystems in record time.

Execfuse-jinja2 based on [vi/execfuse](https://github.com/vi/execfuse) fuse file system, and jinja2 template engine, and very similiar for 9front [execfs](http://felloff.net/usr/cinap_lenrek/execfs.tgz) 

For example, here is the [fs definition](https://github.com/9mine/9mine-periodic-table/blob/1f02c0edb098a7b0c8e713e74073b8c2efe6f028/values.yaml#L34) for the periodic table.

```yaml
  fs:
    "/":                                                    
      cache: 3600 #in second
      readdir: 
        sh: |
          lynx -nonumbers -dump -width 256 https://en.wikipedia.org/wiki/List_of_chemical_elements | grep -E '^   [0-9]+ [A-Z]' | awk '{print $2}'
        lua: print(".readdir.lua /")
      getattr: 
        sh: *dir
        lua: print(".getattr.lua /")
      "/[A-Za-z]+": #                                           # /<element_name>
        cache: 3600000 #in second
        name: element_name
        getattr: 
          sh: *dir
          lua: print(".getattr.lua /<element_name>")
        readdir: 
          list:
            - name
            - density
            - melt
            - number
            - period
            - phase
            - image
          lua: print(".readdir.lua /<element_name>")
  
        "/image":
          cache: 9600 # in seconds
          read_file: 
            sh: |
              curl https://www.inorganicventures.com/pub/media/inorganicperiodictable/elements/${element_name} | convert gif:- png:-
            lua: print(".read_file.lua /<element_name>/<property>")
          getattr: 
            sh: *file
            lua: | 
              texture.download_from_9p(platform.conn.attachment, entry.path .. "/image", element_name .. ".png")
              texture.set_texture(entity, element_name .. ".png", "cube")
              minetest.chat_send_all("loaded")  
        "/[a-z]+":	
          <<: *is_file	
          cache: 9600 # in seconds	
          name: element_property	
          read_file: 	
            sh: |
              curl https://raw.githubusercontent.com/Bowserinator/Periodic-Table-JSON/master/periodic-table-lookup.json | jq -r '.[] |                 select(.symbol? and .symbol == "'${element_name}'").'${element_property}
```

And how it looks in 9minegrid:

[![peridoic table](https://img.youtube.com/vi/MK2u67K0u2g/0.jpg)](https://youtu.be/MK2u67K0u2g)

Other examples 

Kubernetes 

[![kubernetes](https://img.youtube.com/vi/HFgZQHYZGTo/0.jpg)](https://youtu.be/HFgZQHYZGTo)

[Yandex cloud](https://github.com/9mine/9mine-yandex-cloud-fs/blob/main/values.yml) 

[![yandex cloud](https://img.youtube.com/vi/PBNKzulPxl0/0.jpg)](https://youtu.be/PBNKzulPxl0) 

[Serverless (sls) framework](https://github.com/9mine/9mine-serverless-fs/blob/master/values.yaml)

# 9mine feature list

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

# Limitations

* Blocking I/O network operations. 

  Github Issue [#76](https://github.com/9mine/9mine/issues/76)

* 9p authentication/authorization is doesn't support 

  Github issue [#7](https://github.com/iru-/lua9p/issues/7)

* Minetest doesn't support draw the lines between nodes/entities.

  Github issue [#10593](https://github.com/minetest/minetest/issues/10593)

  PR in WIP state [#1069](https://github.com/minetest/minetest/pull/10619)

* Can't load dynamic minetest entities in runtime.

  9mine provides the ability to load Lua code from remote 9p fileserver, but minetest doesn't support register new entities in the runtime.
   
  Github issue [#10347](https://github.com/minetest/minetest/issues/10347#issuecomment-683320039)
  
# Feedback

One of the main goals it collecting feedback from users.

If you have any questions, feature requests, ideas, or you are faced with a bug, feel free to create the new github issue inside [9mine/9mine repository](https://github.com/9mine/9mine/issues).

Also, we have discord room `#9mine` in  `#9fans` discord: https://discord.gg/CNfmukrP45

# I want to contribute
O yeah! Cool



# Acknowledgements

* [dievri](https://github.com/dievri)
* [kvik](http://a-b.xyz/)
* [mycroftiv](http://9gridchan.org/)
* [henesy](https://seh.dev/)
* [sigrid](https://ftrv.se/_about)
* [sirjofri](https://sirjofri.de/)
* [iru-](https://github.com/iru-)
* [vi](https://github.com/vi)
