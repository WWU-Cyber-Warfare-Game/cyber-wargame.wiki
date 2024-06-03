# Overview

## Instances
An instance is the compute servers that the project is deployed on. Instances are virtual machines that have a volume (virtual disk) associated with them.

## Images
An OS snapshot. Currently the deployed instances associated with the project use Debian11-XRDP

## Volumes
A filesystem/disk snapshot. Currently the deployed instances have a volume size of 8GB

## Snapshots
A copy of the image and/or volume. Currently a cyber-wargame-snapshot exists to provide a base installation of the required technology/packages

## Network
Currently deployed on the provider network. This network has internet access via the piscesVPN

## Keys
The instances on the cyberange can be configured to use an SSH key-pair. The private key is only recieved on creation of the key-pair.
----
# Connecting
When connected to the cyber-range piscesVPN, use an RDP client, SSH client (PuTTY), or horizon instance console (high delay) to connect to the instance.

# Deploying
checklist:
- Use the cyber-wargame-snap when creating an instance
- Updated ENV files (strapi & frontend) with host, api keys
- Installed dependencies (npm i)
- ENV=PRODUCTION
- Production files built (npm run build) in front & back ends
- npm run start

# Tips
- To run a process in the background, use a service such as nohup or htop. Keep track of the process(es) created, consider writing (or modifying an existing) a shell script



