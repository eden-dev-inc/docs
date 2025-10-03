**[Eden SOC2/HIPAA Compliance: Configuration]{.underline}**

[**Overview 2**](#overview)

[**HIPAA Business Associate Addendum
2**](#hipaa-business-associate-addendum)

[**Initial Setup of AWS Services 2**](#initial-setup-of-aws-services)

> [Enable Cloudtrail 2](#enable-cloudtrail)
>
> [Enable Config 2](#enable-config)
>
> [Enable Security Hub 3](#enable-security-hub)
>
> [Enable GuardDuty 3](#enable-guardduty)
>
> [EBS Encrypted Backups 3](#ebs-encrypted-backups)

[**Set up IAM 3**](#set-up-iam)

> [PodLogBucket Policy 4](#podlogbucket-policy)
>
> [Cluster role 4](#cluster-role)
>
> [Node role 4](#node-role)
>
> [Fluentbit role 4](#fluentbit-role)
>
> [Datadog role 4](#datadog-role)
>
> [Create Log Bucket 5](#create-log-bucket)

[**Network Configuration 5**](#network-configuration)

> [Create VPC with private subnets 5](#create-vpc-with-private-subnets)

[**Create and Configure EKS Cluster
5**](#create-and-configure-eks-cluster)

> [Step 1 - Configure cluster 5](#step-1---configure-cluster)
>
> [Step 2 - Specify Networking 5](#step-2---specify-networking)
>
> [Step 3 - Configure observability
> 6](#step-3---configure-observability)
>
> [Step 4 - Select add-ons 6](#step-4---select-add-ons)
>
> [Step 5 - Configure selected add-ons settings
> 6](#step-5---configure-selected-add-ons-settings)
>
> [Additional Setup 6](#additional-setup)
>
> [Create Node Group 7](#create-node-group)

[**Make sure you have access to our Images
7**](#make-sure-you-have-access-to-our-images)

[**Deployment 7**](#deployment)

[**Follow-Up Configuration 7**](#follow-up-configuration)

[**Human Resources 7**](#human-resources)

> [Change Management 8](#change-management)
>
> [Risk Assessment 8](#risk-assessment)
>
> [Audit Trails 8](#audit-trails)
>
> [Access Control 8](#access-control)

[**Appendicies 9**](#appendicies)

## 

## 

## [Overview]{.underline}

The goal is to configure cloud resources and how the Kubernetes cluster
is configured so that it follows SOC2 and HIPAA compliance. The
instructions will cover how to do this in AWS using the Console. It can
of course also be achieved with the API or through Infrastructure as
Code if preferred.

Most of these requirements have overlap. The main difference is the
HIPAA Business Associate Addendum.

## [HIPAA Business Associate Addendum]{.underline} 

In order to process HIPAA data, cloud providers require you to review
and sign a Business Associate Addendum. This is an agreement that
stipulates the terms of handling the data. For AWS this can be found
under the "AWS Business Associate Addendum" service and is called "AWS
Business Associate Addendum". Simply sign the NDA, review the document,
and sign it.

## [Initial Setup of AWS Services]{.underline}

Before deploying any Eden infrastructure, we need to do some initial
setup of the AWS account to ensure that security best practices are
followed. Depending on your existing accounts configuration, some of
these may already be enabled.

### [Enable Cloudtrail]{.underline}

Cloudtrail logs are necessary for keeping a record of API actions for
audit purposes.

-   Go to the Cloudtrail page in the Console

-   Click the "Create trail" button

-   Name the trail whatever you want and hit confirm. This will create
    > an S3 bucket to deliver logs to and begin logging

-   Repeat for every region you will deploy to

### [Enable Config]{.underline}

AWS Config is necessary to track changes to resources for audit purposes
and for Security Hub to function.

-   Go to the Config page in the Console

-   Click the "1-click setup" button

-   Hit confirm. This will create an S3 bucket to deliver logs to and
    > begin logging

-   Repeat for every region you will deploy to

### [Enable Security Hub]{.underline}

AWS Security Hub is necessary to monitor cloud security posture.

-   Go to the Security Hub page in the Console

-   Click the "Get started" button

-   Click "Enable". This will create Service Linked Roles and enable the
    > service

-   Repeat for every region you will deploy to

### [Enable GuardDuty]{.underline}

Aws GuardDuty is necessary to detect malicious actions against our
resources.

-   Go to the GuardDuty page in the Console

-   Click the "Get started" button

-   Click "Enable GuardDuty". This will enable the service with basic
    > functionality.

-   Repeat for every region you will deploy to

### [EBS Encrypted Backups]{.underline}

EBS backups of our static volumes are required for disaster recovery.
These images must all be encrypted.

-   Go to the EC2 page in the Console

-   Select "Settings" on the bottom left

-   In the "EBS encryption" section click "Manage"

-   Tick the "enable" box and click "Update EBS encryption"

-   Go to the AWS Backup page in the Console

-   Click "Create a backup plan"

-   Click on "Build a new plan" and give it a name

-   Give the backup rule a name, set the frequency to weekly, and set
    > the lifecycle to a 35 day retention period. Set the backup window
    > to whatever you wish.

-   Click "Create plan"

## [Set up IAM]{.underline} 

To keep this section clean, the actual policy documents have been
included in the appendices at the end of this document. Search for the
appendix name to find it more easily. Some information in the policies
like account IDs need to be replaced. Look for \[BracketedValues\] to
see what needs to be replaced.

### [PodLogBucket Policy]{.underline} 

-   In IAM go to Policies and click "Create Policy"

-   Name the Policy "PodLogBucketPolicy"

-   Set the policy body to \[PodLogBucketPolicy\] and save

### [Cluster role]{.underline}

-   Name the role "eksClusterRole"

-   Set the trust policy to \[ClusterRoleTrust\]

-   Do not set an inline policy

-   Attach the following policies: PodLogBucketPolicy,
    > AmazonEC2ContainerRegistryFullAccess,
    > AmazonEC2ContainerRegistryReadOnly, AmazonEKS_CNI_Policy,
    > AmazonEKSClusterPolicy, AmazonEKSWorkerNodePolicy

### [Node role]{.underline}

-   Name the role "eksNodeRole"

-   Set the trust policy to \[NodeRoleTrust\]

-   Do not set an inline policy

-   Attach the following policies: PodLogBucketPolicy,
    > AmazonEC2ContainerRegistryReadOnly, AmazonEKS_CNI_Policy,
    > AmazonEKSWorkerNodePolicy

### [Fluentbit role]{.underline}

-   Name the role "FluetbitRole"

-   Find the OIDC ID

-   Set the trust policy to \[FluentbitTrustPolicy\]

-   Do not set an inline policy

-   Attach the following policies: PodLogBucketPolicy

### [Datadog role]{.underline}

-   Name the role "DatadogIntegrationRole"

-   Find the Datadog External ID.

-   Set the trust policy to \[DatadogTrustPolicy\]

-   Set the inline policy to \[DatadogInline\]

-   Attach the following policies: SecurityAudit

### [Create Log Bucket]{.underline}

-   Create a S3 bucket with a KMS key that will hold the exported Pod
    > logs.

-   Set the bucket policy to \[FluentbitBucketPolicy\] and add
    > additional statements for any principals you want to allow reading
    > from the bucket.

-   We use a Fluentbit container in the cluster and it will need to be
    > configured with the bucket name.

## [Network Configuration]{.underline}

### [Create VPC with private subnets]{.underline}

-   Go to the VPC page in the Console and click "Create"

-   Select "VPC and more"

-   Set the auto-generate tag to "Eden"

-   Set the IPv4 CIDR block to "10.0.0.0/16"

-   Set tenancy to Default

-   Set the number of AZs to 2 and the number of public and private
    > subnets to 2

-   Set NAT gateways to "In 1 AZ" and enable S3 Gateway.

-   Enable DNS hostenames and DNS resolution

## [Create and Configure EKS Cluster]{.underline}

Go to the EC2 page in the Console. Click "Create cluster" and select
"Custom configuration"

### [Step 1 - Configure cluster]{.underline}

-   Name the cluster whatever has been provided by Eden

-   Set cluster IAM role to the "eksClusterRole" role

-   Set the Kubernetes version to 1.33 and standard upgrade policy

-   Keep "general-purpose" and "system" node pools selected

-   Set node IAM role to the "eksNodeRole" role

-   Select "Allow cluster administrator access" and "EKS API and
    > ConfigMap"

-   Keep Envelop Encryption with AWS managed key

-   Keep ARC Zonal shift, and deletion protection disabled

### [Step 2 - Specify Networking]{.underline}

-   Set the VPC to the one created earlier

-   Set subnets to the private subnets.

-   Leave the additional security groups blank

-   Keep IPs as Ipv4 and leave IP address block and hybrid nodes
    > disabled

-   Set cluster endpoint access to Public and Private and set the CIDR
    > to 0.0.0.0/0. Note that you can set it to Private only if you have
    > a jumpbox in the VPC you use to access the cluster.

### [Step 3 - Configure observability]{.underline}

-   Enable CloudWatch Metrics

-   Enable all 5 Control Plane logs

### [Step 4 - Select add-ons]{.underline}

Select the following AWS add-ons:

-   CoreDNS

-   Kube-proxy

-   Amazon VPC CNI

-   Amazon EKS Pod Identity Agent

-   Amazon CloudWatch Observability

-   Amazon EBS CSI Driver

Select the following Community add-ons:

-   Metrics Server

### [Step 5 - Configure selected add-ons settings]{.underline}

-   Keep all version at the default (latest) version

-   For Amazon CloudWatch Observability, create the recommended role and
    > then set the role to it.

-   For Amazon VPC CNI, create the recommended role and then set the
    > role to it.

Step 6: Review and create. It will take several minutes for the cluster
and plugin statuses to go from "Creating" to "Active". Once everything
is active, move on to the next steps.

### [Additional Setup]{.underline}

Before we can deploy, we will need to do some additional setup and
create nodes to host our pods.

-   Add ConfigMap to cluster. This can be done by putting the content of
    > \[ConfigMap\] into a file called configmap.yaml and running
    > "kubectl apply" in the terminal once authenticated to the cluster.

-   You will also need to configure secrets. Request the secrets files
    > from the Eden team and then run "kubectl apply" for each of them.

### [Create Node Group]{.underline}

-   In the EKS cluster, go to the "Compute" tab and under the "Node
    > groups" section hit add

-   Name the group "ng-arm"

-   Set the role to the "eksNodeRole" role

-   Don't use a launch template and don't add any labels, taints, or
    > tags

-   On the next page, select the "Amazon Linux 2023 (arm64) Standard"
    > image

-   Set the instance type to "t4g.medium"

-   Set the disk size to 20GB

-   Set autoscaling to a minimum of 1, desired of 2, and maximum of 3.

## [Make sure you have access to our Images]{.underline}

The marketplace subscription will provide needed credentials for helm to
pull the app image.

## [Deployment]{.underline}

Refer to the [[Eden SOC2/HIPAA:
Deployment]{.underline}](https://docs.google.com/document/d/1rOS6ofPr_yi6wDXIFjTLPoBltCeYX66-qx9b8YcLif4/edit?tab=t.0)document
for details. We will deploy to the EKS cluster. K8S configuration file
itself?

## [Follow-Up Configuration]{.underline}

Set CloudTrail log retention.

-   After the deployment has been running for several minutes,
    > Cloudwatch Log Groups will be created

-   Go to the Cloudwatch page on the AWS Console

-   Select each Log Group, click "Edit retention settings" and set to 4
    > months

## [Human Resources]{.underline}

In addition to technical configurations, SOC2 and HIPAA require that
procedures and policies are in place that ensure security. If the
customer already has these controls, they can simply include Eden with
them. The controls should contain the following:

### [Change Management]{.underline}

Establish a formal process for proposing, reviewing, approving, and
testing changes to EKS configurations, tracked in version control. This
can be handled by regularly checking for the latest version of the Eden
software is pulled from the Marketplace when it becomes available.

### [Risk Assessment]{.underline}

Document risk assessments and compliance policies in version control to
demonstrate adherence to security standards.

### [Audit Trails]{.underline}

Sufficient audit trails are kept from the logs that have been enabled.
However, these should be kept available for audit purposes for at least
6 years per HIPAA requirements.

### [Access Control]{.underline}

The roles and policies set up in this document secure the Eden cluster
itself. You should also ensure that access to the AWS account itself and
other infrastructure has been secured.

## Appendicies 

\[PodLogBucketPolicy\]

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Effect\": \"Allow\",

\"Action\": \[

\"s3:PutObject\",

\"s3:PutObjectAcl\"

\],

\"Resource\": \"arn:aws:s3:::\[PodLogBucketName\]/\*\"

}

\]

}

\[ClusterRoleTrust\]

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Effect\": \"Allow\",

\"Principal\": {

\"Service\": \[

\"ec2.amazonaws.com\",

\"eks.amazonaws.com\"

\]

},

\"Action\": \"sts:AssumeRole\"

}

\]

}

\[NodeRoleTrust\]

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Sid\": \"EKSWorkerAssumeRole\",

\"Effect\": \"Allow\",

\"Principal\": {

\"Service\": \"ec2.amazonaws.com\"

},

\"Action\": \"sts:AssumeRole\"

}

\]

}

\[FluentbitTrustPolicy\]

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Effect\": \"Allow\",

\"Principal\": {

\"Federated\":
\"arn:aws:iam::\[accountID\]:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/\[OIDC
ID\]\"

},

\"Action\": \"sts:AssumeRoleWithWebIdentity\",

\"Condition\": {

\"StringEquals\": {

\"oidc.eks.us-east-1.amazonaws.com/id/\[OIDC ID

\]:aud\": \"sts.amazonaws.com\",

\"oidc.eks.us-east-1.amazonaws.com/id/\[OIDC ID

\]:sub\": \"system:serviceaccount:kube-system:fluent-bit\"

}

}

}

\]

}

\[DatadogTrustPolicy\]

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Effect\": \"Allow\",

\"Principal\": {

\"AWS\": \"arn:aws:iam::\[accountID\]:root\"

},

\"Action\": \"sts:AssumeRole\",

\"Condition\": {

\"StringEquals\": {

\"sts:ExternalId\": \"\[Datadog External ID\]\"

}

}

}

\]

\[DatadogInline\]

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Action\": \[

\"apigateway:GET\",

\"autoscaling:Describe\*\",

\"backup:List\*\",

\"backup:ListRecoveryPointsByBackupVault\",

\"bcm-data-exports:GetExport\",

\"bcm-data-exports:ListExports\",

\"budgets:ViewBudget\",

\"cassandra:Select\",

\"cloudfront:GetDistributionConfig\",

\"cloudfront:ListDistributions\",

\"cloudtrail:DescribeTrails\",

\"cloudtrail:GetTrailStatus\",

\"cloudtrail:LookupEvents\",

\"cloudwatch:Describe\*\",

\"cloudwatch:Get\*\",

\"cloudwatch:List\*\",

\"codedeploy:BatchGet\*\",

\"codedeploy:List\*\",

\"cur:DescribeReportDefinitions\",

\"directconnect:Describe\*\",

\"dynamodb:Describe\*\",

\"dynamodb:List\*\",

\"ec2:Describe\*\",

\"ec2:GetSnapshotBlockPublicAccessState\",

\"ec2:GetEbsDefaultKmsKeyId\",

\"ec2:GetInstanceMetadataDefaults\",

\"ec2:GetSerialConsoleAccessStatus\",

\"ec2:GetSnapshotBlockPublicAccessState\",

\"ec2:GetTransitGatewayPrefixListReferences\",

\"ec2:SearchTransitGatewayRoutes\",

\"ecs:Describe\*\",

\"ecs:List\*\",

\"elasticache:Describe\*\",

\"elasticache:List\*\",

\"elasticfilesystem:DescribeAccessPoints\",

\"elasticfilesystem:DescribeFileSystems\",

\"elasticfilesystem:DescribeTags\",

\"elasticloadbalancing:Describe\*\",

\"elasticmapreduce:Describe\*\",

\"elasticmapreduce:List\*\",

\"es:DescribeElasticsearchDomains\",

\"es:ListDomainNames\",

\"es:ListTags\",

\"events:CreateEventBus\",

\"fsx:DescribeFileSystems\",

\"fsx:ListTagsForResource\",

\"glacier:GetVaultNotifications\",

\"glue:ListRegistries\",

\"health:DescribeAffectedEntities\",

\"health:DescribeEventDetails\",

\"health:DescribeEvents\",

\"kinesis:Describe\*\",

\"kinesis:List\*\",

\"lambda:GetPolicy\",

\"lambda:List\*\",

\"lightsail:GetInstancePortStates\",

\"logs:DeleteSubscriptionFilter\",

\"logs:DescribeLogGroups\",

\"logs:DescribeLogStreams\",

\"logs:DescribeSubscriptionFilters\",

\"logs:FilterLogEvents\",

\"logs:PutSubscriptionFilter\",

\"logs:TestMetricFilter\",

\"oam:ListAttachedLinks\",

\"oam:ListSinks\",

\"organizations:Describe\*\",

\"organizations:List\*\",

\"rds:Describe\*\",

\"rds:List\*\",

\"redshift:DescribeClusters\",

\"redshift:DescribeLoggingStatus\",

\"route53:List\*\",

\"s3:GetBucketLocation\",

\"s3:GetBucketLogging\",

\"s3:GetBucketNotification\",

\"s3:GetBucketTagging\",

\"s3:ListAccessGrants\",

\"s3:ListAllMyBuckets\",

\"s3:PutBucketNotification\",

\"s3express:GetBucketPolicy\",

\"s3express:GetEncryptionConfiguration\",

\"s3express:ListAllMyDirectoryBuckets\",

\"savingsplans:DescribeSavingsPlanRates\",

\"savingsplans:DescribeSavingsPlans\",

\"ses:Get\*\",

\"secretsmanager:GetResourcePolicy\",

\"sns:GetSubscriptionAttributes\",

\"sns:List\*\",

\"sns:Publish\",

\"sqs:ListQueues\",

\"states:DescribeStateMachine\",

\"states:ListStateMachines\",

\"support:DescribeTrustedAdvisor\*\",

\"support:RefreshTrustedAdvisorCheck\",

\"tag:GetResources\",

\"tag:GetTagKeys\",

\"tag:GetTagValues\",

\"timestream:DescribeEndpoints\",

\"timestream:ListTables\",

\"waf-regional:GetRule\",

\"waf-regional:GetRuleGroup\",

\"waf-regional:ListRuleGroups\",

\"waf-regional:ListRules\",

\"waf:GetRuleGroup\",

\"waf:GetRule\",

\"waf:ListRuleGroups\",

\"waf:ListRules\",

\"wafv2:GetIPSet\",

\"wafv2:GetLoggingConfiguration\",

\"wafv2:GetRegexPatternSet\",

\"wafv2:GetRuleGroup\",

\"wafv2:ListLoggingConfigurations\",

\"xray:BatchGetTraces\",

\"xray:GetTraceSummaries\"

\],

\"Resource\": \"\*\",

\"Effect\": \"Allow\"

}

\]

}

\[FluentbitBucketPolicy\]

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Sid\": \"Statement1\",

\"Principal\": \[FluentbitRoleARN\],

\"Effect\": \"Allow\",

\"Action\": \[

\"s3:PutObject\",

\"s3:PutObjectAcl\"

\],

\"Resource\": \[\]

}

\]

}

\[ConfigMap\]

apiVersion: v1

kind: ConfigMap

metadata:

name: aws-auth

namespace: kube-system

data:

mapRoles: \|

\- rolearn: arn:aws:iam::\<account\>:role/eksNodeRole-validate

username: system:node:{{EC2PrivateDNSName}}

groups:

\- system:bootstrappers

\- system:nodes

\- rolearn: arn:aws:iam::\<account\>:role/eksClusterRole-validate

username: system:node:{{EC2PrivateDNSName}}

groups:

\- system:bootstrappers

\- system:nodes
