# OSQuery & Wazuh Integration

## Prerequisite Installs

1. Make sure that you are downloading OSQuery on a device that is a Wazuh Agent as shown **[here](https://github.com/max-gallagher/SEC-350/wiki/Wazuh) **

## Installing OSQuery (I chose to use web01 so this for a rocky linux system)

1. Open web01 (rocky system)

2. run these commands found on [OSQuery Website](https://www.osquery.io/downloads/official/5.7.0)

`curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`

`sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`

`sudo yum-config-manager --enable osquery-s3-rpm-repo`

`sudo yum install osquery`