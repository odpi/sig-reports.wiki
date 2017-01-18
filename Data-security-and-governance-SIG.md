# Introduction

Data security and governance SIG is providing a place for the industry experts to jointly collaborate on a set of best practices aimed at solving the complexities of dealing with multi-tenant bigdata data lakes in a secure fashion and with considerations for control points demanded by enterprise regulatory environments and compliance policies. We recognize that the security implications of data lakes are far-reaching and effective Hadoop security depends on a holistic approach that touches upon multiple software components in the stack. Given how flexible Hadoop components are in their configuration and deployment and how costly potential data breaches could be we feel that a more prescriptive, industry validated approach to security and data governance will prove superior to "roll your own security model" mentality that an open source, DYI nature of Hadoop ecosystem invites. To that end, we plan to produce a series of whitepapers and validation test suites addressing both platform considerations and solutions practitioners may need to augment their platform practices.

At the platform level we plan on giving advice and validation capabilities for:
   * Administration (how do I set and monitor cluster policies)
   * Authentication (how do I make sure users in a multi-tenant environment are who they say they are). This includes both Hadoop-level and system-level extensible authentication.
   * Authorization (given a trusted user identity what actions are allowed for that user)
   * Audit (given a trusted user identity what was a set of actions performed by that identity)
   * Data Protection (what are the ways of encrypting data at rest and over-the-wire)

At the solutions level we plan 

# SIG membership
  * Roman Shaposhnik, Linux Foundation (SIG Champion)
  * Vineet Goel, Pivotal

# Upstream Apache projects to consider
  * Apache Ranger
  * Apache Knox
  * Apache Sentry
  * Apache Spot
  * Apache Atlas
  * Apache Eagle
  