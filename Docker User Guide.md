There are two parts of the combination of Docker and esProc –Server side and Client side. At the Server side, the Docker administrator manages resources and distribute them among users; at the Client side, users can access esProc on the service side directly from the esProc IDE and executescript files on servers.


### 1. Log in client side

To access server side from client side, click **Tool -> Docker login/Docker logout** in esProc IDE to log in or log out Docker. 


![Docker_EN483png](https://img.scudata.com.cn/file/2025/01/3d3122de398f4dbf81468ae247b82b09_Docker_EN483.png)

**IP**: When there are multiple physical machines, IP is the main server physical machine’s IP. 

**Port**: The port number correspondingto configuration file <em>docker_server.xml’</em>s <Server>tag.

**Username** and **password**: Username and password configured in user management file <em>docker_users.xml</em>.

### 2.Call server side from client side

In the user management file <em>docker_users.xml</em>configured at the server side, the <Home>tag has three subdirectories –config, script and data, which store configuration file, splx file and the data file. All of them are maintained by the administratoron the server side. 

**(1) Call script file <em>test.splx</em>**

Below is cellset parameter <em>test.splx</em> file, where arg1 is the parameter passed to it:

|  | A |
| --- | --- |
| 1 | =arg1+" world!" |

The Server admin needs to place <em>test.splx</em> file in the <em>script</em>directory of the current user on the server, such as <em>/opt/app/aaa/script</em>. Call <em>test.splx</em> file on the client side:

**Single machine single port:**

|  | A |
| --- | --- |
| 1 | =callx("test.splx","hello";["192.168.18.161:8281"]) |

**Single machine multiple ports:**

|  | A |
| --- | --- |
| 1 | =callx("test.splx","hello";["192.168.18.161:8281","192.168.18.161:8282"]) |

**Multiple machines single port:**

|  | A |
| --- | --- |
| 1 | =callx("test.splx","hello";["192.168.18.161:8281","192.168.18.162:8281"]) |

**Multiple machines multiple ports:**

|  | A |
| --- | --- |
| 1 | =callx("test.splx","hello";["192.168.18.161:8281","192.168.18.162:8282"]) |



**(2) Call data file**

The server administrator puts <em>EMPLOYEE.xls</em> in the <em>data</em>directory of the current user on the server, such as <em>/opt/app/aaa/data</em>: 

|  | A |
| --- | --- |
| 1 | =file("EMPLOYEE.xls","192.168.18.161:8281") |
| 2 | =A1.xlsopen() |




**(3) Call configuration file**

Reference <em>raqsoftConfig.xml</em> file in <em>esProc\config</em> directory when you need to use JDBC –put <em>raqsoftConfig.xml</em> file where JDBC is configured in the <em>config</em> directory of the current user on the server, such as<em>/opt/app/aaa/config</em>. 

Note: The esProc serial number also needs to be configured in <em>raqsoftConfig.xml</em>.



**Scenario 1: Use a built-in database in Docker-esProc**

DockerServer administrator only needs to start the built-in Demo database and configure<em> raqsoftConfig.xml</em>. Demo database type is HSQL, and configurations for the other types of databases are similar. Reference <a href="https://doc.scudata.com/esproc/tutorial/sjkpzh.html" target="_blank"><em>esProc Tutorial - Database Configuration </em></a>for detailed configurations.

Start Demo data source:


![Docker_EN2788png](https://img.scudata.com.cn/file/2025/01/5e4075f57cde410fb237f412fd13b3a6_Docker_EN2788.png)

Add a data source in <em>raqsoftConfig.xml</em>:


![Docker_EN2830png](https://img.scudata.com.cn/file/2025/01/9b5b381c76484a2196b447a1478513b6_Docker_EN2830.png)


**Scenario 2: Use a database outside Docker-esProc**

DockerServer administrator places database driver in public resource directory’s <em> jdbc</em> directory, configures the database in <em>raqsoftConfig.xml</em>, and puts the configuration file in the current user’s <em>config</em> directory.

Public resource directory:



![Docker_EN3125png](https://img.scudata.com.cn/file/2025/01/c3edbce84e7e431cb0fea4a9095f0096_Docker_EN3125.png)

![Docker_EN3127png](https://img.scudata.com.cn/file/2025/01/e24ea865886d42ff9843b4847459a3e0_Docker_EN3127.png)

**Note:** The <em>extlib</em> directory in the public resource directory is the map of external libraries.

