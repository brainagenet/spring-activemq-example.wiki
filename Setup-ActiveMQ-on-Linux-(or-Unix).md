# Setup ActiveMQ on Linux (or Unix)

## Create user account

```bash
# as root or sudo user
$ sudo groupadd amq
$ sudo useradd -s /bin/bash -d /home/amq -m -g amq amq
$ sudo passwd amq
  !amq#12
$ sudo chage -m 0 -M 99999 -I -1 -E -1 amq
$ sudo chage --list amq
```

## Install ActiveMQ

```bash
# -- create working directory
#  - as root or sudo user
$ sudo mkdir -p /data/activemq/src
$ sudo chown -Rf amq:amq /data/activemq

# ---------------------------------------------------------

# -- download
#  - as amq
$ cd /data/activemq/src
$ wget http://archive.apache.org/dist/activemq/5.14.0/apache-activemq-5.14.0-bin.tar.gz
$ tar xvzf apache-activemq-5.14.0-bin.tar.gz
$ mv apache-activemq-5.14.0 .. && cd ..
$ ln -s ./apache-activemq-5.14.0 apache-activemq-5
$ echo "alias cdamq5='cd /data/activemq/apache-activemq-5'" >> ~/.bashrc && source ~/.bashrc
$ cdamq5 && cd bin
```

## Configure default setting

```bash
# -- config JAVA_HOME
#  - as amq
$ cdamq5
$ cd /data/activemq/apache-activemq-5
$ vi bin/env
105
106 # Location of the java installation
107 # Specify the location of your java installation using JAVA_HOME, or specify the
108 # path to the "java" binary using JAVACMD
109 # (set JAVACMD to "auto" for automatic detection)
#  - 주석 해제 후, JAVA_HOME 경로 설정
110 JAVA_HOME="/usr/java/jdk1.7.0"
111 JAVACMD="auto"
```

## Start / Stop Apache ActiveMQ

기본 설정으로 잘 구동이 되는지 확인하도록 하겠습니다.

> 실제 운영 환경에서의 구성은 별도의 Broker를 생성하여 사용하는 방법을 사용할 것입니다. 추후 Apache ActiveMQ의 Update의 편의성을 위해 별도의 Broker를 생성하여 사용하는 것을 권장합니다.

```bash
# -- start Apache ActiveMQ
#  - as amq
$ cd /data/activemq/apache-activemq-5
$ bin/activemq start

#  - check process
$ ps -ef | grep amq | grep java | grep activemq
amq       1128     1 70 10:22 pts/0    00:00:07 /usr/java/jdk1.7.0/bin/java -Xms64M -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=/data/activemq/apache-activemq-5.14.0//conf/login.config -Dcom.sun.management.jmxremote -Djava.awt.headless=true -Djava.io.tmpdir=/data/activemq/apache-activemq-5.14.0//tmp -Dactivemq.classpath=/data/activemq/apache-activemq-5.14.0//conf:/data/activemq/apache-activemq-5.14.0//../lib/: -Dactivemq.home=/data/activemq/apache-activemq-5.14.0/ -Dactivemq.base=/data/activemq/apache-activemq-5.14.0/ -Dactivemq.conf=/data/activemq/apache-activemq-5.14.0//conf -Dactivemq.data=/data/activemq/apache-activemq-5.14.0//data -jar /data/activemq/apache-activemq-5.14.0//bin/activemq.jar start

# ---------------------------------------------------------

# -- stop Apache ActiveMQ
#  - as amq
$ cd /data/activemq/apache-activemq-5
$ bin/activemq stop
INFO: Loading '/data/activemq/apache-activemq-5.14.0//bin/env'
INFO: Using java '/usr/java/jdk1.7.0/bin/java'
INFO: Waiting at least 30 seconds for regular process termination of pid '1128' :
Java Runtime: Oracle Corporation 1.7.0_80 /usr/java/jdk1.7.0_80/jre
  Heap sizes: current=63360k  free=62648k  max=1013632k
    JVM args: -Xms64M -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=/data/activemq/apache-activemq-5.14.0//conf/login.config -Dactivemq.classpath=/data/activemq/apache-activemq-5.14.0//conf:/data/activemq/apache-activemq-5.14.0//../lib/: -Dactivemq.home=/data/activemq/apache-activemq-5.14.0/ -Dactivemq.base=/data/activemq/apache-activemq-5.14.0/ -Dactivemq.conf=/data/activemq/apache-activemq-5.14.0//conf -Dactivemq.data=/data/activemq/apache-activemq-5.14.0//data
Extensions classpath:
  [/data/activemq/apache-activemq-5.14.0/lib,/data/activemq/apache-activemq-5.14.0/lib/camel,/data/activemq/apache-activemq-5.14.0/lib/optional,/data/activemq/apache-activemq-5.14.0/lib/web,/data/activemq/apache-activemq-5.14.0/lib/extra]
ACTIVEMQ_HOME: /data/activemq/apache-activemq-5.14.0
ACTIVEMQ_BASE: /data/activemq/apache-activemq-5.14.0
ACTIVEMQ_CONF: /data/activemq/apache-activemq-5.14.0/conf
ACTIVEMQ_DATA: /data/activemq/apache-activemq-5.14.0/data
Connecting to pid: 1128
.Stopping broker: localhost
.. TERMINATED

# ---------------------------------------------------------

# -- start Apache ActiveMQ with console
#  - as amq
#  - you can stop by ctrl-c
$ cd /data/activemq/apache-activemq-5
$ bin/activemq console

```

`console` mode는 설정 변경 후, 정상적으로 구동이 잘 되는지 확인하기 위해서 사용합니다. (테스트시에도 사용할 수 있습니다.)

## Create ActiveMQ Broker

### create broker

```bash
# -- create broker node
#  - as amq
$ cd /data/activemq/apache-activemq-5
$ bin/activemq create /data/activemq/broker-1
INFO: Loading '/data/activemq/apache-activemq-5.14.0//bin/env'
INFO: Using java '/usr/java/jdk1.7.0/bin/java'
Java Runtime: Oracle Corporation 1.7.0_80 /usr/java/jdk1.7.0_80/jre
  Heap sizes: current=63360k  free=62648k  max=1013632k
    JVM args: -Xms64M -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=/data/activemq/apache-activemq-5.14.0//conf/login.config -Dactivemq.classpath=/data/activemq/apache-activemq-5.14.0//conf:/data/activemq/apache-activemq-5.14.0//../lib/: -Dactivemq.home=/data/activemq/apache-activemq-5.14.0/ -Dactivemq.base=/data/activemq/apache-activemq-5.14.0/ -Dactivemq.conf=/data/activemq/apache-activemq-5.14.0//conf -Dactivemq.data=/data/activemq/apache-activemq-5.14.0//data
Extensions classpath:
  [/data/activemq/apache-activemq-5.14.0/lib,/data/activemq/apache-activemq-5.14.0/lib/camel,/data/activemq/apache-activemq-5.14.0/lib/optional,/data/activemq/apache-activemq-5.14.0/lib/web,/data/activemq/apache-activemq-5.14.0/lib/extra]
ACTIVEMQ_HOME: /data/activemq/apache-activemq-5.14.0
ACTIVEMQ_BASE: /data/activemq/apache-activemq-5.14.0
ACTIVEMQ_CONF: /data/activemq/apache-activemq-5.14.0/conf
ACTIVEMQ_DATA: /data/activemq/apache-activemq-5.14.0/data
Running create broker task...
Creating directory: /data/activemq/broker-1
Creating directory: /data/activemq/broker-1/bin
Creating directory: /data/activemq/broker-1/conf
Creating new file: /data/activemq/broker-1/bin/broker-1.bat
Creating new file: /data/activemq/broker-1/bin/broker-1
Copying from: /data/activemq/apache-activemq-5.14.0/conf/activemq.xml
          to: /data/activemq/broker-1/conf/activemq.xml
Copying from: /data/activemq/apache-activemq-5.14.0/conf/jmx.access
          to: /data/activemq/broker-1/conf/jmx.access
Copying from: /data/activemq/apache-activemq-5.14.0/conf/login.config
          to: /data/activemq/broker-1/conf/login.config
Copying from: /data/activemq/apache-activemq-5.14.0/conf/java.security
          to: /data/activemq/broker-1/conf/java.security
Copying from: /data/activemq/apache-activemq-5.14.0/conf/jmx.password
          to: /data/activemq/broker-1/conf/jmx.password
Copying from: /data/activemq/apache-activemq-5.14.0/conf/users.properties
          to: /data/activemq/broker-1/conf/users.properties
Copying from: /data/activemq/apache-activemq-5.14.0/conf/client.ts
          to: /data/activemq/broker-1/conf/client.ts
Copying from: /data/activemq/apache-activemq-5.14.0/conf/broker.ks
          to: /data/activemq/broker-1/conf/broker.ks
Copying from: /data/activemq/apache-activemq-5.14.0/conf/logging.properties
          to: /data/activemq/broker-1/conf/logging.properties
Copying from: /data/activemq/apache-activemq-5.14.0/conf/broker.ts
          to: /data/activemq/broker-1/conf/broker.ts
Copying from: /data/activemq/apache-activemq-5.14.0/conf/jetty-realm.properties
          to: /data/activemq/broker-1/conf/jetty-realm.properties
Copying from: /data/activemq/apache-activemq-5.14.0/conf/credentials.properties
          to: /data/activemq/broker-1/conf/credentials.properties
Copying from: /data/activemq/apache-activemq-5.14.0/conf/log4j.properties
          to: /data/activemq/broker-1/conf/log4j.properties
Copying from: /data/activemq/apache-activemq-5.14.0/conf/client.ks
          to: /data/activemq/broker-1/conf/client.ks
Copying from: /data/activemq/apache-activemq-5.14.0/conf/jetty.xml
          to: /data/activemq/broker-1/conf/jetty.xml
Copying from: /data/activemq/apache-activemq-5.14.0/conf/broker-localhost.cert
          to: /data/activemq/broker-1/conf/broker-localhost.cert
Copying from: /data/activemq/apache-activemq-5.14.0/conf/groups.properties
          to: /data/activemq/broker-1/conf/groups.properties
Copying from: /data/activemq/apache-activemq-5.14.0/conf/credentials-enc.properties
          to: /data/activemq/broker-1/conf/credentials-enc.properties
```

### Configure broker

별도의 Broker를 생성하였습니다. 위의 로그를 확인해 보면 지정한 디렉토리를 `ACTIVEMQ_BASE`로 사용하고 bin과 conf 디렉토리를 생성하고 conf 디렉토리에 `${ACTIVEMQ_HOME}/conf` 디렉토리의 파일들을 복사해 준 것을 확인할 수 있습니다.

그런데 이렇게 해 놓고도 실제 생성된 Broker를 구동시켜 보면 설정 파일은 `${ACTIVEMQ_HOME}/conf` 디렉토리 파일을 kahaDB의 Data File은 `${ACTIVEMQ_HOME}/data` 디렉토리를 사용합니다. 이것을 새로이 생성한 Broker의 파일을 사용하도록 수정하도록 변경하겠습니다.

> NOTE: 이렇게 하는 이유는 위에서도 언급했지만 Apache ActiveMQ 를 Update 할 때 영향도를 최소화 하기 위해서 입니다.

```bash
# -- config broker script
#  - as amq
$ cd /data/activemq/broker-1/bin
$ vi broker-1
 . . .
 21
 22 ## Enable remote debugging
 23 #export ACTIVEMQ_DEBUG_OPTS="-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"
 24
 25 ## Add system properties for this instance here (if needed), e.g
 26 #export ACTIVEMQ_OPTS_MEMORY="-Xms256M -Xmx1G"
 27 #export ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS_MEMORY -Dorg.apache.activemq.UseDedicatedTaskRunner=true -Djava.util.logging.config.file=logging.properties"
 28

 # -------------------------------------------------------------------------
 # 아래와 같이 symbolic link 로 변경해 준다.
 29 # export ACTIVEMQ_HOME=/data/activemq/apache-activemq-5.14.0
 29 export ACTIVEMQ_HOME=/data/activemq/apache-activemq-5

 30 export ACTIVEMQ_BASE=$ACTIVEMQ_BASE

 # -------------------------------------------------------------------------
 # 아래와 같이 conf 디렉토리와 data 디렉토리를 지정해 준다.
    export ACTIVEMQ_CONF=$ACTIVEMQ_BASE/conf
    export ACTIVEMQ_DATA=$ACTIVEMQ_BASE/data

 31
 32 ${ACTIVEMQ_HOME}/bin/activemq "$@"
```

### start broker

```bash
# -- start broker-1
#  - as amq
$ cd /data/activemq/broker-1/bin
$ ./broker-1 start
INFO: Loading '/data/activemq/apache-activemq-5/bin/env'
INFO: Using java '/usr/java/jdk1.7.0/bin/java'
INFO: Starting - inspect logfiles specified in logging.properties and log4j.properties to get details
INFO: pidfile created : '/data/activemq/broker-1/data/activemq.pid' (pid '1325')

# ---------------------------------------------------------

# -- check process
$ ps -ef | grep amq | grep java | grep activemq
amq       1325     1  6 10:41 pts/0    00:00:10 /usr/java/jdk1.7.0/bin/java -Xms64M -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=/data/activemq/broker-1/conf/login.config -Dcom.sun.management.jmxremote -Djava.awt.headless=true -Djava.io.tmpdir=/data/activemq/broker-1/tmp -Dactivemq.classpath=/data/activemq/broker-1/conf:/data/activemq/broker-1/../lib/: -Dactivemq.home=/data/activemq/apache-activemq-5 -Dactivemq.base=/data/activemq/broker-1 -Dactivemq.conf=/data/activemq/broker-1/conf -Dactivemq.data=/data/activemq/broker-1/data -jar /data/activemq/apache-activemq-5/bin/activemq.jar start
```

### stop broker

```bash
# -- start broker-1
#  - as amq
$ cd /data/activemq/broker-1/bin
$ ./broker-1 stop
INFO: Loading '/data/activemq/apache-activemq-5/bin/env'
INFO: Using java '/usr/java/jdk1.7.0/bin/java'
INFO: Waiting at least 30 seconds for regular process termination of pid '1325' :
Java Runtime: Oracle Corporation 1.7.0_80 /usr/java/jdk1.7.0_80/jre
  Heap sizes: current=63360k  free=62648k  max=1013632k
    JVM args: -Xms64M -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=/data/activemq/broker-1/conf/login.config -Dactivemq.classpath=/data/activemq/broker-1/conf:/data/activemq/broker-1/../lib/: -Dactivemq.home=/data/activemq/apache-activemq-5 -Dactivemq.base=/data/activemq/broker-1 -Dactivemq.conf=/data/activemq/broker-1/conf -Dactivemq.data=/data/activemq/broker-1/data
Extensions classpath:
  [/data/activemq/broker-1/lib,/data/activemq/apache-activemq-5/lib,/data/activemq/broker-1/lib/camel,/data/activemq/broker-1/lib/optional,/data/activemq/broker-1/lib/web,/data/activemq/broker-1/lib/extra,/data/activemq/apache-activemq-5/lib/camel,/data/activemq/apache-activemq-5/lib/optional,/data/activemq/apache-activemq-5/lib/web,/data/activemq/apache-activemq-5/lib/extra]
ACTIVEMQ_HOME: /data/activemq/apache-activemq-5
ACTIVEMQ_BASE: /data/activemq/broker-1
ACTIVEMQ_CONF: /data/activemq/broker-1/conf
ACTIVEMQ_DATA: /data/activemq/broker-1/data
Connecting to pid: 1325
.Stopping broker: broker-1
.. TERMINATED

```

## Monitoring with hawtio

> 참고문서
> * [Running Apache ActiveMQ and hawtio in Standalone Mode](http://www.bennet-schulz.com/2016/07/apache-activemq-and-hawtio.html)

### download

```bash
$ cd /data/activemq/src
$ wget https://oss.sonatype.org/content/repositories/public/io/hawt/hawtio-default-offline/1.4.65/hawtio-default-offline-1.4.65.war
```

### install\

```bash
$ cd /data/activemq/src
$ unzip hawtio-default-offline-1.4.65.war -d /data/activemq/hawtio
```

### setup

신규로 생성한 ActvieMQ Broker에 hawtio를 설치합니다. jetty.xml에 아래와 같이 hawtio context를 추가합니다.

```bash
$ cd /data/activemq/broker-1/conf
$ vi jetty.xml
 . . .
 61         <bean id="secHandlerCollection" class="org.eclipse.jetty.server.handler.HandlerCollection">
 62                 <property name="handlers">
 63                         <list>
 64                     <ref bean="rewriteHandler"/>
 65                                 <bean class="org.eclipse.jetty.webapp.WebAppContext">
 66                                         <property name="contextPath" value="/admin" />
 67                                         <property name="resourceBase" value="${activemq.home}/webapps/admin" />
 68                                         <property name="logUrlOnStart" value="true" />
 69                                 </bean>
                                    <bean class="org.eclipse.jetty.webapp.WebAppContext">
                                            <property name="contextPath" value="/hawtio" />
                                            <property name="resourceBase" value="/data/activemq/hawtio" />
                                            <property name="logUrlOnStart" value="true" />
                                    </bean>
 70                                 <bean class="org.eclipse.jetty.webapp.WebAppContext">
 71                                         <property name="contextPath" value="/api" />
 72                                         <property name="resourceBase" value="${activemq.home}/webapps/api" />
 73                                         <property name="logUrlOnStart" value="true" />
 74                                 </bean>
 75                                 <bean class="org.eclipse.jetty.server.handler.ResourceHandler">
 76                                         <property name="directoriesListed" value="false" />
 77                                         <property name="welcomeFiles">
 78                                                 <list>
 79                                                         <value>index.html</value>
 80                                                 </list>
 81                                         </property>
 82                                         <property name="resourceBase" value="${activemq.home}/webapps/" />
 83                                 </bean>
 . . .
```

hawtio의 인증을 ActiveMQ의 기능을 기대로 사용할 수 있도록 shell script 에 아래와 같이 수정합니다.

```bash
$ cd /data/activemq/broker-1/bin
$ vi broker-1

 21
 22 ## Enable remote debugging
 23 #export ACTIVEMQ_DEBUG_OPTS="-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"
 24
 25 ## Add system properties for this instance here (if needed), e.g
 26 # export ACTIVEMQ_OPTS_MEMORY="-Xms256M -Xmx1G"
 27 # export ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS_MEMORY -Dorg.apache.activemq.UseDedicatedTaskRunner=true -Djava.util.logging.config.file=logging.properties"
 28
 29 export ACTIVEMQ_HOME=/data/activemq/apache-activemq-5
 30 export ACTIVEMQ_BASE=$ACTIVEMQ_BASE
 31 export ACTIVEMQ_CONF=$ACTIVEMQ_BASE/conf
 32 export ACTIVEMQ_DATA=$ACTIVEMQ_BASE/data

    export ACTIVEMQ_OPTS_MEMORY="-Xms256M -Xmx1G"
    ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS_MEMORY -server -Dorg.apache.activemq.UseDedicatedTaskRunner=true"
    ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS -Djava.util.logging.config.file=logging.properties"
    ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS -Djava.security.auth.login.config=$ACTIVEMQ_CONF/login.config"
    ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS -Dhawtio.realm=activemq"
    ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS -Dhawtio.role=admins"
    ACTIVEMQ_OPTS="$ACTIVEMQ_OPTS -Dhawtio.rolePrincipalClasses=org.apache.activemq.jaas.GroupPrincipal"
    export ACTIVEMQ_OPTS


 33
 34 ${ACTIVEMQ_HOME}/bin/activemq "$@"
```

### start 

```bash
$ cd /data/activemq/broker-1
$ bin/broker-1 console
INFO: Loading '/data/activemq/apache-activemq-5/bin/env'
INFO: Using java '/usr/java/jdk1.7.0/bin/java'
INFO: Starting in foreground, this is just for debugging purposes (stop process by pressing CTRL+C)
INFO: Creating pidfile /data/activemq/broker-1/data/activemq.pid
Java Runtime: Oracle Corporation 1.7.0_80 /usr/java/jdk1.7.0_80/jre
  Heap sizes: current=253440k  free=249242k  max=1013632k
    JVM args: -Xms256M -Xmx1G -Dorg.apache.activemq.UseDedicatedTaskRunner=true -Djava.util.logging.config.file=logging.properties -Dhawtio.realm=activemq -Dhawtio.role=admins -Dhawtio.rolePrincipalClasses=org.apache.activemq.jaas.GroupPrincipal -Dcom.sun.management.jmxremote -Djava.awt.headless=true -Djava.io.tmpdir=/data/activemq/broker-1/tmp -Dactivemq.classpath=/data/activemq/broker-1/conf:/data/activemq/broker-1/../lib/: -Dactivemq.home=/data/activemq/apache-activemq-5 -Dactivemq.base=/data/activemq/broker-1 -Dactivemq.conf=/data/activemq/broker-1/conf -Dactivemq.data=/data/activemq/broker-1/data
Extensions classpath:
  [/data/activemq/broker-1/lib,/data/activemq/apache-activemq-5/lib,/data/activemq/broker-1/lib/camel,/data/activemq/broker-1/lib/optional,/data/activemq/broker-1/lib/web,/data/activemq/broker-1/lib/extra,/data/activemq/apache-activemq-5/lib/camel,/data/activemq/apache-activemq-5/lib/optional,/data/activemq/apache-activemq-5/lib/web,/data/activemq/apache-activemq-5/lib/extra]
ACTIVEMQ_HOME: /data/activemq/apache-activemq-5
ACTIVEMQ_BASE: /data/activemq/broker-1
ACTIVEMQ_CONF: /data/activemq/broker-1/conf
ACTIVEMQ_DATA: /data/activemq/broker-1/data
Loading message broker from: xbean:activemq.xml
 INFO | Refreshing org.apache.activemq.xbean.XBeanBrokerFactory$1@157dbcd4: startup date [Fri Aug 26 13:02:20 KST 2016]; root of context hierarchy
 INFO | Using Persistence Adapter: KahaDBPersistenceAdapter[/data/activemq/broker-1/data/kahadb]
 INFO | KahaDB is version 6
 INFO | Recovering from the journal @1:503
 INFO | Recovery replayed 67 operations from the journal in 0.036 seconds.
 INFO | PListStore:[/data/activemq/broker-1/data/broker-1/tmp_storage] started
 INFO | Apache ActiveMQ 5.14.0 (broker-1, ID:ubuntu-33935-1472184144391-0:1) is starting
 INFO | Listening for connections at: tcp://ubuntu:61616?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector openwire started
 INFO | Listening for connections at: amqp://ubuntu:5672?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector amqp started
 INFO | Listening for connections at: stomp://ubuntu:61613?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector stomp started
 INFO | Listening for connections at: mqtt://ubuntu:1883?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector mqtt started
 WARN | ServletContext@o.e.j.s.ServletContextHandler@277167a8{/,null,STARTING} has uncovered http methods for path: /
 INFO | Listening for connections at ws://ubuntu:61614?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector ws started
 INFO | Apache ActiveMQ 5.14.0 (broker-1, ID:ubuntu-33935-1472184144391-0:1) started
 INFO | For help or more information please see: http://activemq.apache.org
 WARN | Store limit is 102400 mb (current store usage is 0 mb). The data directory: /data/activemq/broker-1/data/kahadb only has 14577 mb of usable space. - resetting to maximum available disk space: 14577 mb
 WARN | Temporary Store limit is 51200 mb (current store usage is 0 mb). The data directory: /data/activemq/broker-1/data only has 14577 mb of usable space. - resetting to maximum available disk space: 14577 mb
 INFO | No Spring WebApplicationInitializer types detected on classpath
 INFO | ActiveMQ WebConsole available at http://0.0.0.0:8161/
 INFO | ActiveMQ Jolokia REST API available at http://0.0.0.0:8161/api/jolokia/
 INFO | Initializing Spring FrameworkServlet 'dispatcher'
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/data/activemq/hawtio/WEB-INF/lib/slf4j-log4j12-1.7.13.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/data/activemq/apache-activemq-5/lib/optional/slf4j-log4j12-1.7.13.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.slf4j.impl.Log4jLoggerFactory]
 INFO | No Spring WebApplicationInitializer types detected on classpath
INFO  | main | Configuration will be discovered via system properties
INFO  | main | Welcome to hawtio 1.4.65 : http://hawt.io/ : Don't cha wish your console was hawt like me? ;-)
INFO  | main | Using file upload directory: /data/activemq/broker-1/tmp/uploads
 INFO | Loading Blueprint contexts [file:/data/activemq/hawtio/WEB-INF/classes/OSGI-INF/blueprint/blueprint.xml, jar:file:/data/activemq/hawtio/WEB-INF/lib/hawtio-aether-1.4.65.jar!/OSGI-INF/blueprint/blueprint.xml, jar:file:/data/activemq/hawtio/WEB-INF/lib/hawtio-core-1.4.65.jar!/OSGI-INF/blueprint/blueprint.xml, jar:file:/data/activemq/hawtio/WEB-INF/lib/hawtio-git-1.4.65.jar!/OSGI-INF/blueprint/blueprint.xml, jar:file:/data/activemq/hawtio/WEB-INF/lib/hawtio-json-schema-mbean-1.4.65.jar!/OSGI-INF/blueprint/blueprint.xml, jar:file:/data/activemq/hawtio/WEB-INF/lib/hawtio-local-jvm-mbean-1.4.65.jar!/OSGI-INF/blueprint/blueprint.xml]
INFO  | main | Connected to Log4j appender to trap logs with hawtio log plugin
INFO  | main | hawtio using config directory: /home/amq/.hawtio/config
INFO  | main | git pull from remote config repo on startup is disabled
WARN  | main | Local JVM discovery disabled as this JVM cannot access com.sun.tools.attach.VirtualMachine due to: com/sun/tools/attach/VirtualMachine
INFO  | main | Starting hawtio authentication filter, JAAS realm: "activemq" authorized role(s): "admins" role principal classes: "org.apache.activemq.jaas.GroupPrincipal"
 INFO | jolokia-agent: Using policy access restrictor classpath:/jolokia-access.xml
 INFO | No Spring WebApplicationInitializer types detected on classpath
 INFO | jolokia-agent: Using policy access restrictor classpath:/jolokia-access.xml
 INFO | jolokia-agent: Jolokia Discovery MBean registration is skipped because there is already one registered.
```

hawtio가 같이 실행된 것을 확인할 수 있습니다. `http://broker-1-host:8161/hawtio` 로 접속하면 login 화면을 볼 수 있습니다.