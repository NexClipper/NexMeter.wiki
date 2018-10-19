# Java Application 성능 향상

## System Entropy 확보

각 워커노드마다

```
yum install epel-release -y
yum install haveged -y
chkconfig haveged on
systemctl start haveged
```

## Cpu 알로케이션 증가시키기

[https://github.com/mesosphere/marathon/blob/master/docs/docs/cfs.md](https://github.com/mesosphere/marathon/blob/master/docs/docs/cfs.md)

Increase CPU allocation
If you have slow-running Docker applications or deployments due to DC/OS upgrade or configuring MESOS_CGROUPS_ENABLE_CFS=true, increase the required CPU amount in your Marathon app definition. Change the "cpus" property of your app definition to a higher value and test if this change solves your issues.

```
각 슬레이브 노드에서,

sudo sed -i 's/MESOS_CGROUPS_ENABLE_CFS=true/MESOS_CGROUPS_ENABLE_CFS=false/g' /opt/mesosphere/etc/mesos-slave-common
sudo systemctl restart dcos-mesos-slave => 구동중에 슬레이브를 재시작 해도 기존 돌고있는 도커에는 아무 해가 없다.
```

## DockerFile 에 Xmx 설정하기.

 - Container 메모리 배정은 Xmx 보다 커야한다. 
 - Xmx 배정이 안된경우 Java 어플리케이션은 Docker 에 limit 로 지정된 memory 를 인식하는게 아니라, 자기가 가용한 메모리 풀이 호스트 메모리로 인식한다.  따라서 메모리를 계속 늘려나가다가 allocate 가 안되는 순간 느려지기 시작함.

```
ENTRYPOINT ["java","-Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=8001","-Xmx400m","-Xms256m","-XX:+CMSClassUnloadingEnabled","-Djava.security.egd=file:/dev/./urandom","-jar","/app.jar"]
```


# 원격디버깅

```
EXPOSE 8080 8001
ENTRYPOINT ["java","-Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=8001","-Xmx400m","-Xms256m","-XX:+CMSClassUnloadingEnabled","-Djava.security.egd=file:/dev/./urandom","-jar","/app.jar"]
```

=> `-Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=8001` => 8001 로 디버깅 포트를 노출함.

그럼, marathon json 에 다음 서비스 포트 추가

```
  "container": {
    "portMappings": [
      {
        "containerPort": 8080,
        "hostPort": 0,
        "protocol": "tcp",
        "servicePort": 12002
      },
      {
        "containerPort": 8001, => 디버깅 포트
        "hostPort": 0,
        "protocol": "tcp",
        "servicePort": 12009
      }
    ],
    "type": "DOCKER"
  },
```

이제, [https://www.eclipse.org/jetty/documentation/9.4.x/debugging-with-eclipse.html](https://www.eclipse.org/jetty/documentation/9.4.x/debugging-with-eclipse.html)

가이드대로 **이클립스에서 원격 디버깅 걸기** 를 하면 로컬에서 디버깅 걸며 개발하듯이 DCOS 에서 돌아가는 소스를 디버깅 걸 수 있다.
