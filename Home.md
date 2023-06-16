# nuvola: Six Degrees of ~~Domain Admin~~ Identity and Access Management

**nuvola** (with the lowercase n) is an open-source tool, developed by the Security Team of [Prima Assicurazioni](https://www.prima.it/), to perform automatic and manual security analysis on AWS environments configurations and services using predefined, extensible and custom rules created using a simple Yaml syntax.

## Index

- [Home](https://github.com/primait/nuvola/wiki/)
- [Motivations](https://github.com/primait/nuvola/wiki/Motivations)
- [Vision](https://github.com/primait/nuvola/wiki/Vision)
- [Installation](https://github.com/primait/nuvola/wiki/Installation)
- [Usage](https://github.com/primait/nuvola/wiki/Usage)
- [Data Model](https://github.com/primait/nuvola/wiki/Data-model)
- [Future Developments and TODOs](https://github.com/primait/nuvola/wiki/Future-Developments-and-TODOs)

## Idea

The general idea behind this project is to create an abstracted digital twin of a cloud platform. For a more concrete example: replicate the [BloodHound](https://github.com/BloodHoundAD/BloodHound) traits used for Active Directory analysis on cloud environments.

Like BloodHound, nuvola uses the advantages and principles of the graph theory (implemented in the Neo4j graph database) to discover, and reveal relationships between objects within a cloud ecosystem enabling the engineers to perform analysis.

<p align="center">
    <img src="https://i.imgur.com/IZZO9dD.png" height="400" />
</p>

## Features

<p align="center">
    <img src="https://user-images.githubusercontent.com/6991986/189217232-a3c048bf-6e3b-4a96-9c59-496b885534cb.jpg" height="400" />
</p>

nuvola is created with three major subset of features:

- **Dump**
  - to collect information on supported services and to create relationships in graph databases (JSON/CSV)
- **Assess**
  - to explore the graph database searching for misconfigurations and security problems
  - to help DevOps have a better understanding of the environment
- **Enumerate** (_TODO_: not yet implemented)
  - to help red teamers, DevOps, and security analysts collect information on an AWS account without a privileged account
  - to emulate the behavior of BloodHound to collect Active Directory trees even from a non-privileged account

## Support

As for now, nuvola only support AWS.
The following services are supported and can be analyzed using the tool:

- IAM
  - Users
  - Roles
  - Groups
  - Inline Policies
  - Attached Policies
  - Managed Policies
- Access Analyzer
- Credential Report
- S3
  - ACLs
  - Policies
- EC2
  - VPC
  - VPC Peering
  - Security Groups
  - User data
- Lambda
- RDS
  - Instance
  - Cluster
- DynamoDB
- Redshift
