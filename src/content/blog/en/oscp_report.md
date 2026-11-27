---
title: "OSCP: How to Write the Exam Report"
description: "A guide to structuring and writing a report for OffSec's OSCP exam, with an illustrative PDF example."
pubDate: 2026-11-26T12:00:00-06:00
heroImage: '../../../assets/oscp/oscp_report.png'
lang: "en"
translationKey: "oscp-report-example"
category: "OSCP"
---

In this post, I will explain how to structure and write a report for OffSec's OSCP exam. We will go through the template's fields to understand what belongs in each one, how to present proof, and which mistakes to avoid. At the end, a PDF shows these instructions applied to a sample document.

---

## Sections

To explain how to write the report, I will use the <a href="https://docs.sysreptor.com/offsec-reporting-with-sysreptor" target="_blank" rel="noopener noreferrer">OSCP template available in SysReptor</a> as a reference.

In this template, **Sections** contains five parts: **Student**, **Document Control**, **High-Level Summary**, **Methodologies**, and **Appendix**. Each serves a purpose in the document. We will not use **Appendix** in this example; below, we will go through the other four parts one by one and explain what belongs in each.

---

### Student

The first section, **Student**, contains the name, OSID, and email address of the student submitting the report.

### Document Control

**Document Control** records the report title, date, and version.

### High-Level Summary

This section lets readers understand the outcome before reviewing each command. In SysReptor, it contains two fields: **High-Level Summary** and **Recommendations**.

#### High-Level Summary

This field answers three questions: **what was assessed, how far the assessment progressed, and why the result matters**. Start with a brief description of the scope and the assessment's starting point. Then summarize the confirmed outcome for each environment: which systems were compromised, the final level of access, and which remained uncompromised. End with the main weaknesses and their potential impact. A reader who only reviews this part should understand the outcome without reconstructing it from commands.

Write a synthesis, not a timeline of exploitation. Every outcome you mention should be supported later in **Findings**. If you found a credential but did not verify that it worked on another system, describe it as a possible path that still needs validation; do not claim lateral movement. Save commands, screenshots, and the explanation of each step for the technical section.

#### Recommendations

Here, turn the weaknesses in the summary into **actions that reduce risk**. Group recommendations by problem and put the most urgent ones first. For each, state what needs to change and which risk that change reduces. For example, if a packet capture was accessible to users who should not see it, recommend restricting downloads; “improve security” does not tell the reader what to do.

Keep this field focused on general measures and leave detailed technical instructions with the corresponding finding. Do not add recommendations unrelated to what was observed or describe untested systems as vulnerable. If a possible path was not validated, you may recommend investigating it while making clear that it is not yet a confirmed finding.

### Methodologies

**Methodologies** describes the process followed during the assessment. It helps readers understand where testing began, how possible access paths were identified, and what was done when testing ended. The template divides it into six fields, covered below.

#### Methodologies

Present the assessment's overall approach. Explain the order of the stages you performed—such as reconnaissance, enumeration, validation, access, and later review—and any condition that changed the starting point, such as receiving credentials for an *assumed breach* scenario. This helps the reader understand why certain tests came before others.

Include only stages you actually performed. Describe the shared process here; commands, results, and decisions specific to each machine belong in **Findings**.

#### Information Gathering

Identify the systems in scope and the information available before attempting access: names, IP addresses, known roles, reachable networks, and any initial credentials supplied. If access to an internal network depended on a machine with two interfaces, explain that here. The reader can then understand where the targets came from and where testing began.

Make clear which information was supplied at the start and which was discovered during testing. Including a system in scope does not mean it was compromised; each target's outcome is documented later. Avoid publishing passwords in the public version of the report.

#### Service Enumeration

This field explains **how you identified available services** and what you were looking for. Describe the general sequence: port discovery, service and version identification, and further checks based on the results. If you used different techniques for web services, SMB, or WinRM, state why you examined them.

Do not turn this field into a list of every scan result. In **Findings**, under the relevant target, include the exact commands, significant output, screenshots, and interpretation that justified the next step. A detected version alone should not be presented as a confirmed vulnerability.

#### Penetration

Summarize how the identified paths were validated and what access was gained. Distinguish initial access from privilege escalation or possible movement to another system. State the level of access achieved and the general method that enabled it, without repeating the full command sequence yet.

Limit the outcome to what you verified. Finding a credential or identifying a possible technique does not prove that the credential works or that the technique succeeded. The detailed path and its evidence belong in **Findings**.

#### Maintaining Access

Explain how you kept access long enough to continue testing and whether you established any persistence mechanism. If you only used an SSH or WinRM session and did not create accounts, tasks, or services to regain access, say so briefly. This makes clear what access was maintained and whether the system was changed.

Describe only mechanisms you actually configured. An open session lets you continue working but does not prove that access would persist after it closes.

#### House Cleaning

Record what you left on the systems during the assessment and what you did with it at the end: transferred files, tools run, accounts created, or settings changed. State which artifacts were removed, which remained, and how you checked their status. This shows what changes the assessment may have left behind.

If you did not verify that a file was removed or a change reverted, say so. Cleanup should describe confirmed actions; a general claim that “everything was restored” needs supporting evidence.

## Findings

In SysReptor, **Findings** groups technical results by target. Each machine has its own record: identification, discovered services, initial access, privilege escalation, and proof of the outcome. This structure lets another person follow the path from the first observation to the access gained and check which evidence supports each claim.

The template separates **Standalone Machines** from the **Active Directory Set**. We will first cover what to write in each field for a standalone machine, then turn to the AD set. The PDF linked at the end shows what a completed report looks like.

### Standalone Machines

**Standalone Machines** contains machines assessed independently of the Active Directory set. Create a record for each one with two parts: details identifying the target and the technical walkthrough. In the latter, explain the tests in order, with their commands, results, and screenshots. Each image should show the result you describe and have a caption stating what it proves.

#### Standalone #1

##### Target details

###### Target Name

Enter a name that identifies the target unambiguously. If the template shows **Target #1**, you can replace it with an identifier such as **Standalone #1**. Use the same identification in headings and screenshot references so readers know which machine each piece of evidence concerns.

###### IP Address

Record the IP assigned to the target and check that it matches the address in commands and screenshots. If the address changes during a practice session, explain which session each piece of evidence belongs to. An inconsistent IP can make it impossible to verify that the results concern the target described.

###### Target Type

Select the group to which the machine belongs. Here that is **Standalone Machines**, because the target is assessed independently. This field keeps standalone and AD set walkthroughs separate in the report and its index.

###### Severity

State the severity of the documented weakness and justify it using the access gained, the conditions needed to exploit it, and its impact. Severity should reflect what the evidence shows; obtaining a flag alone does not justify **Critical**. If the template groups several weaknesses under one target, explain which part of the chain supports the chosen rating.

##### Technical walkthrough

###### Service Enumeration

Start with the **full port scan**: include the command you ran, the target IP, the output showing open ports, and a readable screenshot of that output. If you then ran a targeted scan to identify services and versions, add its command, relevant results, and another screenshot. Explain why you moved from the first scan to the second and which service you chose to investigate as a result.

Document later checks that influenced that decision, including negative results. Support each significant result with a screenshot and a sentence explaining what it proves. Avoid pasting long output without pointing to the useful lines; **a detected version does not yet prove a vulnerability**.

###### Initial Access

Explain the path from the service investigated to the **first session** on the target. For each step, show the request, command, or action taken, the part of the response that motivated the next step, and a screenshot supporting it. If a credential was involved, explain how you obtained it and what test confirmed it worked, without exposing its value in the public version.

Finish with the command that produced the session and a screenshot showing the connection, the identity obtained, and the system reached. If you used the same credential on different services, document the validation on each one. The account should let a reader reproduce the access without guessing how you moved from a finding to a shell.

###### Privilege Escalation

Start by showing **which user or access level you had**. Include the local enumeration commands that revealed relevant permissions, services, or configurations, along with their output and screenshots. Explain why one of those results allowed you to attempt escalation. Then document the command or technique used, its result, and a screenshot confirming the new identity or privileges gained.

If a tool or reference helped you choose the technique, identify its source and explain what it contributed. An automated recommendation is a lead; proof of escalation must show the result on the target. Readers need to see both the condition exploited and the final verification.

###### Post-Exploitation

Record checks performed after gaining access and place the **final proof** here. For each proof file, show the command used to read it, the result, and a screenshot from the appropriate session. If there is both user and administrator proof, present them separately so each supports the corresponding access level. Close with a brief summary of what was verified and what remains untested.

In an **OSCP exam**, proof files and their requirements are governed by OffSec's <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">Exam Guide</a>. For each `local.txt` or `proof.txt`, OffSec requires **the file contents in an interactive shell, read from its original location using `cat` or `type`, with the target IP visible in the screenshot**. On Linux, the IP can be shown with `ip addr` or `ifconfig`; on Windows, use `ipconfig`. The value must also be submitted to the control panel before the exam ends. Keep the flag and IP visible in the screenshot; if you hide passwords, do not cover required proof.

Before closing the target section, check that IPs, identities, and paths remain consistent throughout, and that every significant technical step has its corresponding command, result, and screenshot.

### Active Directory Set

In **Active Directory Set**, document the machines in the domain environment. Create a record for each target you need to report and explain how far you progressed on it, following the exam instructions. Relationships between machines matter: state which machine you tested from, which network you could reach, and which identity you used. Discovering another host or credential may open an investigative path, but claim access to that host only after verifying it.

For practical purposes, the sample PDF develops one workstation from a fictional set. Here, we will cover how to fill in the fields for **any machine in the set**; the linked document at the end shows them applied to that scenario.

#### Machine in the set

##### Target details

###### Target Name

Enter the machine name as identified in the environment or the exam instructions. Keep that name consistent across headings, commands, and screenshot captions. If a name resolved to several addresses or changed during testing, explain which one belongs to the target documented here.

###### IP Address

Record the machine's IP and check that it matches the scans, connections, and screenshots. If you reached it through an internal route or another machine in the set, explain where it was reachable from so readers can follow the network path.

###### Target Type

Select **Active Directory Set**. This places the target in the domain environment and distinguishes it from a standalone machine. Describe its role, such as workstation or server, when you have identified it and the role helps explain the path.

###### Severity

Rate severity based on the confirmed weakness, the access gained, and the potential impact on the domain. Support the rating with the evidence presented below. A discovered credential or a host visible on the network does not, by itself, justify claiming that other systems were compromised.

##### Technical walkthrough

###### Service Enumeration

Start with a **port scan of the machine**: show the command, IP, services found, and a readable screenshot. If you ran a targeted scan or enumerated services such as SMB, LDAP, or WinRM, add the commands, relevant results, and their screenshots. Explain what each test revealed about the machine and why you pursued a particular route.

If you had credentials from the start, state that they were supplied for an *assumed breach* scenario and separate unauthenticated checks from those performed with that identity. When enumerating shares or domain information, record the observed permissions and the account used for the query. A positive response from a service does not prove administrative access: show exactly what action was possible and support it with the corresponding screenshot.

###### Initial Access

Explain **how you obtained the first session** on the machine. If the exam supplied initial credentials, present them as the starting point; if you discovered them during the assessment, state where they appeared and how you validated their use. Show the connection command or procedure, its result, and a screenshot of the session. Check the identity and machine with commands such as `whoami` and `hostname` so the access gained is clear.

If you reached the session from another machine in the set, document that path too: which host was the source, how the internal network was reached, and which identity was used. Do not infer interactive access merely because authentication to a service worked. Hide passwords in a public version without covering commands or proof of access.

###### Privilege Escalation

Start with the identity and privileges of the initial session. Include local enumeration commands—such as `whoami /priv`, group checks, or service checks—along with their results and screenshots. Identify the configuration that allowed you to attempt escalation and explain why the selected technique applied to that machine.

Then show the command or procedure executed and a screenshot of the final check, such as `whoami` from the new session. If you used an external tool, identify its source. A privilege's presence is the finding that directs the test; claim a higher level of access only when the result demonstrates it.

###### Post-Exploitation

Record checks performed after gaining access and the final proof for that machine. If you read a proof file, show the command, output, and screenshot from the appropriate session. If you found credentials or sensitive files, explain where they were, which account they concerned, and what risk they suggested; hide the password in a public version. Document any later attempt to use those details on another host in that target's record, and distinguish verified access from work left untested.

For a real exam, the `proof.txt` screenshot must follow <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">OffSec's guide</a>: read it with `type` from its original location in an interactive shell, show the contents, and include **the target IP using `ipconfig` in the same screenshot**. Submit the value to the control panel before the exam ends as well. Close the record with the access confirmed on that machine and the limits of what you could verify.

## Sample report PDF

Now that you know what belongs in each section and how to support the technical walkthrough, see the <a href="https://drive.google.com/file/d/1rf6PsHAJq65m2XzwCdg63mCAzMNAJ2eL/view?usp=sharing" target="_blank" rel="noopener noreferrer">sample report PDF</a>. It simulates what an OSCP exam report prepared in SysReptor could look like: **Cap**, a Hack The Box machine, represents the *standalone* target, while one workstation from a **fictional Active Directory set** shows how to document a machine in the domain environment.

The PDF brings the general sections, findings, and walkthrough evidence together. Use it as a reference for structuring and presenting your own report. The Active Directory set and its results are illustrative; some screenshot locations remain marked as placeholders, and the document contains no material from a real exam.
