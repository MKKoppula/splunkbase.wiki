Can you please install git on our  Splunk enterprise servers as most of them are not running with Git.
SYSLOG /RSYSLOG RELATED REQUEST
 I'd like to install and configure syslog-ng on as few of the sources are  hitting directly to Splunk indexers. As per Splunk it's not a best practice so I need your help to setup syslog-ng.
- Please create a syslog-ng user on (Same as Splunk user)
- Create /syslog directory and it should have syslog-ng: splunk permissions
- Please allow me to download and install syslog-ng.
- We need port 514 (which is the default syslog port for root) to be added to iptables.
[10:57](https://splunk4future.slack.com/archives/DBD0E31L4/p1671641866186079)
Disable THP and increase ulimits .
Hello Team , please perform the following actions on  Splunk Instances
-	Disable THP (Transparent Huge Pages). This is something which shouldn't be enabled on Splunk servers and also Splunk strongly recommends to disable it. Folllow the below instructions and disable it.
o	https://docs.splunk.com/Documentation/Splunk/8.0.2/ReleaseNotes/SplunkandTHP
o	https://answers.splunk.com/answers/188875/how-do-i-disable-transparent-huge-pages-thp-and-co.html
-	Increase the ulimits as per Splunk recommended
o	https://docs.splunk.com/Documentation/Splunk/8.0.2/Installation/Systemrequirements#Considerations_regarding_system-wide_resource_limits_on_.2Anix_systems
Please contact me if you've any questions on this.