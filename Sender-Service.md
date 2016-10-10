#  Sender-Service

--------

1. [Class / Flow diagram](http://github.com/anshulgarg19/code-beans/wiki/Sender-Service#class--/--flow-diagram)
2. [How to use](http://github.com/anshulgarg19/code-beans/wiki/Sender-Service#how-to-use)


----------------

## How to use

1. Add a config file [``` rabbitmq-listener.properties ```](http://gitlabweb.infoedge.com/99acres/Helix/blob/develop/amqp-listener/src/main/resources/rabbitmq-listener-default.properties) in classpath.

2. Add ``` helix-listener.jar ``` in project dependency.

    ```xml
    <repository>
           <id>central</id>
           <name>bmsftplocal.infoedge.com-releases</name>
           <url>http://192.168.2.103:8081/artifactory/ext-release</url>
    </repository>
    
    <dependency>
           <groupId>com.infoedge.p99acres</groupId>
           <artifactId>helix-listener</artifactId>
           <version>2.2</version>
    </dependency>
    ```

3. Add a class which implements [```Processor```](http://gitlabweb.infoedge.com/99acres/Helix/blob/develop/amqp-listener/src/main/java/com/infoedge/p99acres/amqp/listener/common/Processor.java).

```java
@Service
@QueueQualifier({"notification.web", "notification.push"}) // array of queue names
public class AProcessor implements Processor {
    public ProcessorResponse process(String messageJson) {
        ....
        return ProcessorResponse.builder().processed().build();
        // more options of ProcessorResponse
            // ProcessorResponse.builder().requeue().build();
           // ProcessorResponse.builder().enqueue(exchange, routingKey, messageJson).build();
    }
}
```

Sample of ```rabbitmq-listener.properties```

```properties

###################################################################################
################# RabbitMQ Connection Configurations ##############################
###################################################################################

###### Local server configuration
helix.rabbitmq.host = localhost
helix.rabbitmq.port = 5672
helix.rabbitmq.credential.user = test_user
helix.rabbitmq.credential.password = test_user


###################################################################################
################# Queue and Listener Configurations ###############################
###################################################################################

# Comma separated queues name
helix.rabbitmq.queues = notification.push, notification.web

# Number of max concurrent consumers per queue, default 1
helix.rabbitmq.messageListenerContainer.maxConcurrentConsumers=10

# Number of concurrent consumers per queue, default 1
helix.rabbitmq.messageListenerContainer.concurrentConsumers.notification.push=2
helix.rabbitmq.messageListenerContainer.concurrentConsumers.notification.web=2

# acknowledgeMode to be sent after listening, should be one of 'NONE', 'MANUAL', 'AUTO'
# default is 'MANUAL', acknowledgement will be sent after processing the message,
#helix.rabbitmq.messageListenerContainer.acknowledgeMode.notification = NONE

```
--------

## Class / Flow diagram

--------

![rabbitmq-listener](http://gitlabweb.infoedge.com/uploads/99acres/Helix/6adb9ee98c/rabbitmq-listener.png)

--------
