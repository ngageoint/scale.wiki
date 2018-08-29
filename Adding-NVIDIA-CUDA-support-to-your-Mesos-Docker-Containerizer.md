# NVIDIA CUDA support with Mesos Docker Containerizer

NVIDIA provides a shim to enable GPU accelerated CUDA applications to run within Docker. This consists of a NVIDIA volume plugin and a CLI wrapper around the standard Docker CLI. With this CLI and use of the Docker base images provided by NVIDIA, it is possible to run GPU accelerated algorithms within Scale.

## Prerequisites

- NVIDIA Kernel Driver for your GPU. This is GRID K520 for g2.2xlarge AWS instance.

## Installation

The following steps assume a RHEL/CentOS environment, but further instructions can be found at NVIDIA CUDA repo for other distros. Please note that these steps must be performed on ALL Mesos Agents with GPUS within the cluster to ensure uniform support for GPU acceleration. All steps are run as root.

```bash
yum install -y https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.1/nvidia-docker-1.0.1-1.x86_64.rpm
systemctl enable nvidia-docker
systemctl start nvidia-docker
echo "MESOS_DOCKER=nvidia-docker" >> /opt/mesosphere/etc/mesos-slave-common
systemctl restart dcos-mesos-slave
```

## Test

You can verify that the `nvidia-docker` will be used with the following command (nothing will be shown if `nvidia-docker` isn't active):

```bash
ps -ef | grep mesos-docker-executor | grep nvidia-docker
```

You can verify the support is actually working within Docker using the following command:

```bash
nvidia-docker run -it nvidia/cuda:7.0-cudnn4-runtime nvidia-smi
```

You can verify that the support is being recognized by Marathon by launching a service with the following configuration (set instances to count of nodes with GPUs):

```json
{
  "id": "/gpu-test",
  "cmd": "nvidia-smi && sleep 1500",
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "nvidia/cuda:7.0-cudnn4-runtime"
    }
  },
  "cpus": 0.1,
  "disk": 0,
  "instances": 1,
  "mem": 128,
  "gpus": 0,
  "requirePorts": false,
  "portDefinitions": [],
  "networks": [],
  "healthChecks": [],
  "fetch": [],
  "constraints": [
    [
      "hostname",
      "UNIQUE"
    ]
  ]
}
```

Finally, we can create a GPU enabled job type and test it in Scale with the following two service calls:

POST https://dcos/service/scale/api/v6/job-types/
```json
{
    "docker_image": "geoint/scale-gpu-test:1.0.0",
    "manifest": {
        "job": {
            "description": "Validates GPU accessibility by executing nvidia-smi",
            "interface": {
                "command": "nvidia-smi"
            },
            "jobVersion": "1.0.0",
            "maintainer": {
                "email": "jon@gisjedi.com",
                "name": "Jonathan Meyer",
                "organization": "Applied Information Sciences"
            },
            "name": "gpu-test",
            "packageVersion": "1.0.0",
            "resources": {
                "scalar": [
                    {
                        "name": "gpus",
                        "value": 1.0
                    }
                ]
            },
            "tags": [],
            "timeout": 3600,
            "title": "GPU Test"
        },
        "seedVersion": "1.0.0"
    }
}
```

POST https://dcos/service/scale/api/v6/queue/new-job/
```json
{
    "job_type_id": 12
}
```