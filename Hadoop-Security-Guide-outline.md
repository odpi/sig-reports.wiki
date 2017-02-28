This is based on:
  * Work done by Pierre Regazzoni
  * [RHEL security guide]( https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6-Beta/html/Security_Guide/index.html)
  * [IBM's Setting up and administering security](https://www.ibm.com/support/knowledgecenter/en/SSPT3X_4.2.0/com.ibm.swg.im.infosphere.biginsights.admin.doc/doc/admin_icnav_security.html)
  * [HDP Security Overview](https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.4.3/bk_Security_Guide/content/ch_hdp-security-guide-overview.html)
  * [SECURING YOUR DATA LAKE RESOURCE & AUDITING USER ACCESS WITH HDP ADVANCED SECURITY](https://hortonworks.com/hadoop-tutorial/securing-data-lake-auditing-user-access-using-hdp-security/)


1. Security Overview 
   1. Introduction to Security
   1. Potential Security Risks
   1. Managing Security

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

10. Federal Standard and Regulation
   10. Introduction
   10. HIIPA, PCI, STIG, ...

11. Writing secure applications for Hadoop
   11. Delegation tokens in Apache Hadoop  
   11. Take a look at Slider and how they handle long running services  