Which countermeasure helps meet which security need? That question guides Section 5.3.6 of **IEC TS 62351-1:2007**. The specification describes countermeasures as a set of interconnected technologies and policies. Applying them indiscriminately to every system can impair performance and make operation more difficult. Selection starts with the protection each system needs and the conditions under which it must operate.

Figures 3 through 7 provide informative examples of how threats, technologies, services, and management practices relate to one another. The arrows help explain those relationships. One mechanism supports another, and the same countermeasure can contribute to more than one security objective.

## Figure 3 — Confidentiality

![Figure 3 — Confidentiality. IEC TS 62351-1:2007](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-3.png)

Figure 3 starts with the threat of unauthorized access to information. It shows how user identification, authentication, and role-based access control help restrict who can view data. It also presents mechanisms such as TLS and VPNs, which can protect information in transit when configured for that purpose.

In a substation, this means looking at both who can open engineering files and how those files are transferred. If the channel relies on certificates for protection, that protection also depends on processes for issuing, renewing, and revoking certificates. This relationship between technology and management appears at the bottom of the figure.

## Figure 4 — Integrity

![Figure 4 — Integrity. IEC TS 62351-1:2007](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-4.png)

Figure 4 brings together controls that help preserve information integrity. Permissions restrict who can change data or configurations. Cryptographic mechanisms can verify whether received content has been modified. Auditing helps reconstruct what happened when a change is detected.

In a power system control application, the question might be whether the configuration loaded on a device matches the approved version. The figure also includes CRC, which helps detect accidental errors. When the threat is deliberate tampering, protection requires an appropriate authenticated integrity mechanism, such as a message authentication code or a digital signature, depending on the application.

## Figure 5 — Availability

![Figure 5 — Availability. IEC TS 62351-1:2007](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-5.png)

Figure 5 addresses denial of service and the prevention of authorized access. It links preventive measures, such as rate limiting and access control, to monitoring, incident response, backup, and recovery. Availability depends on both how the system behaves during an interruption and whether its functions can be restored.

If a firewall is placed on an essential communication path, its effect must be assessed both during normal operation and under failure conditions. Likewise, the value of a backup for availability can only be assessed once it is clear which functions it can restore and how long recovery takes.

## Figure 6 — Non-repudiation

![Figure 6 — Non-repudiation. IEC TS 62351-1:2007](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-6.png)

Figure 6 addresses the ability to produce evidence about an action that someone may deny or claim to have performed. It connects identity, authentication, audit logs, and digital signatures. The quality of that evidence depends on how these mechanisms are combined and managed.

After a change to a protection IED, for example, it may be necessary to show which identity made the change, when it happened, and which version was applied. A shared account limits attribution to an individual. Individual identities, protected logs, and consistent timestamps strengthen the evidence. When a digital signature is used, the association between the key and its holder must also be verifiable.

## Figure 7 — The overall picture

![Figure 7 — The overall picture. IEC TS 62351-1:2007](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-7.png)

Figure 7 places the four objectives side by side and shows security management at the foundation of the architecture. Risk assessment, testing, monitoring, change control, certificate management, and incident response sustain technical controls over time.

The appearance of auditing in several figures illustrates this interdependence. The same log can help investigate an unauthorized change, reconstruct an interruption, and attribute an action to an identity. That benefit depends on what the log contains, how it is preserved, and whether it can be retrieved when needed.

## From reading the figures to making engineering decisions

To apply Section 5.3.6, start with the function of the system and the threat that needs to be addressed. Then identify the countermeasures that support that objective and examine their dependencies. A control may require identity management, certificate renewal, recovery capabilities, or changes to team procedures. These conditions are part of the architecture decision.

A well-founded choice should answer three questions. **What need does this countermeasure address? Which technologies and processes does it depend on? How will we verify that it works under real operating conditions?** The answers show which controls make sense for the system and what it will take to keep them effective throughout its service life.

*Reference — IEC TS 62351-1:2007, Section 5.3.6, “Security countermeasures”, and Figures 3 through 7. [Publication in the IEC catalogue](https://webstore.iec.ch/en/publication/6903).*
