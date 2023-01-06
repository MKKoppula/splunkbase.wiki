Welcome to the splunkbase wiki!

Splunk Universal Forwarder Upgrade to Version 8.2.7 on Linux/Unix/Ubuntu
Follow the instructions to install an agent on your Linux machine.

Supported OS type: Centos, Debian, Fedora, RedHat Enterprise Linux, Solaris, Ubuntu.
This script must be run by user with root privileges, and it should also have the following dependencies available on the entity:
wget (CSWwget for Solaris)
apt-get(Debian, Ubuntu)
yum(Redhat, CentOS, Fedora)
pkgutil(Solaris)
bash
Internet access
Copy and paste the following into the command line of your entity

> export INSTALL_LOCATION=/opt/ && AUTHENTICATED_INSTALL=Yes && wget --no-check-certificate https://xyz:8000/static/app/Splunk_UF_agent/unix_agent/emr_install_uf.sh && bash emr_install_uf.sh --force-continue && rm -f emr_install_uf.sh && rm -f splunkforwarder-8.2.7-2e1fca123028-Linux-x86_64.tgz