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

2. Securing Ambari
   2. Setting up HTTPS with a self-signed certificate for the Ambari web interface
   2. Setting up HTTPS with an authority certificate for the Ambari web interface
   2. Setting up two-way SSL between the Ambari server and Ambari agents
 
3. Securing your Hadoop Cluster
   3. User and group management
   3. Authentication
   3. Authorization
   3. Kerberos
       3. Enabling Hadoop user interface security through SPNEGO
   3. ACL
       3. ACL Management for HDFS
       3. ACL Management for YARN
       3. Hive authorization
   3. Tag based policies
   3. Key Management (Ranger KMS)

4. Securing your Hadoop Cluster perimeter
   4. Knox
   4. Manual configuration of security (SSL, etc.) for REST APIs
       4. Ambari
       4. WebHDFS/HTTPFS
       4. YARN
       4. Hive
       4. Oozie
   4. Securing JDBC connection via SSL support for HiveServer2

5. Securing your Hadoop Cluster "control plane"
   5. Configuring SSL support for
       5. HDFS 
       5. YARN (including Job History)
       5. Ambari
     
6. Data Protection 
   6. Data at REST
      6. Enabling transparent data encryption
   6. Data in Motion
 
7. General Practices 
   7. Managing security across the cluster (Ranger)
      7. Enabling and Verifying PAM authentication for Ranger
   7. Secure Gateway (Knox)
   7. Separation of Duties

8. Secure Install 
   8. Security Technical Implementation Guide (STIG)
   8. OpenSCAP
   8. SELinux
   8. Private IP
   8. Non root install
   8. Disk partitioning
   8. Umask

9. Hadoop securely talking to non-Hadoop services
   9. Enabling Hadoop services to use a credential keystore file
 
9. Auditing 
   9. Audit Facility
   9. Managing Audit Log

10. Cross-component data lineage
   10. Falcon

10. Federal Standard and Regulation
   10. Introduction
   10. HIIPA, PCI, STIG, ...

11. Extending Hadoop security beyond open source capabilities
   11. Protegrity?

12. Writing secure applications for Hadoop
   12. Delegation tokens in Apache Hadoop  
   12. Take a look at Slider and how they handle long running services  

13. Appendix
   13. Encryption Standards
      13. Synchronous Encryption
      13. Public-key Encryption
   13. Audit System Reference
      13. Audit Event Fields
      13. Audit Record Types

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


