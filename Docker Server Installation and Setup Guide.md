The Docker Server (*dockerServer.zip*) works to combine esProc cluster and Docker to bring in efficient computations, and reasonable resource allocation and management. 

After successfully logging onto Docker through esProc’s **Docker login**, both Docker container and esProc service will be started up. Then you can call the splx file at the Client side to perform computation. 
Before the login, you need to first <a href="http://download.raqsoft.com.cn/esproc/dockerServer/dockerServer.zip" target="_blank">download</a>, install and set up the Docker Server.

## Installation directions

### Step1: Install esProc mirror

Import esProc mirror, like

docker load -i esproc.tar

Note: Refer to <a href="https://c.scudata.com/article/1736088218344#toc_h1_10" target="_self">About package directory for creating a custom Docker image</a> for information about the package directory for creating a custom Docker image. 


### Step 2: Install and set up Docker Server

dockerServer is responsible for management of user login, and Docker container startup and exit.

Download and decompress <a href="http://download.raqsoft.com.cn/esproc/dockerServer/dockerServer.zip" target="_blank">dockerServer.zip</a>, and put the decompressed files in the main directory /home/docker/java configured in **server.sh**. Below is a list of setup files and their descriptions:
 
| File | Description |
| --- | --- |
| dockerServer.jar | The jar file used by dockerServer |
| go.sh | Access Docker container script |
| raq_get_image.sh | Check the currently used Docker container script |
| raq_start.sh | Start Docker container script |
| raq_stop.sh | Close Docker container script |
| server.sh | The dockerServer startup file |
| docker_server.xml | Docker service configuration file, where only the main server has the <NodeType> item |
| docker_users.xml | Docker user management file; only the main server has this file |


Here are roles of those setup files in the process of working with esProc:

![Docker_EN1884png](https://img.scudata.com.cn/file/2025/01/9e13cc39ea6e480f911d89d43081b171_Docker_EN1884.png)



### Step 3: Prepare host node directory

After esProc mirror is installed, its contents are read-only, and the data in Docker container will be lost when the container is closed. In order to read and write esProc user data, the shared directory and user directory in the host node will be mounted under the Docker container. In view of this, make sure there is the shared directory in the host node directory. The user directory will be automatically created after the login if there isn’t a ready one. Here are mapping relations between host node directory and Docker container directory:

![11png](https://img.scudata.com.cn/file/2025/01/ec41b5d8c8c140b6b7c4013bfa9c9b7d_11.png)


Modify and set up the shared directory in <a href="https://c.scudata.com/article/1736088218344#toc_h2_5" target="_self">docker_server.xml</a> and the user directory in <a href="https://c.scudata.com/article/1736088218344#toc_h2_6" target="_self">docker_users.xml</a> . 


### Step 4: Configure resource files

Put the resource files displayed in the following figure in the corresponding directories on the host node as needed. And the application will first read them from those directories:

![Docker_EN3496png](https://img.scudata.com.cn/file/2025/01/b06a8c73ad8249a6ab911731ad3c84de_Docker_EN3496.png)

**Open data**: Managed by Docker admin. Can be accessed by all users and read-only.

**Proprietary data**: Managed by Docker users themselves and can be accessed only by the corresponding user, who can read, write and modify the data; cannot be accessed by any other users. The data can be stored in the host node directory permanently; it won’t be lost after the Docker container is closed.


### Step 5: Configure server management in docker_server.xml

docker_server.xml configuration example:

```
<?xml version="1.0" encoding="UTF-8"?>
 <Config>
 		<Server>192.168.18.161:9001</Server>
 		<Share>/root/docker/share</Share>
 		<NodeType>manager</NodeType>
 </Config>  
```

Note:

**<Server>** tag: The IP and port number for Client side’s access to Server side. Below is an example:


![Docker_EN4282png](https://img.scudata.com.cn/file/2025/01/cc08c24c11a34bf384539257c608a623_Docker_EN4282.png)

**<Share>** tag: Shared directory.

**<NodeType>** tag: When the property’s value is manager, this physical machine is a host.

**Scenario 1**: Configure one or more Dockers on one physical machine

Set value of property <NodeType> tag as manager

**Scenario 2**: Configure multiple Dockers on multiple physical machines

Since communication is needed between physical machines, the use of communication port number  (9001or another) should be consistent across them.
Set property value of <NodeType> tag as manager for the host physical machine
There isn’t the <NodeType> tag on the other physical machines


### Step 6: Configure user administration in docker_users.xml

**docker_users.xml** configuration example:


```
<?xml version="1.0" encoding="UTF-8"?>
 <Users>
 	<User>
 		<Name>aaa</Name>
 		<Alias>James</Alias>
 		<Pwd>123456</Pwd>
 		<Memory>500m</Memory>
 		<CPU>512</CPU>
 		<Home>/opt/app/aaa</Home>
 		<Unit>192.168.18.161:8281</Unit>  
 	</User>
 	<User>
 		<Name>bbb</Name>
 		<Alias>Emma</Alias>
 		<Pwd>123456</Pwd>
 		<Memory>100m</Memory>
 		<CPU>256</CPU>
 		<Home>/opt/app/bbb</Home>
 		<Unit>192.168.18.162:8282,192.168.18.162:8283</Unit>
 	</User>
	……
</Users>
```

Note：

**<Name>** tag: The username used for the Client side to access the Server side. It should be unique. Docker does not allow the simultaneous use of namesake usernames. 

**<Pwd>** tag: The password used by the Client side to access the Server side.

**<Alias>** tag: Username alias, for the convenience of remembering and distinguishing usernames.

**<Memory>** tag: Set up Docker memory size, whose minimum is 4M; the parameter value should be followed by unit m.

**<Home>** tag: Set up the directory storing user data in the host node; it should support both read and write. The directory has three subdirectories – config, script and data, which store configuration files, splx file and data files respectively.

**<Unit>** tag: The Docker (inbound/outbound) mapping port is the node allocated to each user. The ip:port should be unique in case that resource collisions occur. Each ip:port corresponds to a Docker container; and one or more Docker containers will be allocated to each user.

**Scenario 1**: Configure one or multiple Dockers on one physical machine


```
<Unit>192.168.18.161:8281,192.168.18.161:8282</Unit>
```

**Scenario 2**: Configure multiple Dockers on multiple physical machines


```
<Users>
    <User>
         <Unit>192.168.18.161:8281</Unit>
    <User>
    <User>
         <Unit>192.168.18.162:8282,192.168.18.162:8283</Unit>
    <User>
    ……
<Users>
```

### Step 7: Configure unitServer.xml used by esProc

**unitServer.xml** is esProc cluster resource configuration file for allocating ip:port resources. The file can be obtained from dockerServer.zip, configured and put in the share directory set up in <a href="https://c.scudata.com/article/1736088218344#toc_h2_5" target="_self">docker_server.xml</a>.

**unitServer.xml** configuration example:

<img src="http://img.raqsoft.com.cn/docx/1735893767494100.png" />
The Docker admin allocates ports for accessing esProc nodes in a centralized and unified way, making Docker access ports map to esProc ports and thus allowing users to access esProc from Docker. In the configurations, Host ip value is localhost; each Host is allocated an available and unique port.


### Step 8: Configure raqsoftConfig.xml used by esProc

**raqsoftConfig.xml** is esProc configuration file, where you configure search path, main directory, serial number, data source, external library and other information. This file can be obtained from dockerServer.zip, configured and put in user Home’s config directory, such as /opt/app/aaa/config, set up in <a href="https://c.scudata.com/article/1736088218344#toc_h2_6" target="_self">docker_users.xml</a>.

**raqsoftConfig.xml** configuration example:（Note: The content highlighted in red box is required）


![EN7821png](https://img.scudata.com.cn/file/2025/01/fa923d2eb9ad46038e781685235e7e5c_EN7821.png)

### Step 9: Start dockerServer

Before using Docker, dockerServer on each server needs to be started. 

**Start dockerServer**:

\# /home/docker/java/server.sh

After dockerServer is successfully started, the following information will be printed:

![Docker_EN8058png](https://img.scudata.com.cn/file/2025/01/2b6b8713f6f54e4e86fa7cc057d02f22_Docker_EN8058.png)


Commonly seen errors:

![Docker_EN8082png](https://img.scudata.com.cn/file/2025/01/ed8cead30839484695b0fa5650220d8c_Docker_EN8082.png)

![Docker_EN8084png](https://img.scudata.com.cn/file/2025/01/0503124a0f8d405fa3c7a1bf3a251980_Docker_EN8084.png)


## About package directory for creating a custom Docker image
 
Download the latest esProc Enterprise Edition for Linux in the official website. Under Linux, install the application under /scudata directory according to directions. Then you can use scudata directory as the package directory for creating a Docker image. 

**Note:**

1\. The prerequisite of creating an esProc Docker image is that the Docker is already installed.

2\. Create the esProc image file according to the regular way of making a Docker image. Here we only offer explanations about the use of package directory for creating custom images.
 
3\. In Dockerfile, make sure RUN directory location is consistent with the esProc for Linux installation directory location, and set the work directory for all subsequent WORKDIR instructions as esProc for Linux installation directory/esProc/bin.


(1)	Copy esProc installation directory to the same directory containing Dockerfile, as shown below: 
<img src="http://img.raqsoft.com.cn/docx/1735893767929100.png" />

(2)	Update description:

Updated content in scudata/esProc/bin/ServerConsoleEE.sh is as follows:

```
echo java -XX:+DisableExplicitGC -XX:+PrintGC -XX:SurvivorRatio=1 -XX:NewSize=$3 -Xms$4 -Xmx$5  -cp "$START_HOME"/esProc/classes:"$START_HOME"/esProc/lib/*:"$START_HOME"/common/jdbc/* -Duser.language="$language" -Dstart.home="$START_HOME"/esProc com.scudata.ide.spl.ServerConsoleEE $1 $2
java -XX:+DisableExplicitGC -XX:+PrintGC -XX:SurvivorRatio=1 -XX:NewSize=$3 -Xms$4 -Xmx$5  -cp "$START_HOME"/esProc/classes:"$START_HOME"/esProc/lib/*:"$START_HOME"/common/jdbc/* -Duser.language="$language" -Dstart.home="$START_HOME"/esProc com.scudata.ide.spl.ServerConsoleEE $1 $2
```
    
![EN9762png](https://img.scudata.com.cn/file/2025/01/b924685a25054bbb9e0e595e7bd0e641_EN9762.png)

Under scudata/esProc/lib/ directory, rename esProc-related jars with names that do not contain dates: 
For example: 

```
esproc-bin-20241126.jar	renamed: esproc-bin.jar
esproc-ent-20241126.jar	renamed: esproc-ent.jar
esproc-ext-20241126.jar	renamed: esproc-ext.jar
```
![EN10031png](https://img.scudata.com.cn/file/2025/01/c06f94d0e11643ddaa704b313b1642e5_EN10031.png)

