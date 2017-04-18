![](https://www.techbrown.com/wp-content/uploads/2016/06/cacti.png)
# What is Cacti?

Cacti is an open source, network monitoring and graphic tool written in PHP and MySQL. it is designed as a front-end application that use RRDTool engine to store data and generate graphics, and collect periodically data through the usage of Simple Network Management Protocol.

the front end can handle multiple users, each with their own graph sets, so it is sometimes used by web hosting providers to display bandwidth statistics for their customers. It can be used to configure the data collection itself, allowing certain setups to be monitored without any manual configuration of RRDtool. Cacti can be extended to monitor any source via shell scripts and executables

there are several important reasons why cacti is the best option as monitoring tool for our network. some of then are:
* easy to install and configure
* it is very flexible
* capable to share templates with other users
* capable to integrate other tools using plug-ins

# What is SNMP?

![](https://i-technet.sec.s-msft.com/dynimg/IC196338.gif)

Simple Network Management Protocol (SNMP) is a popular protocol for network management. It is used for collecting information from, and configuring, network devices, such as servers, printers, hubs, switches, and routers on an Internet Protocol (IP) network. SNMP helps the network administrator to manage network performance, find and solve network problems, and plan for network growth. there are three versions of SNMP: SNMPv1, SNMPv2, SNMPv3.

SNMPv1 is the original version of the protocol. More recent versions, SNMPv2c and SNMPv3, feature improvements in performance, flexibility and security.

# SNMP and Cacti

In a typical deployment of Cacti and SNMP, there will be one or more SNMP-enabled devices, and a separate monitoring server where Cacti collects SNMP feeds from those devices. Please keep in mind that all the devices that need to be monitored must be SNMP enabled. In this tutorial, we will be configuring Cacti and SNMP on the same Linux server for demonstration purpose.

## Configure SNMP on CentOS or RHEL

To install SNMP tools and libraries, run the following command.

    root@server:~# sudo yum install net-snmp

Then edit an SNMP config file like the following.

    root@server:~# vim /etc/snmp/snmpd.conf
    # A user 'myUser' is being defined with the community string 'myCommunity' and source network 172.17.1.0/24
    com2sec myUser <ip-network/24> myCommunity

    # myUser is added into the group 'myGroup' and the permission of the group is defined
    group    myGroup    v1        myUser
    group    myGroup    v2c        myUser
    view all included .1
    access myGroup    ""    any    noauth     exact    all    all    none 
    root@server:~# service snmpd restart
    root@server:~# chkconfig snmpd on
Restart snmpd service, and add it to startup service list.

## Testing SNMP

SNMP can be tested by running the snmpwalk command. If SNMP has been successfully configured, this command will generate a ton of output.

    root@server:~# snmpwalk -c myCommunity <ip-client> -v2c
    iso.3.6.1.2.1.1.1.0 = STRING: "Linux mrtg 3.5.0-17-generic #28-Ubuntu SMP Tue Oct 9 19:31:23 UTC 2012 x86_64"
    iso.3.6.1.2.1.1.2.0 = OID: iso.3.6.1.4.1.8072.3.2.10
    iso.3.6.1.2.1.1.3.0 = Timeticks: (2097) 0:00:20.97

    ~~ OUTPUT TRUNCATED ~~

    iso.3.6.1.2.1.92.1.1.2.0 = Gauge32: 1440
    iso.3.6.1.2.1.92.1.2.1.0 = Counter32: 1
    iso.3.6.1.2.1.92.1.2.2.0 = Counter32: 0
    iso.3.6.1.2.1.92.1.3.1.1.2.7.100.101.102.97.117.108.116.1 = Timeticks: (1) 0:00:00.01
    iso.3.6.1.2.1.92.1.3.1.1.3.7.100.101.102.97.117.108.116.1 = Hex-STRING: 07 DD 0B 12 00 39 27 00 2B 06 00 