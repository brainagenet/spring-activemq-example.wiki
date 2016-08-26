# Setup ActiveMQ on Windows

## Install ActiveMQ

```bat
# -- create working directory
> mkdir d:\data\activemq\src

# ---------------------------------------------------------

# -- download
> d:
> cd d:\data\activemq\src
> unzip apache-activemq-5.14.0-bin.zip
> move apache-activemq-5.14.0 ..
> cd ..
> mklink /d apache-activemq-5 d:\data\activemq\apache-activemq-5.14.0
apache-activemq-5 <<===>> d:\data\activemq\apache-activemq-5.14.0에 대한 기호화된 링크를 만들었습니다.
```

## Configure default setting

기본적으로 `JAVA_HOME`을 설정해 주어야 한다. `d:\data\activemq\apache-activemq-5\bin` 디렉토리에 있는 activemq.bat 파일과 activemq-admin.bat 파일을 편집기에서 열어 아래와 같이 JAVA_HOME을 설정해 준다.

```bat
@echo off

set "JAVA_HOME=d:\data\java\jdk1.7.0_80"

REM ------------------------------------------------------------------------
REM Licensed to the Apache Software Foundation (ASF) under one or more
REM contributor license agreements.  See the NOTICE file distributed with
REM this work for additional information regarding copyright ownership.
REM The ASF licenses this file to You under the Apache License, Version 2.0
REM (the "License"); you may not use this file except in compliance with
REM the License.  You may obtain a copy of the License at
. . .
```

## Start / Stop Apache ActiveMQ

기본 설정으로 잘 구동이 되는지 확인하도록 하겠습니다.

> 실제 운영 환경에서의 구성은 별도의 Broker를 생성하여 사용하는 방법을 사용할 것입니다. 추후 Apache ActiveMQ의 Update의 편의성을 위해 별도의 Broker를 생성하여 사용하는 것을 권장합니다.

```bat
# -- start Apache ActiveMQ on Command Prompt
> cd d:\data\activemq\apache-activemq-5
> bin\activemq.bat start
Java Runtime: Oracle Corporation 1.7.0_80 d:\data\java\jdk1.7.0_80\jre
  Heap sizes: current=1005568k  free=989808k  max=1005568k
    JVM args: -Dcom.sun.management.jmxremote -Xms1G -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=d:\data\activemq\apache-activemq-5\bin\..\conf\login.config -Dactivemq.classpath=d:\data\activemq\apache-activemq-5\bin\..\conf;d:\data\activemq\apache-activemq-5\bin\../conf;d:\data\activemq\apache-activemq-5\bin\../conf; -Dactivemq.home=d:\data\activemq\apache-activemq-5\bin\.. -Dactivemq.base=d:\data\activemq\apache-activemq-5\bin\.. -Dactivemq.conf=d:\data\activemq\apache-activemq-5\bin\..\conf -Dactivemq.data=d:\data\activemq\apache-activemq-5\bin\..\data -Djava.io.tmpdir=d:\data\activemq\apache-activemq-5\bin\..\data\tmp
Extensions classpath:
  [d:\data\activemq\apache-activemq-5\bin\..\lib,d:\data\activemq\apache-activemq-5\bin\..\lib\camel,d:\data\activemq\apache-activemq-5\bin\..\lib\optional,d:\data\activemq\apache-activemq-5\bin\..\lib\web,d:\data\activemq\apache-activemq-5\bin\..\lib\extra]
ACTIVEMQ_HOME: d:\data\activemq\apache-activemq-5\bin\..
ACTIVEMQ_BASE: d:\data\activemq\apache-activemq-5\bin\..
ACTIVEMQ_CONF: d:\data\activemq\apache-activemq-5\bin\..\conf
ACTIVEMQ_DATA: d:\data\activemq\apache-activemq-5\bin\..\data
Loading message broker from: xbean:activemq.xml
 INFO | Refreshing org.apache.activemq.xbean.XBeanBrokerFactory$1@29ead03b: startup date [Fri Aug 26 11:06:18 KST 2016]; root of context hierarchy
 INFO | Using Persistence Adapter: KahaDBPersistenceAdapter[d:\data\activemq\apache-activemq-5\bin\..\data\kahadb]
 INFO | PListStore:[d:\data\activemq\apache-activemq-5\bin\..\data\localhost\tmp_storage] started
 INFO | Apache ActiveMQ 5.14.0 (localhost, ID:ms29seo-PC-3384-1472177182332-0:1) is starting
 INFO | Listening for connections at: tcp://ms29seo-PC:61616?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector openwire started
 INFO | Listening for connections at: amqp://ms29seo-PC:5672?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector amqp started
 INFO | Listening for connections at: stomp://ms29seo-PC:61613?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector stomp started
 INFO | Listening for connections at: mqtt://ms29seo-PC:1883?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector mqtt started
 WARN | ServletContext@o.e.j.s.ServletContextHandler@3a460b07{/,null,STARTING} has uncovered http methods for path: /
 INFO | Listening for connections at ws://ms29seo-PC:61614?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector ws started
 INFO | Apache ActiveMQ 5.14.0 (localhost, ID:ms29seo-PC-3384-1472177182332-0:1) started
 INFO | For help or more information please see: http://activemq.apache.org
 INFO | No Spring WebApplicationInitializer types detected on classpath
 INFO | ActiveMQ WebConsole available at http://0.0.0.0:8161/
 INFO | ActiveMQ Jolokia REST API available at http://0.0.0.0:8161/api/jolokia/
 INFO | Initializing Spring FrameworkServlet 'dispatcher'
 INFO | No Spring WebApplicationInitializer types detected on classpath
 INFO | jolokia-agent: Using policy access restrictor classpath:/jolokia-access.xml

```

Windows 환경에서는 `Ctrl + C`를 누르면 Apache ActiveMQ를 Stop 시킬 수 있습니다.

```bat
 INFO | Apache ActiveMQ 5.14.0 (localhost, ID:ms29seo-PC-3402-1472177257124-0:1) is shutting down
 INFO | Connector openwire stopped
 INFO | Connector amqp stopped
 INFO | Connector stomp stopped
 INFO | Connector mqtt stopped
 INFO | Connector ws stopped
 INFO | PListStore:[d:\data\activemq\apache-activemq-5\bin\..\data\localhost\tmp_storage] stopped
 INFO | Stopping async queue tasks
 INFO | Stopping async topic tasks
 INFO | Stopped KahaDB
 INFO | Apache ActiveMQ 5.14.0 (localhost, ID:ms29seo-PC-3402-1472177257124-0:1) uptime 1 minute
 INFO | Apache ActiveMQ 5.14.0 (localhost, ID:ms29seo-PC-3402-1472177257124-0:1) is shutdown
 INFO | Closing org.apache.activemq.xbean.XBeanBrokerFactory$1@7c7be4ce: startup date [Fri Aug 26 11:07:34 KST 2016]; root of context hierarchy
 INFO | Destroying Spring FrameworkServlet 'dispatcher'

```

## Create ActiveMQ Broker

### create broker

```bat
# -- create broker node
> cd d:\data\activemq\apache-activemq-5
> bin\activemq.bat create d:\data\activemq\broker-1
Java Runtime: Oracle Corporation 1.7.0_80 d:\data\java\jdk1.7.0_80\jre
  Heap sizes: current=1005568k  free=989808k  max=1005568k
    JVM args: -Dcom.sun.management.jmxremote -Xms1G -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=d:\data\activemq\apache-activemq-5\bin\..\conf\login.config -Dactivemq.classpath=d:\data\activemq\apache-activemq-5\bin\..\conf;d:\data\activemq\apache-activemq-5\bin\../conf;d:\data\activemq\apache-activemq-5\bin\../conf; -Dactivemq.home=d:\data\activemq\apache-activemq-5\bin\.. -Dactivemq.base=d:\data\activemq\apache-activemq-5\bin\.. -Dactivemq.conf=d:\data\activemq\apache-activemq-5\bin\..\conf -Dactivemq.data=d:\data\activemq\apache-activemq-5\bin\..\data -Djava.io.tmpdir=d:\data\activemq\apache-activemq-5\bin\..\data\tmp
Extensions classpath:
  [d:\data\activemq\apache-activemq-5\bin\..\lib,d:\data\activemq\apache-activemq-5\bin\..\lib\camel,d:\data\activemq\apache-activemq-5\bin\..\lib\optional,d:\data\activemq\apache-activemq-5\bin\..\lib\web,d:\data\activemq\apache-activemq-5\bin\..\lib\extra]
ACTIVEMQ_HOME: d:\data\activemq\apache-activemq-5\bin\..
ACTIVEMQ_BASE: d:\data\activemq\apache-activemq-5\bin\..
ACTIVEMQ_CONF: d:\data\activemq\apache-activemq-5\bin\..\conf
ACTIVEMQ_DATA: d:\data\activemq\apache-activemq-5\bin\..\data
Running create broker task...
Creating directory: D:\data\activemq\broker-1
Creating directory: D:\data\activemq\broker-1\bin
Creating directory: D:\data\activemq\broker-1\conf
Creating new file: D:\data\activemq\broker-1\bin\broker-1.bat
Creating new file: D:\data\activemq\broker-1\bin\broker-1
Copying from: D:\data\activemq\apache-activemq-5\conf\activemq.xml
          to: D:\data\activemq\broker-1\conf\activemq.xml
Copying from: D:\data\activemq\apache-activemq-5\conf\broker-localhost.cert
          to: D:\data\activemq\broker-1\conf\broker-localhost.cert
Copying from: D:\data\activemq\apache-activemq-5\conf\broker.ks
          to: D:\data\activemq\broker-1\conf\broker.ks
Copying from: D:\data\activemq\apache-activemq-5\conf\broker.ts
          to: D:\data\activemq\broker-1\conf\broker.ts
Copying from: D:\data\activemq\apache-activemq-5\conf\client.ks
          to: D:\data\activemq\broker-1\conf\client.ks
Copying from: D:\data\activemq\apache-activemq-5\conf\client.ts
          to: D:\data\activemq\broker-1\conf\client.ts
Copying from: D:\data\activemq\apache-activemq-5\conf\credentials-enc.properties
          to: D:\data\activemq\broker-1\conf\credentials-enc.properties
Copying from: D:\data\activemq\apache-activemq-5\conf\credentials.properties
          to: D:\data\activemq\broker-1\conf\credentials.properties
Copying from: D:\data\activemq\apache-activemq-5\conf\groups.properties
          to: D:\data\activemq\broker-1\conf\groups.properties
Copying from: D:\data\activemq\apache-activemq-5\conf\java.security
          to: D:\data\activemq\broker-1\conf\java.security
Copying from: D:\data\activemq\apache-activemq-5\conf\jetty-realm.properties
          to: D:\data\activemq\broker-1\conf\jetty-realm.properties
Copying from: D:\data\activemq\apache-activemq-5\conf\jetty.xml
          to: D:\data\activemq\broker-1\conf\jetty.xml
Copying from: D:\data\activemq\apache-activemq-5\conf\jmx.access
          to: D:\data\activemq\broker-1\conf\jmx.access
Copying from: D:\data\activemq\apache-activemq-5\conf\jmx.password
          to: D:\data\activemq\broker-1\conf\jmx.password
Copying from: D:\data\activemq\apache-activemq-5\conf\log4j.properties
          to: D:\data\activemq\broker-1\conf\log4j.properties
Copying from: D:\data\activemq\apache-activemq-5\conf\logging.properties
          to: D:\data\activemq\broker-1\conf\logging.properties
Copying from: D:\data\activemq\apache-activemq-5\conf\login.config
          to: D:\data\activemq\broker-1\conf\login.config
Copying from: D:\data\activemq\apache-activemq-5\conf\users.properties
          to: D:\data\activemq\broker-1\conf\users.properties
```

### Configure broker

별도의 Broker를 생성하였습니다. 위의 로그를 확인해 보면 지정한 디렉토리를 `ACTIVEMQ_BASE`로 사용하고 bin과 conf 디렉토리를 생성하고 conf 디렉토리에 `${ACTIVEMQ_HOME}/conf` 디렉토리의 파일들을 복사해 준 것을 확인할 수 있습니다.

그런데 이렇게 해 놓고도 실제 생성된 Broker를 구동시켜 보면 설정 파일은 `${ACTIVEMQ_HOME}/conf` 디렉토리 파일을 kahaDB의 Data File은 `${ACTIVEMQ_HOME}/data` 디렉토리를 사용합니다. 이것을 새로이 생성한 Broker의 파일을 사용하도록 수정하도록 변경하겠습니다.

> NOTE: 이렇게 하는 이유는 위에서도 언급했지만 Apache ActiveMQ 를 Update 할 때 영향도를 최소화 하기 위해서 입니다.

생성된 Broker의 `d:\data\activemq\broker-1\bin\broker-1.bat` 스크립트를 수정하도록 하겠습니다. 

```bat
@echo off
set ACTIVEMQ_HOME="D:/data/activemq/apache-activemq-5"
set ACTIVEMQ_BASE="D:/data/activemq/broker-1"
set ACTIVEMQ_CONF=%ACTIVEMQ_BASE%/conf
set ACTIVEMQ_DATA=%ACTIVEMQ_BASE%/data

REM Enable remote debugging
REM set ACTIVEMQ_DEBUG_OPTS="-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"

REM Add system properties for this instance here (if needed), e.g
REM set ACTIVEMQ_OPTS_MEMORY="-Xms256M -Xmx1G"
REM set ACTIVEMQ_OPTS="%ACTIVEMQ_OPTS_MEMORY% -Dorg.apache.activemq.UseDedicatedTaskRunner=true -Djava.util.logging.config.file=logging.properties"

set PARAM=%1
:getParam
shift
if "%1"=="" goto end
set PARAM=%PARAM% %1
goto getParam
:end

%ACTIVEMQ_HOME%/bin/activemq %PARAM%
```

위와 같이 수정하시기 바랍니다.

### start broker

```bat
# -- start broker-1
> cd d:\data\activemq\broker-1
> bin\broker-1.bat start
Java Runtime: Oracle Corporation 1.7.0_80 d:\devenv\java\jdk1.7.0_80\jre
  Heap sizes: current=1005568k  free=989808k  max=1005568k
    JVM args: -Dcom.sun.management.jmxremote -Xms1G -Xmx1G -Djava.util.logging.config.file=logging.properties -Djava.security.auth.login.config=D:/data/activemq/broker-1/conf\login.config -Dactivemq.classpath=D:/data/activemq/broker-1/conf;D:/data/activemq/broker-1/conf;D:/data/activemq/apache-activemq-5/conf; -Dactivemq.home=D:/data/activemq/apache-activemq-5 -Dactivemq.base=D:/data/activemq/broker-1 -Dactivemq.conf=D:/data/activemq/broker-1/conf -Dactivemq.data=D:/data/activemq/broker-1/data -Djava.io.tmpdir=D:/data/activemq/broker-1/data\tmp
Extensions classpath:
  [D:\data\activemq\broker-1\lib,D:\data\activemq\apache-activemq-5\lib,D:\data\activemq\broker-1\lib\camel,D:\data\activemq\broker-1\lib\optional,D:\data\activemq\broker-1\lib\web,D:\data\activemq\broker-1\lib\extra,D:\data\activemq\apache-activemq-5\lib\camel,D:\data\activemq\apache-activemq-5\lib\optional,D:\data\activemq\apache-activemq-5\lib\web,D:\data\activemq\apache-activemq-5\lib\extra]
ACTIVEMQ_HOME: D:\data\activemq\apache-activemq-5
ACTIVEMQ_BASE: D:\data\activemq\broker-1
ACTIVEMQ_CONF: D:\data\activemq\broker-1\conf
ACTIVEMQ_DATA: D:\data\activemq\broker-1\data
Loading message broker from: xbean:activemq.xml
 INFO | Refreshing org.apache.activemq.xbean.XBeanBrokerFactory$1@770ce6fc: startup date [Fri Aug 26 11:19:04 KST 2016]; root of context hierarchy
 INFO | Using Persistence Adapter: KahaDBPersistenceAdapter[D:\data\activemq\broker-1\data\kahadb]
 INFO | PListStore:[D:\data\activemq\broker-1\data\broker-1\tmp_storage] started
 INFO | Apache ActiveMQ 5.14.0 (broker-1, ID:ms29seo-PC-3497-1472177947868-0:1) is starting
 INFO | Listening for connections at: tcp://ms29seo-PC:61616?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector openwire started
 INFO | Listening for connections at: amqp://ms29seo-PC:5672?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector amqp started
 INFO | Listening for connections at: stomp://ms29seo-PC:61613?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector stomp started
 INFO | Listening for connections at: mqtt://ms29seo-PC:1883?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector mqtt started
 WARN | ServletContext@o.e.j.s.ServletContextHandler@2566d85e{/,null,STARTING} has uncovered http methods for path: /
 INFO | Listening for connections at ws://ms29seo-PC:61614?maximumConnections=1000&wireFormat.maxFrameSize=104857600
 INFO | Connector ws started
 INFO | Apache ActiveMQ 5.14.0 (broker-1, ID:ms29seo-PC-3497-1472177947868-0:1) started
 INFO | For help or more information please see: http://activemq.apache.org
 INFO | No Spring WebApplicationInitializer types detected on classpath
 INFO | ActiveMQ WebConsole available at http://0.0.0.0:8161/
 INFO | ActiveMQ Jolokia REST API available at http://0.0.0.0:8161/api/jolokia/
 INFO | Initializing Spring FrameworkServlet 'dispatcher'
 INFO | No Spring WebApplicationInitializer types detected on classpath
 INFO | jolokia-agent: Using policy access restrictor classpath:/jolokia-access.xml
```

### stop broker

`Ctrl + C`를 눌러 종료합니다.



