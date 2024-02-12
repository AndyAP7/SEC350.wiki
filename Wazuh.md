## Installation of Wazuh
* curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
(Take note of very long password)


## Loading Wazuh
* Go to 172.16.200.10
* Enter in credentials (user: admin, pass: very long pass)

## Adding groups and agents
* Drop down menu
* Find groups, add groups called Linux
* Find agents, add agent
### Agent Configuration
* Redhat/CentoS
* CentOS 6 or higher (Note, it will work on rocky 8)
* x86_64
* 172.16.200.10
* Linux
* Take note of the command line it has you to do on Web01

## On Web01
* Run the command provided by Wazuh to install the agent on Web01
* Once installed run:
* sudo systemctl daemon-reload
* sudo systemctl enable wazuh-agent
* sudo systemctl start wazuh-agent


