## Introduction

Role-Based Access Control (RBAC) is a method of restricting network access based on the roles of individual users within an organization. It ensures that only authorized users have access to resources based on their specific roles and responsibilities. 

Least Privilege is a security principle that mandates granting users the minimum level of access required to perform their tasks. This reduces the risk of unauthorized access and minimizes potential damage from security breaches."

## Goal

Least privilege, also known as the principle of least privilege (POLP), emphasizes restricting user rights to the minimum necessary for their respective roles. By enforcing the lowest clearance level required for task execution, organizations enhance security and mitigate potential risks. Role-Based Access Control (RBAC) plays a crucial role in implementing least privilege, as it enables the assignment of permissions based on predefined roles rather than individual user permissions. To streamline the onboarding process for new or transitioning users, a practical approach involves assigning them to predefined groups with predetermined access levels, aligned with RBAC principles. These groups effectively regulate permissions within the infrastructure, ensuring that users only possess the privileges essential to their responsibilities, thereby fortifying overall system integrity.

## Implementing RBAC

To achieve our goal, we need to utilize Active Directory security groups to grant users permissions for accessing resources. When users are directly assigned to resources through role groups—groups that configure access based on designated roles—it becomes challenging to precisely determine who has access to what. This can become a daunting task, often requiring a meticulous manual audit to trace where these groups have been applied. This lack of visibility not only invites confusion but also heightens the risk of potential security breaches, as administrators struggle to grasp the full scope of permissions granted. However, adopting a structured approach to access control using nested Active Directory groups, coupled with the concept of "rule groups," provides a remedy to this challenge.

Role groups serve the purpose of configuring access for users based on their designated roles, encompassing a range of resources essential for their tasks—from network VLANs to folder permissions, SQL access, and even local printer settings. By organizing users into nested groups according to their roles and permissions, administrators establish a hierarchical structure that precisely aligns with the organization's needs. Within this framework, rule groups come into play, offering a one-to-one mapping of resources to specific groups within Active Directory. For example, groups like "VPNusers" or "_Pricing group" correspond directly to particular services or folder permissions, ensuring users receive access tailored to their specific requirements.

For example, if there's a shared folder containing sensitive documents, there would be a rule group specifically designated for accessing that folder. This rule group would be nested within higher-level role groups representing responsibilities within the organization.

![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/4a2dca7f-ed8f-423a-89a4-261dc47250a6)

* Nest user role management groups
    * e.g. "Sales"
* Into resource access rule groups
    * ACL_Resource_Capability
        * e.g. ACL_Sales Folders_Read
    * Assign permissions to implement access level
* Based on business logic
* Users -> Role -> Rule -> Resource

This structured approach streamlines management tasks while fortifying security measures, as users are granted access only to the resources essential for their roles. Moreover, nested groups simplify permission tracking, granting administrators a transparent overview of resource access across the organization. In essence, leveraging nested groups in Active Directory offers a more organized and efficient method for managing access control, thereby mitigating the risks associated with directly assigning role groups to resources.

## External Resources

* For a more complete understanding please watch this video [Administrators’ Idol Windows and Active Directory Best Practices](https://www.youtube.com/watch?v=e-8kb6wCEhQ) 
* [NIST's Guide to Role-Based Access Control](https://csrc.nist.gov/publications/detail/sp/800-162/final)
* [Enhance security with the principle of least privilege](https://learn.microsoft.com/en-us/entra/identity-platform/secure-least-privileged-access)

