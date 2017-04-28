# NVIDIA CUDA support with Mesos Docker Containerizer

NVIDIA provides a shim to enable GPU accelerated CUDA applications to run within Docker. This consists of a NVIDIA volume plugin and a CLI wrapper around the standard Docker CLI. With this CLI and use of the Docker base images provided by NVIDIA, it is possible to run GPU accelerated algorithms within Scale.

## Prerequisites

- NVIDIA Kernel Driver for your GPU. This is GRID K520 for g2.2xlarge AWS instance.

## Installation

The following steps assume a RHEL/CentOS environment, but further instructions can be found at NVIDIA CUDA repo for other distros. Please note that these steps must be performed on ALL Mesos Agents with GPUS within the cluster to ensure uniform support for GPU acceleration. All steps are run as root.

```bash
yum install -y https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.1/nvidia-docker-1.0.1-1.x86_64.rpm
systemctl enable nvidia-docker
echo "MESOS_DOCKER=nvidia-docker" >> /opt/mesosphere/etc/mesos-slave-common
reboot
```

Once your node comes back online you can verify that the `nvidia-docker` will be used with the following command (nothing will be shown if `nvidia-docker` isn't active):

```bash
ps -ef | grep mesos-docker-executor | grep nvidia-docker
```

You can verify the support is actually working within Docker using the following command:

```bash
nvidia-docker run -it nvidia/cuda:7.0-cudnn4-runtime-centos7 nvidia-smi
```
