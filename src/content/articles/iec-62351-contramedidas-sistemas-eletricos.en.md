Imagine a customer requires the equipment at a substation to generate security event logs. The switches and firewalls already have that capability. Does the project also need a dedicated syslog server? The answer depends on a second question: is there a requirement to collect, retain, or analyze these events centrally? If so, the engineering team must check whether the customer's infrastructure can meet that demand or whether there is a gap to address.

This decision illustrates the starting point of Section 5.3.6 of **IEC TS 62351-1:2007**. The specification presents countermeasures as an interconnected set of technologies and policies. Applying every measure indiscriminately can make a system slow or difficult to operate. The first engineering decision is to identify which controls help meet each security need. Figures 3 through 7 illustrate these relationships.

## Figure 3 — Confidentiality

![IEC TS 62351-1:2007 Figure 3 — confidentiality countermeasures.](/images/articles/iec-62351-contramedidas-figura-3.png)

**How can access to sensitive information be limited?** The figure brings together two groups of measures. Identities, passwords, certificates, and role-based access control (RBAC) help determine who can view the information. Mechanisms such as TLS and VPNs can protect data in transit. The figure also shows that protection depends on ongoing work such as issuing, renewing, and revoking certificates and managing keys.

On an engineering workstation, for example, operators may have access to monitoring, while authorized maintenance staff can view configuration files. If those files need to move between networks, a protected channel reduces exposure in transit. The workstation's permissions determine who can open or export the files. These are two design decisions about the same information.

## Figure 4 — Integrity

![IEC TS 62351-1:2007 Figure 4 — integrity countermeasures.](/images/articles/iec-62351-contramedidas-figura-4.png)

**How can commands, data, and configurations be kept intact?** The figure links access control, cryptographic protection, digital signatures, and auditing to different parts of the problem. Restricting who can change a parameter reduces the likelihood of an unauthorized change. Cryptographic verification can help detect changes to a configuration. Logging the change makes it possible to investigate later.

In a FACTS system, one practical application is controlling changes to controller parameters and verifying that the loaded configuration matches the approved version. The figure also includes **CRC**, which is useful for detecting accidental errors. Detecting deliberate tampering requires an authenticated integrity mechanism, such as a message authentication code (MAC) or a digital signature, depending on the application. The figure's cryptographic references reflect the 2007 edition. Current projects should follow the requirements and profiles applicable to their deployment.

## Figure 5 — Availability

![IEC TS 62351-1:2007 Figure 5 — availability countermeasures.](/images/articles/iec-62351-contramedidas-figura-5.png)

**How can essential functions be kept running and restored after an interruption?** The figure links rate limiting, access control, monitoring, backup, and recovery. It also includes incident management during and after an event. In OT, the assessment must consider the effect of the control itself on performance, reliability, and operational safety.

If a firewall sits on a critical communication path, the project must verify how communication behaves during failures, restarts, and, where redundancy exists, failover. A restoration test should also show which functions can be recovered from available backups and how long that takes. The placement of the control in the architecture and the recovery test make availability a practical requirement.

## Figure 6 — Non-repudiation

![IEC TS 62351-1:2007 Figure 6 — non-repudiation countermeasures.](/images/articles/iec-62351-contramedidas-figura-6.png)

**What evidence can attribute an action to the person who performed it?** The figure connects identity, authentication, audit trails, and digital signatures. Each addresses part of the question. An individual identity indicates which account was used. The log records the action and its time. A digital signature can link signed content to a key, and linking that key to the responsible person depends on identity, certificate, and key management.

After a change to a protection IED, for example, an investigation may need to identify who approved and who carried out the change, as well as the installed version and time of the change. A shared account may show that an engineering action took place, but it limits attribution to an individual. Individual accounts, time synchronization, and protected logs make the evidence more reliable.

## Figure 7 — How controls are sustained throughout the lifecycle

![IEC TS 62351-1:2007 Figure 7 — security requirements, threats, countermeasures, and management.](/images/articles/iec-62351-contramedidas-figura-7.png)

Figure 7 brings the four security objectives together and shows that management underpins them. It includes risk assessment, key and certificate management, testing, change control, incident response, and compliance reporting. Some measures appear in several figures because they support different objectives. An audit trail, for instance, can help investigate an unauthorized change and attribute the action to an identity.

For a substation project, a capability can come from the equipment itself, shared infrastructure, or a dedicated component. The choice depends on where the control needs to work, who will operate it, and how it behaves when a dependency fails. An existing logging service may serve several systems if it meets the required segregation, retention, and availability needs. A dedicated service makes sense when there is a demonstrable gap.

## From requirements to architecture

During a design review, four questions help justify each countermeasure:

1. **What capability is required, and which risk does it address?** Generating, centralizing, and correlating events are distinct capabilities.
2. **What does the existing architecture already provide?** Check the equipment's built-in features and the services available in the customer's environment.
3. **What gap remains?** Closing the gap may require a configuration change, an integration, a process change, or a new component.
4. **How will compliance be demonstrated and maintained?** Define the test evidence and who will be responsible for operation, maintenance, and recovery.

Each line item in the *Bill of Materials* (BoM) can then be traced back to the requirement that prompted its inclusion. The same analysis can show when a configuration or an existing service already meets the requirement. That traceability helps keep the architecture proportionate to the risk and practical for the people who will operate it.

*Primary reference — IEC TS 62351-1:2007, Section 5.3.6 and Figures 3 through 7. [View the publication in the IEC catalogue](https://webstore.iec.ch/en/publication/6903).*
