# Throughput

In the interest of comparing how Docker jobs are run between DCOS and Kubernetes, we are going to run 1000 jobs through a fresh clusters. We are primarily interested in the overhead of launching containers, so we are using a single node and queueing up all the jobs for the respective scheduler to run as quickly as possible. This will be done on clusters with all agent nodes deployed as m4.xlarge in AWS.

Kubernetes deployment: https://aws.amazon.com/quickstart/architecture/heptio-kubernetes/
DCOS deployment:
AWS Node Type: m4.xlarge