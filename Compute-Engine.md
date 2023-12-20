Google Compute Engine (GCE) is an infrastructure as a service (IaaS) offering that allows clients to run workloads on Google's physical hardware. Google Compute Engine provides a scalable number of virtual machines (VMs) to serve as large compute clusters for that purpose.


1. Instance Management

* This document explains how to create a virtual machine (VM) instance by using a boot disk image, a boot disk snapshot, or a container image.

 Before you begin
> When creating VMs from images or disks by using the Google Cloud CLI or REST, there's a limit of 20 VM instances per second. If you need to create a higher number of VMs per second, [request a higher quota limit](https://cloud.google.com/docs/quota_detail/view_manage#requesting_higher_quota) for the Images resource.

> If you haven't already, set up authentication. [Authentication](https://cloud.google.com/compute/docs/authentication) is the process by which your identity is verified for access to Google Cloud services and APIs. To run code or samples from a local development environment, you can authenticate to Compute Engine as follows.

* Include information on customizing instance configurations and specifications.