**[Eden SOC2/HIPAA: Deployment]{.underline}**

[Table of Contents]{.underline}

[Overview]{.underline}

![](media/image1.jpg){width="1.6360433070866143in"
height="1.6360433070866143in"}

This document serves as the canonical deployment process documentation
for the Eden software solution. It comprehensively lays out all
technical requirements for deployment of the software as well as a
step-by-step process for executing the deployment in a SOC2 and HIPAA
compliant manner. The later section also includes information on
software upgrades and long-term security and monitoring of the system.

## **Requirements**

To run Eden securely there are a handful of prerequisites that must be
established in the environment where it is to be deployed:

-   **Environment**: Capable of running Kubernetes

-   **Hardware**:

    -   4 vCPUs

    -   4 GB RAM

    -   10 GB SSD storage

    -   arm64 CPU architecture

-   **Network**:

    -   Dedicated VPC / VNet / equivalent

    -   100 Mbps minimum bandwidth

    -   Private subnets for all availability zones with nodes (EC2
        > instances)

    -   One public subnet for the internet-facing eden service

        -   Note that the subnets must be tagged for Helm and EKS to
            > discover them. Use:
            > [[kubernetes.io/cluster/]{.underline}](http://kubernetes.io/cluster/)\<CLUSTER_NAME\>
            > = shared. "CLUSTER_NAME" is whatever name you give your
            > EKS cluster at creation. Note that the cluster name is
            > case sensitive.

        -   The public subnet needs the following tag for the load
            > balancer: [[http://kubernetes.io/role/elb
            > =]{.underline}](http://kubernetes.io/role/elb%20=) 1

    -   Security Group: EKS SG open to TCP traffic within the SG on
        > ports 31000-32000

-   **DNS (optional):**

    -   To set up Eden service at
        > \$[[YOURDOMAIN.com]{.underline}](http://yourdomain.com):

        -   After the helm service deployments are complete you will
            > have a CLB (classic load balancer)

        -   Create an alias CNAME record in Route53 (or whatever DNS
            > provider you use) to point to that load balancer

        -   Ensure the domain is supported by the SSL cert configured as
            > part of the helm deployment as it creates a CLB with a TLS
            > listener

**Note:** Kubernetes is a hard requirement. Clients wishing to deploy
Eden without Kubernetes or Helm must contact us to discuss one-off
enterprise support.

## **Procedure: AWS (Marketplace)**

Thanks to our partnership with AWS Marketplace, the procedure for
deploying the Eden app in AWS is quite simple. Eden can get running with
just three steps:

1.  Create an **EKS cluster** using the console, CLI tool, or Terraform,
    > that meets the requirements described in the above
    > **Requirements** section.

2.  Subscribe to the AWS Marketplace Eden app Helm chart. Ensure you
    > have Helm installed and configured to work with your AWS account.

3.  Run helm install from the chart's base directory.

To test that the Eden service is running, use the following curl command
on the load balancer DNS name or whatever DNS name is pointing to it:

curl -v http://\$LOADBALANCER_DNS:8000/api/v1/help

## **Procedure: Azure**

For enterprises running in Microsoft Azure, Eden can be deployed on
**Azure Kubernetes Service (AKS)**:

1.  Provision an AKS cluster that meets the **Requirements** above.
    > Enable private networking for SOC2/HIPAA workloads.

2.  Configure **Azure Container Registry (ACR)** if you plan to mirror
    > images and charts internally.

3.  Install Helm locally and configure kubeconfig to point to AKS.

4.  Run helm install using the Eden chart.

*Compliance notes:*

-   Use **Azure Key Vault** with CSI driver or External Secrets Operator
    > for secret injection.

-   Ensure **Azure Managed Disks** are encrypted with CMK.

-   Use **Azure Application Gateway Ingress Controller (AGIC)** or NGINX
    > Ingress with TLS termination at the load balancer.

## **Procedure: GCP**

For enterprises running in Google Cloud, Eden can be deployed on
**Google Kubernetes Engine (GKE)**:

1.  Create a GKE cluster meeting the **Requirements** above. Enable
    > **private clusters** and restrict API server access.

2.  Use **Artifact Registry** if mirroring Eden images and charts
    > internally.

3.  Install Helm locally and configure kubeconfig to point to GKE.

4.  Run helm install using the Eden chart.

*Compliance notes:*

-   Use **Google Secret Manager** with CSI driver for credentials.

-   Ensure **Persistent Disks (PDs)** are encrypted with CMEK.

-   Use **GCP Ingress** with HTTPS and managed SSL certs, or bring your
    > own certs.

## **Procedure: General Cloud**

For enterprises using other cloud providers such as **DigitalOcean
(DOKS)**, **Rackspace**, **IBM/SoftLayer**, or similar services:

1.  Provision a managed Kubernetes cluster that meets the
    > **Requirements** above. Most providers offer
    > "Kubernetes-as-a-Service."

2.  Ensure private networking, TLS ingress, and encrypted persistent
    > storage are enabled.

3.  Install Helm locally and configure kubeconfig to point to the
    > cluster.

4.  Run helm install using the Eden chart.

*Compliance notes:*

-   Use the provider's native secrets manager if available, or integrate
    > an enterprise solution (e.g., Vault).

-   Require TLS termination at ingress with a trusted certificate.

-   Verify persistence volumes are encrypted at rest.

-   Enforce RBAC and audit logging for cluster operations.

## **Procedure: On-Prem / Local**

For enterprises running in their own datacenter or private cloud:

1.  Provision a Kubernetes cluster (bare-metal or virtualized) that
    > meets the **Requirements** above. Popular distributions such as
    > OpenShift, Rancher, or kubeadm are supported.

2.  Ensure you have a private container registry where the Eden images
    > can be mirrored.

3.  Install Helm on your operator machine and ensure kubectl points to
    > your cluster.

4.  Run helm install using the Eden chart.

*Compliance notes:*

-   Integrate with your enterprise secrets store (e.g., Vault) and sync
    > to Kubernetes.

-   Encrypt persistent volumes at rest.

-   TLS termination at ingress/load balancer is mandatory; self-signed
    > certs are not sufficient for HIPAA workloads.

-   Ensure audit logging of API server and RBAC events.

## **Security and Monitoring**

-   **Datadog** is included out of the box; you need only supply your
    > own API key.

-   For Eden-managed Datadog, contact support to provision an isolated
    > environment.

-   Enterprises wishing to integrate other monitoring tools must consult
    > the **Eden SOC2/HIPAA Configuration Guide**.

-   All deployments must:

    -   Use TLS for ingress endpoints

    -   Enforce network policies to restrict DB/Redis access to Eden
        > pods

    -   Configure log forwarding to a secure, tamper-evident store

## **Upgrades**

Customers will be notified of app updates with new features, changes in
functionality, or security patches. To apply these changes users need
only run:

helm upgrade eden \<chart-source\> -f \<your-values.yaml\>
