# Mesos Roles and Service accounts

In an enterprise environment with the need to support multi-tenancy, it is likely that administrative teams will want to cordon off a portion of their cluster for baseline batch-processing workloads. To do this, it will be necessary to define Resource Reservations (either Static or Dynamic) that are associated with a principal and desired role. For more background on reservations, check out https://docs.mesosphere.com/1.12/deploying-services/multi-tenancy-primitives/.

The following DCOS CLI commands will get you set up with all the necessary primitives:

```
# Create account (principal) and credentials for authentication
dcos security org service-accounts keypair service-account-private.pem service-account-public.pem
dcos security org service-accounts create -p service-account-public.pem -d "Service account for Scale data processing framework" service-account
dcos security secrets create-sa-secret --strict service-account-private.pem service-account service-account-secret

# Test with SUPERUSER perms on user
dcos security org users grant service-account dcos:superuser full

# Login as newly created user for agent reservation
chmod 400 service-account-private.pem 
dcos auth login --username=service-account --private-key=service-account-private.pem
cat << EOF > consume-node.py
#!/usr/bin/env python

import sys
import subprocess

import requests

# Fully reserve node for Scale
# 1st parameter is the principal used to reserve
# 2nd parameter is the role to user
# 3rd parameter is the agent to reserve
# 4th parameter is the agent resources to consume (default is all,comma-delmited)

# Process flow:
# - Identify resources
# - Replace template placeholders for username
# - Replace scalar placeholders for full agent resources

user = sys.argv[1]
role = sys.argv[2]
agent_id = sys.argv[3]
resources = None
if len(sys.argv) > 4:
    resources = sys.argv[4].split(',')

token = subprocess.check_output("dcos config show core.dcos_acs_token", shell=True).strip().decode("utf-8")
base_url = subprocess.check_output("dcos config show core.dcos_url", shell=True).strip().decode("utf-8")
headers = {"Authorization": "token=%s" % token} 

result = requests.get("%s/agent/%s/slave(1)/state" % (base_url, agent_id), headers=headers, verify=False)
slave_state = result.json()

template = {
  "type": "RESERVE_RESOURCES",
  "reserve_resources": {
    "agent_id": {
      "value": agent_id
    },
    "resources": []
  }
}

for resource in slave_state['unreserved_resources_full']:
    name = resource['name']
    if resources is None or name in resources:
        resource['reservation'] = {'principal':user}
        resource['role'] = role
        template['reserve_resources']['resources'].append(resource)
    else:
        print('Skipping unlisted resource %s' % name)

print(template)

result = requests.post("%s/mesos/api/v1" % base_url, json=template, headers=headers, verify=False)

print(result.text)
EOF
# Ensure that you replace the 3rd parameter with the agent you want to reserve
# It must be completely free of other tasks to reserve.
python consume-node.py service-account service-account 88c96f35-9371-4928-af35-a4f1fd3fbad4-S1
```

Once the agent has been reserved the Scale scheduler must be launched with both the service account secret and the created Mesos role. The following `marathon.json` snippet (non-relevant sections replaced with `...`) should accomplish that based on the above configuration:

```
{
  "env": {
    "SERVICE_SECRET": {
      "secret": "secret0"
    },
    "MESOS_ROLE": "service-account",
...
  },
  "id": "/scale",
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
      "image": "localhost:5000/gisjedi/scale",
      "forcePullImage": true,
      "privileged": false,
      "parameters": []
    }
  },
...
  "secrets": {
    "secret0": {
      "source": "service-account-secret"
    }
  },
...
}
```

