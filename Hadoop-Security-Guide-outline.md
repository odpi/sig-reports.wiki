This is based on:
  * Work done by Pierre Regazzoni
  * [RHEL security guide]( https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6-Beta/html/Security_Guide/index.html)
  * [IBM's Setting up and administering security](https://www.ibm.com/support/knowledgecenter/en/SSPT3X_4.2.0/com.ibm.swg.im.infosphere.biginsights.admin.doc/doc/admin_icnav_security.html)
  * [HDP Security Overview](https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.4.3/bk_Security_Guide/content/ch_hdp-security-guide-overview.html)
  * [SECURING YOUR DATA LAKE RESOURCE & AUDITING USER ACCESS WITH HDP ADVANCED SECURITY](https://hortonworks.com/hadoop-tutorial/securing-data-lake-auditing-user-access-using-hdp-security/)

# Outline #1 (scroll bellow for a different outline based on Hortonworks guide)

1. Security Overview 
   1. Introduction to Security
   1. Potential Security Risks
   1. Managing Security
   1. Vulnerability Assessment
      1. Thinking Like the Enemy
      1. Defining Assessment and Testing
      1. Evaluating the Tools
   1. Security Threats
      1. Threats to Data
      1. Threats to ...
   1. Common exploits and attacks
   1. What to do when you get exploited
1. Securing Ambari
   1. Setting up HTTPS with a self-signed certificate for the Ambari web interface
   1. Setting up HTTPS with an authority certificate for the Ambari web interface
   1. Setting up two-way SSL between the Ambari server and Ambari agents
 
1. Securing your Hadoop Cluster
   1. User and group management
   1. Authentication
   1. Authorization
   1. Kerberos
       1. Enabling Hadoop user interface security through SPNEGO
   1. ACL
       1. ACL Management for HDFS
       1. ACL Management for YARN
       1. Hive authorization
   1. Tag based policies
   1. Key Management (Ranger KMS)

1. Securing your Hadoop Cluster perimeter
   1. Knox
   1. Manual configuration of security (SSL, etc.) for REST APIs
       1. Ambari
       1. WebHDFS/HTTPFS
       1. YARN
       1. Hive
       1. Oozie
   1. Securing JDBC connection via SSL support for HiveServer2

1. Securing your Hadoop Cluster "control plane"
   1. Configuring SSL support for
       1. HDFS 
       1. YARN (including Job History)
       1. Ambari
     
1. Data Protection 
   1. Data at REST
      1. Enabling transparent data encryption
   1. Data in Motion
 
1. General Practices 
   1. Managing security across the cluster (Ranger)
      1. Enabling and Verifying PAM authentication for Ranger
   1. Secure Gateway (Knox)
   1. Separation of Duties

1. Secure Install 
   1. Security Technical Implementation Guide (STIG)
   1. OpenSCAP
   1. SELinux
   1. Private IP
   1. Non root install
   1. Disk partitioning
   1. Umask

1. Hadoop securely talking to non-Hadoop services
   1. Enabling Hadoop services to use a credential keystore file
 
1. Auditing 
   1. Audit Facility
   1. Managing Audit Log

1. Cross-component data lineage
   1. Falcon

1. Federal Standard and Regulation
   1. Introduction
   1. HIIPA, PCI, STIG, ...

1. Extending Hadoop security beyond open source capabilities
   1. Protegrity?

1. Writing secure applications for Hadoop
   1. Delegation tokens in Apache Hadoop  
   1. Take a look at Slider and how they handle long running services  

1. Appendix
   1. Encryption Standards
      1. Synchronous Encryption
      1. Public-key Encryption
   1. Audit System Reference
      1. Audit Event Fields
      1. Audit Record Types

# Outline #2 (this one is based on Hortonworks guide)

1. HDP Security Overview
  1. Understanding Data Lake Security
  1. HDP Security Features
    1. Administration
    1. Authentication and Perimeter Security
    1. Authorization
    1. Audit
    1. Data Protection
2. Authentication
  2. Enabling Kerberos Authentication Using Ambari
  2. Configuring Ambari Authentication with LDAP or AD
  2. Advanced Security Options for Ambari
  2. Enabling SPNEGO Authentication for Hadoop
  2. Setting Up Kerberos Authentication for Non-Ambari Clusters
  2. Perimeter Security with Apache Knox
3. Configuring Authorization in Hadoop
  3. Installing Ranger Using Ambari
  3. Using Ranger to Provide Authorization in Hadoop
4. Data Protection: Wire Encryption
  4. Enabling RPC Encryption
  4. Enabling Data Transfer Protocol
  4. Enabling SSL: Understanding the Hadoop SSL Keystore Factory
  4. Creating and Managing SSL Certificates
  4. Enable SSL for WebHDFS, HTTPFS, MapReduce Shuffle, and YARN
  4. Enable SSL for HttpFS
  4. Enable SSL on HiveServer2
  4. SPNEGO setup for WebHCat
  4. Configure SSL for Knox
  4. Set Up SSL for Ambari
  4. Configure Ambari Ranger SSL
  4. Configure Non-Ambari Ranger SSL
  4. Connecting to SSL-Enabled Components
5. Data Protection: HDFS Encryption
  5. Ranger KMS Administration Guide
  5. HDFS "Data at Rest" Encryption
6. Auditing in Hadoop
  1. Using Apache Solr for Ranger Audits
  6. Manually Enabling Audit Settings in Ambari Clusters
  6. Enabling Audit Logging in Non-Ambari Clusters
  6. Manging Auditing in Ranger


