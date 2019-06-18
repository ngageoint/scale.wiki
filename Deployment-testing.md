# Deployment Testing

Full testing of the Scale system is a somewhat arduous process. There are multiple sub-components that Scale depends on for state persistence and log capture. At its core, Scale consists of 5 main components:

* Scheduler
* Silo API
* Scale API
* UI Frontend
* Message Handlers

These components are logically separated into 3 GitHub repositories:

* Scale Scheduler, API and Message Handlers (github.com/ngageoint/scale)
* Silo API (github.com/ngageoint/seed-silo)
* Scale UI (github.com/ngageoint/scale-ui)

The reasons for this split are primarily to allow individual teams to independently iterate on their respective projects without undue interdependence. Ultimately, for the purposes of simplified Scale deployments and testing these individual projects are all deployed into DCOS via the container that contains the Scale scheduler.

We have hard dependencies on a number of additional services as, that in a default deployment are installed by default:

* Postgresql
* RabbitMQ
* Elasticsearch
* Fluentd

_Hashicorp Vault is an additional dependency if your system is going to leverage secrets and must be tested before any release._

This is a high-level view of the system. Throughout the following walk-through, I'll try to call out the places you can substitute other choices in specific cases.

## Full Scale Deploy

The following steps outline the quickest path to a complete deploy of Scale.

Assumptions:
* DCOS 1.11+ cluster w/Admin login
* DCOS package Marathon LB installed
* DCOS Public Agents configured to support dynamic subdomains by having wildcard DNS entry
* Experience deploying, scaling and removing services in DCOS

Tips:
* Deploys speeds can be vastly improved by using an in-cluster Docker Hub mirror proxy. Read to the bottom of the README for how you need to adjust your Docker image references to accomodate. https://github.com/gisjedi/docker-registry-mirror
* Ensure DCOS is free of any `scale-*` services. Delete it all. This will eliminate any legacy data for testing and cause your deploys to progress much faster.

Checklist:
1. Deploy minimal `marathon.json` into DCOS via Services (https://your-dcos/services) or DCOS CLI:
```
{
  "healthChecks": [
    {
      "gracePeriodSeconds": 300,
      "intervalSeconds": 30,
      "timeoutSeconds": 20,
      "maxConsecutiveFailures": 3,
      "protocol": "COMMAND",
      "command": {
        "value": "ps -ef | grep 'manage.py scale_scheduler' | grep -v grep > /dev/null"
      }
    }
  ],
  "env": {
    "SCALE_VHOST": "scale.marathon.mesos",
    "DCOS_PACKAGE_FRAMEWORK_NAME": "scale-test",
    "ENABLE_BOOTSTRAP": "true",
    "ADMIN_PASSWORD": "admin"
  },
  "gpus": 0,
  "disk": 0,
  "mem": 1024,
  "cpus": 1,
  "container": {
    "volumes": [],
    "docker": {
      "image": "geointdev/scale",
      "forcePullImage": true,
      "privileged": false
    },
    "type": "DOCKER"
  },
  "instances": 1,
  "id": "/scale-test"
}
```
1. Wait for all services to be healthy. Some may cycle a few times due to the timing of the launch of dependent services such as fluentd on elasticsearch. You should see `scale`, `scale-db`, `scale-elasticsearch`, `scale-fluentd`, `scale-rabbitmq`, `scale-ui`, `scale-webserver`.
1. Once all services are healthy in DCOS, you can browse to the location you specified in the `SCALE_VHOST` environment variable. 
1. The Scale UI should appear and prompt you for a login. Use the default superuser admin username (`admin`) and password (`admin`) as configured via the `ADMIN_PASSWORD` environment variable.







The current best practice is to leverage the Mesosphere Universal Installer (https://docs.mesosphere.com/1.10/installing/evaluation/aws/) to test against all supported DCOS versions with ephemeral AWS clusters. This should include both Enterprise and Community versions.

The following minimal marathon.json may be used for one-shot deployment of Scale into a fresh cluster:

```
{
  "env": {
    "LOGSTASH_DOCKER_IMAGE": "gisjedi/scale-logstash",
    "SCALE_VHOST": "scale.marathon.mesos",
    "DCOS_PACKAGE_FRAMEWORK_NAME": "scale",
    "ENABLE_BOOTSTRAP": "true",
    "DEPLOY_WEBSERVER": "true",
    "MARATHON_SERVERS": "http://marathon.mesos:8080,https://marathon.mesos:8443",
    "SCALE_WEBSERVER_MEMORY": "2048",
    "SCALE_WEBSERVER_CPU": "1"
  },
  "labels": {
    "DCOS_PACKAGE_FRAMEWORK_NAME": "scale"
  },
  "id": "/scale",
  "connected": true,
  "recovered": false,
  "TASK_UNREACHABLE": 0,
  "acceptedResourceRoles": [
    "*"
  ],
  "args": [
    "scale_scheduler"
  ],
  "backoffFactor": 1.15,
  "backoffSeconds": 1,
  "constraints": [
    [
      "hostname",
      "UNIQUE"
    ]
  ],
  "container": {
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "gisjedi/scale",
      "forcePullImage": true,
      "privileged": false,
      "parameters": []
    }
  },
  "cpus": 1,
  "disk": 0,
  "healthChecks": [
    {
      "gracePeriodSeconds": 300,
      "intervalSeconds": 30,
      "maxConsecutiveFailures": 3,
      "timeoutSeconds": 20,
      "delaySeconds": 15,
      "protocol": "COMMAND",
      "command": {
        "value": "ps -ef | grep 'manage.py scale_scheduler' | grep -v grep"
      }
    }
  ],
  "instances": 1,
  "maxLaunchDelaySeconds": 3600,
  "mem": 1024,
  "gpus": 0,
  "networks": [
    {
      "mode": "host"
    }
  ],
  "portDefinitions": [
    {
      "name": "default",
      "protocol": "tcp",
      "port": 10103
    }
  ],
  "requirePorts": false,
  "upgradeStrategy": {
    "maximumOverCapacity": 1,
    "minimumHealthCapacity": 1
  },
  "killSelection": "YOUNGEST_FIRST",
  "unreachableStrategy": {
    "inactiveAfterSeconds": 0,
    "expungeAfterSeconds": 0
  },
  "fetch": []
}
```

## 5.9.2 Testing locally

```
{
  "env": {
    "SCALE_DB_USER": "scale",
    "LOGSTASH_DOCKER_IMAGE": "localhost:5000/geoint/scale-logstash:5.9.2",
    "ELASTICSEARCH_DOCKER_IMAGE": "localhost:5000/library/elasticsearch:6.6.2",
    "SCALE_VHOST": "scale.omega.aisohio.net",
    "DCOS_PACKAGE_FRAMEWORK_NAME": "scale",
    "ENABLE_BOOTSTRAP": "true",
    "DEPLOY_WEBSERVER": "true",
    "MARATHON_SERVERS": "http://marathon.mesos:8080,https://marathon.mesos:8443",
    "SCALE_ELASTICSEARCH_LB": "true",
    "SCALE_WEBSERVER_MEMORY": "2048",
    "SCALE_DB_PASS": "scale",
    "SCALE_ELASTICSEARCH_VERSION": "2",
    "SCALE_WEBSERVER_CPU": "1",
    "SCALE_ELASTICSEARCH_URLS": "http://scale-elasticsearch.marathon.l4lb.thisdcos.directory:9200"
  },
  "labels": {
    "DCOS_PACKAGE_FRAMEWORK_NAME": "scale"
  },
  "id": "/scale",
  "connected": true,
  "recovered": false,
  "TASK_UNREACHABLE": 0,
  "acceptedResourceRoles": [
    "*"
  ],
  "args": [
    "scale_scheduler"
  ],
  "backoffFactor": 1.15,
  "backoffSeconds": 1,
  "constraints": [
    [
      "hostname",
      "UNIQUE"
    ]
  ],
  "container": {
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "localhost:5000/geoint/scale:5.9.2",
      "forcePullImage": true,
      "privileged": false,
      "parameters": []
    }
  },
  "cpus": 1,
  "disk": 0,
  "healthChecks": [
    {
      "gracePeriodSeconds": 300,
      "intervalSeconds": 30,
      "maxConsecutiveFailures": 3,
      "timeoutSeconds": 20,
      "delaySeconds": 15,
      "protocol": "COMMAND",
      "command": {
        "value": "ps -ef | grep 'manage.py scale_scheduler' | grep -v grep >/dev/null"
      }
    }
  ],
  "instances": 1,
  "maxLaunchDelaySeconds": 3600,
  "mem": 1024,
  "gpus": 0,
  "networks": [
    {
      "mode": "host"
    }
  ],
  "portDefinitions": [
    {
      "name": "default",
      "protocol": "tcp",
      "port": 10103
    }
  ],
  "requirePorts": false,
  "upgradeStrategy": {
    "maximumOverCapacity": 1,
    "minimumHealthCapacity": 1
  },
  "killSelection": "YOUNGEST_FIRST",
  "unreachableStrategy": {
    "inactiveAfterSeconds": 0,
    "expungeAfterSeconds": 0
  },
  "fetch": []
}
```
You also need Elasticsearch deployed:

```
{
  "env": {
    "ES_JAVA_OPTS ": "-Xms512m -Xmx512m"
  },
  "id": "/scale-elasticsearch",
  "backoffFactor": 1.15,
  "backoffSeconds": 1,
  "container": {
    "portMappings": [
      {
        "containerPort": 9200,
        "hostPort": 0,
        "labels": {
          "VIP_0": "//scale-elasticsearch:9200"
        },
        "protocol": "tcp",
        "servicePort": 10104
      }
    ],
    "type": "DOCKER",
    "volumes": [],
    "docker": {
      "image": "elasticsearch:2-alpine",
      "forcePullImage": false,
      "privileged": false,
      "parameters": []
    }
  },
  "cpus": 1,
  "disk": 0,
  "healthChecks": [
    {
      "gracePeriodSeconds": 300,
      "intervalSeconds": 60,
      "maxConsecutiveFailures": 3,
      "portIndex": 0,
      "timeoutSeconds": 20,
      "delaySeconds": 15,
      "protocol": "MESOS_HTTP",
      "ipProtocol": "IPv4"
    }
  ],
  "instances": 1,
  "maxLaunchDelaySeconds": 3600,
  "mem": 1024,
  "gpus": 0,
  "networks": [
    {
      "mode": "container/bridge"
    }
  ],
  "requirePorts": false,
  "upgradeStrategy": {
    "maximumOverCapacity": 1,
    "minimumHealthCapacity": 1
  },
  "killSelection": "YOUNGEST_FIRST",
  "unreachableStrategy": {
    "inactiveAfterSeconds": 0,
    "expungeAfterSeconds": 0
  },
  "fetch": [],
  "constraints": []
}
```