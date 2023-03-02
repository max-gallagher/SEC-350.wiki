# OSQuery & Wazuh Integration

## Prerequisite Installs

1. Make sure that you are downloading OSQuery on a device that is a Wazuh Agent as shown [here](https://github.com/max-gallagher/SEC-350/wiki/Wazuh)

2. In this specific case I had to run both the `sudo yum update` and `sudo yum install yum-utils` commands

   -The `yum update` command was needed for me to be able to install yum-utils and the `sudo yum install yum-utils` was needed in order for me to run the `yum-config-manager` commands found later in the process.

## Installing OSQuery (I chose to use web01 so this for a rocky linux system)

1. Open web01 (rocky system)

2. run these commands found on [OSQuery Website](https://www.osquery.io/downloads/official/5.7.0)

`curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`

`sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`

`sudo yum-config-manager --enable osquery-s3-rpm-repo`

`sudo yum install osquery`


## Configuring OSQuery

