# Requirements

The installation script requires Ubuntu 14.04+ (it should work on older versions, but was not tested).

A ``deployment_scripts/local_deploy.sh`` script will be used from https://github.com/Scalarm/scalarm.

# Architecture
Scalarm will use puma and thin Rails servers, listening on unix sockets:
* /tmp/scalarm_information_service.sock (thin)
* /tmp/scalarm_storage_manager.sock (thin)
* /tmp/scalarm_experiment_manager.sock (puma)
* /tmp/scalarm_data_explorer.sock (puma)
* /tmp/scalarm_experiment_supervisor.sock (puma)

Nginx will be started using that sockets to serve HTTPS on addresses:
* https://localhost/information -> Information Service
* https://localhost/storage -> Storage Manager
* https://localhost/ -> Experiment Manager
* https://localhost/data_explorer -> Data Explorer
* https://localhost/pathfinder -> Pathfinder (aka. Experiment Supervisor)

Self-signed key/certificate pair located in ``deployment_scripts/nginx/server.key`` and ``deployment_scripts/nginx/server.crt`` will be used.

# Configuration

Environmental variables listed in file ``env.source.example`` (main and from nginx section) should be set.

## Defaults
By default, Scalarm will be installed in ``$HOME`` directory and will be working on https://localhost.

## Common options
* to set prefix for Scalarm directories, set ``SCALARM_ROOT`` variable to some directory path
* to use Scalarm outside of localhost, set ``PUBLIC_NGINX_ADDRESS`` to public hostname/IP - e.g. ``export PUBLIC_NGINX_ADDRESS=192.168.0.1``


# Installation

```
wget https://github.com/Scalarm/scalarm/archive/nginx-paths.tar.gz
tar -zxvf nginx-paths.tar.gz
scalarm-nginx-paths/deployment_scripts/local_deploy.sh
```