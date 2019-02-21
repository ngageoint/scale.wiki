Pre-release testing is a somewhat arduous process. The current best practice is to leverage the Mesosphere Universal Installer (https://docs.mesosphere.com/1.10/installing/evaluation/aws/) to test against all supported DCOS versions with ephemeral AWS clusters. This should include both Enterprise and Community versions.

The following minimal marathon.json may be used for one-shot deployment of Scale into a fresh cluster:

```
{
  "env": {
    "SCALE_DB_USER": "scale",
    "LOGSTASH_DOCKER_IMAGE": "gisjedi/scale-logstash",
    "SCALE_DB_NAME": "scale",
    "SCALE_VHOST": "scale.marathon.mesos",
    "DCOS_PACKAGE_FRAMEWORK_NAME": "scale",
    "ENABLE_BOOTSTRAP": "true",
    "DEPLOY_WEBSERVER": "true",
    "MARATHON_SERVERS": "http://marathon.mesos:8080,https://marathon.mesos:8443",
    "SCALE_WEBSERVER_MEMORY": "2048",
    "SCALE_DB_PASS": "scale",
    "SECRETS_SSL_WARNINGS": "false",
    "SCALE_DB_PORT": "5432",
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
        "value": "ps -ef | grep scale_scheduler | grep -v grep"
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

