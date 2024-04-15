## Introduction

Role-Based Access Control (RBAC) is a method of restricting network access based on the roles of individual users within an organization. It ensures that only authorized users have access to resources based on their specific roles and responsibilities. 

Least Privilege is a security principle that mandates granting users the minimum level of access required to perform their tasks. This reduces the risk of unauthorized access and minimizes potential damage from security breaches."

## Goal

Least privilege, also known as the principle of least privilege (POLP), emphasizes restricting user rights to the minimum necessary for their respective roles. By enforcing the lowest clearance level required for task execution, organizations enhance security and mitigate potential risks. Role-Based Access Control (RBAC) plays a crucial role in implementing least privilege, as it enables the assignment of permissions based on predefined roles rather than individual user permissions. To streamline the onboarding process for new or transitioning users, a practical approach involves assigning them to predefined groups with predetermined access levels, aligned with RBAC principles. These groups effectively regulate permissions within the infrastructure, ensuring that users only possess the privileges essential to their responsibilities, thereby fortifying overall system integrity.

## Implementing RBAC

To achieve our goal, we need to utilize Active Directory security groups to grant users permissions for accessing resources. When users are directly assigned to resources through role groups—groups that configure access based on designated roles—it becomes challenging to precisely determine who has access to what. This can become a daunting task, often requiring a meticulous manual audit to trace where these groups have been applied. This lack of visibility not only invites confusion but also heightens the risk of potential security breaches, as administrators struggle to grasp the full scope of permissions granted. However, adopting a structured AD management concept called AGDLP (Account, Global, Domain Local, Permission) provides a remedy to this challenge.

In the AGDLP model, security groups are organized hierarchically, with Account groups representing individual user accounts, Global groups containing users with similar roles across the entire domain, and Domain Local groups providing access to specific resources within a domain. To differentiate this, we refer to Global and Domain Local groups as Role and Rule groups, respectively. Rule groups offer a one-to-one mapping of resources to specific groups within Active Directory. For example, groups like "VPNusers" or "_Pricing group" correspond directly to particular services or folder permissions, ensuring users receive access tailored to their specific requirements. By adhering to the AGDLP model, administrators can effectively manage access control by assigning permissions to Domain Local groups, which are then nested within Global groups representing broader roles or responsibilities. This hierarchical structure not only simplifies permission management but also enhances security by ensuring that users have access only to the resources necessary for their roles, in line with the principle of least privilege. 

For example, if there's a shared folder containing sensitive documents, there would be a rule group specifically designated for accessing that folder. This rule group would be nested within higher-level role groups representing responsibilities within the organization.

![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/b43dc977-0581-4e11-a518-16d3436033a7)

* Nest user role management groups
    * e.g. "Sales"
* Into resource access rule groups
    * ACL_Resource_Capability
        * e.g. ACL_Sales Folders_Read
    * Assign permissions to implement access level
* Based on business logic
* Users -> Role -> Rule -> Resource

Integrating AGDLP principles into the structured approach of RBAC and nested Active Directory groups enhances the overall access control framework, providing administrators with a systematic method for managing permissions, a transparent overview of resource access and enforcing security policies across the organization. By combining RBAC, least privilege, and AGDLP, organizations can establish a robust and efficient access control mechanism that aligns with their specific security requirements and organizational needs.

## Security Groups Naming Schema

## External Resources

* For a more complete understanding please watch this video [Administrators’ Idol Windows and Active Directory Best Practices](https://www.youtube.com/watch?v=e-8kb6wCEhQ) 
* [NIST's Guide to Role-Based Access Control](https://csrc.nist.gov/publications/detail/sp/800-162/final)
* [Enhance security with the principle of least privilege](https://learn.microsoft.com/en-us/entra/identity-platform/secure-least-privileged-access)

