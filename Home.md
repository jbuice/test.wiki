# Telos EVM Pre-Synced Package

## Recommended Machine Specs: 
* 1TB SSD (nvme preferred)
* 32 GB RAM
* Faster clock speeds preferred over core count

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

## Download the full, pre-synced repository. 
Contact the Telos Core Developers team for an updated link.

untar/gzip the telosevm.tgz file

tar -zxvf /path/to/file/telosevm.tgz -C /destination/path

As of this writing, the unziped version of this file will be ~335GB.

Contents:

data - Contains all nodeos_data (266GB) and all elastic_data (64GB)
elastic - Elastic Search 8.x binaries and configuration
kibana - Kibana 8.x binaries and configuration.
nodeos - Telos Nodeos binary and configuration
telos-evm-rpc - Telos EVM RPC service
telosevm-translator - Telos EVM translator service. This sevice is responsible for extracting all EVM trasactions from the Telos Zero layer to be accessed by the EVM RPC service.


Update and Build:

1. cd to the telos-evm-rpc directory
1. run `git pull`
1. run `yarn`
