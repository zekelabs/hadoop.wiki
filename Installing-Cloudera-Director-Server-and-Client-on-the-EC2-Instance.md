##Steps
* SSH as ubuntu into the EC2 instance you created for Cloudera Director. If you have VPN or AWS Direct Connect, SSH to your private IP address. Otherwise use your public IP address.
    `ssh -i your_file.pem ubuntu@private_IP_address`

Install a supported version of the Oracle Java Development Kit (JDK) on the Cloudera Director host. Currently, Cloudera Director supports JDK versions 7 and 8. For download and installation information, see Java SE Downloads. After downloading the installation file to the EC2 instance, install the JDK. The following example installs JDK version 7:
sudo apt-get update
sudo apt-get install oracle-j2sdk1.7
Add the Cloudera Director repository to the package manager:
cd /etc/apt/sources.list.d/
sudo curl "http://archive.cloudera.com/director/ubuntu/trusty/amd64/director/cloudera-director.list" -O
Add the signing key:
sudo curl -s "http://archive.cloudera.com/director/ubuntu/trusty/amd64/director/archive.key" | sudo apt-key add -
Install Cloudera Director server by running the following command:
sudo apt-get update
sudo apt-get install cloudera-director-server cloudera-director-client
Start the Cloudera Director server by running the following command:
sudo service cloudera-director-server start
Save the existing firewall rules and disable the firewall:
sudo iptables-save > ~/firewall.rules
sudo service ufw stop