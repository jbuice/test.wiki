# Telos EVM Pre-Synced Package

## Recommended Machine Specs: 
* 1TB SSD (nvme preferred)
* 32 GB RAM
* Faster clock speeds preferred over core count
* As of this writing (October 9, 2023), the uncompressed data is ~335GB.

## Prerequisites: 
* Install redis
  * `sudo apt install redis`
* Install Node Version Manager and install Node version 18 along with pm2 and yarn
  * `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`
  * `export NVM_DIR="$HOME/.nvm"`
  * `[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm`
  * `[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion`
  * `nvm install 18`
  * `npm install pm2 yarn -g`

## Download the full, pre-synced repository and untar. 
Contact the Telos Core Developers team for an updated link.

untar/gzip the telosevm.tgz file: `tar -zxvf /path/to/file/telosevm.tgz -C /destination/path`

* Contents:
  * **data** - Contains all **nodeos_data** (266GB) and all **elastic_data** (64GB)
  * **elastic** - Elastic Search 8.x binaries and configuration
  * **kibana** - Kibana 8.x binaries and configuration.
  * **nodeos** - Telos Nodeos binary and configuration
  * **telos-evm-rpc** - Telos EVM RPC service
  * **telosevm-translator** - Telos EVM translator service. This service is responsible for extracting all EVM transactions from the Telos Zero layer to be accessed by the EVM RPC service.

## Update and Build:

1. cd to the **telos-evm-rpc** directory
1. run `git pull`
1. run `yarn`
1. cd to the **telosevm-translator** directory
1. run `git pull`
1. run `yarn`

## A note about permissions
It is recommended to run all the following services under a common account and directory permissions structure. Create something like a `telos` user where admins can `sudo su - telos` and perform administrative functions.

## Set config paths as needed
Important configuration files are as follows:

* Elastic
  * /telosevm/elastic/es1/config/elasticsearc.yml
    * Set `cluster.name` to whatever you desire. Changing this will also change the log file names.
    * By default the data path is set to: `path.data: /telosevm/data/elastic_data/es1`
    * By default the log path is set to: `path.logs: /telosevm/elastic/es1/logs`
    * For simplicity, xpack security is disabled and Elastic port 9200 is limited to localhost and can also be managed by firewall. For setting up your own security needs, please see this guide: https://www.elastic.co/guide/en/elasticsearch/reference/current/security-minimal-setup.html
  * The Java Heap size has been changed from default here: `/telosevm/elastic/es1/config/jvm.options.d/heap.options` to 24GB. You may modify it as needed.

## Firewall Ports Required
This package is meant to serve as an all-in-one RPC node. If services are going to be split between servers for performance or other reasons, the follow ports will be required. 
* 8888 - Nodeos API
* 9876 - Nodeos Peering
* 19000 - Nodeos State History
* 9200 - Elastic Search
* 5601 - Kibana HTTP
* 7000 - Telos EVM RPC
* 7400 - Telos EVM RPC Websocket
* 7300 - Telos EVM Translator Websocket



