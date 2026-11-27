---
title: "OSCP: What You Need to Know to Pass on Your First Attempt"
description: "My experience preparing for and passing OSCP: exam structure, scaled scoring, practice platforms, tools, reporting, and lessons I would apply next time."
pubDate: 2026-11-23T12:00:00-06:00
heroImage: '../../../assets/oscp/oscp.png'
lang: "en"
translationKey: "oscp-first-attempt-guide"
category: "OSCP"
---

Preparing for **OSCP** goes beyond completing practice machines. During the exam, you need a methodology that helps you decide what to check, recognize when a path is getting you nowhere, and return to enumeration without losing track of time or documentation.

In this post, I share how I prepared to pass **OSCP** on my first attempt, along with what happened during the exam. I cover its structure, the scoring change, and the resources I used. Drawing on the points where I got stuck, I explain what helped me move forward and what I would change if I took it again.

This article does not reveal solutions or details of actual exam targets. Its purpose is to help you build a working methodology and arrive better prepared on exam day.

---

## The OSCP scoring change

OffSec has announced a change to how results for the OSCP exam are calculated. Its official documentation presents this scoring change under the **OSCP+** name. If your exam **starts on or after December 1, 2026, at 08:00 GMT**, your points will be converted to a **100 to 500** scale, with **400 scaled points required to pass**. Attempts starting before that time keep the traditional threshold of **70 raw points out of 100**. The change affects the final result calculation; the exam structure, raw objective values, and reporting requirements stay the same. OffSec explains the process in its <a href="https://help.offsec.com/hc/en-us/articles/54589877508884-OSCP-Equated-Scaled-Scoring-FAQ" target="_blank" rel="noopener noreferrer">scaled scoring FAQ</a>.

Why introduce this scale? According to OffSec, exam sets do not all have exactly the same difficulty. A harder set might require fewer than the 70 raw points previously needed to pass; an easier one might require more. **I understand that goal, and it seems reasonable to me:** the difficulty of a set should neither help nor disadvantage the candidate who receives it. The new scale is also not a direct percentage: **400 out of 500 does not mean 80% of the raw points**.

However, there is one aspect that **does not convince me: the uncertainty this system creates for candidates during the exam**. OffSec does not publish how raw points convert to scaled scores for each set, so you cannot know how many you actually need to reach 400. Under the old system, reaching 70 gave you a clear reference, provided you documented the objectives properly. Now you could reach the same 70 points and still have no way of knowing whether they are enough.

It also affects how you approach the exam. The three independent machines offer a maximum of **60 raw points**. If a difficult set required 60 or fewer to pass, it would theoretically be possible to do so without completing Active Directory. But because you do not know your set's conversion, you cannot tell whether that scenario applies to your exam or base your preparation on it.

Without a public raw point threshold, **I would personally aim for at least 80 raw points** if I had to take the exam again. That would give me some margin above the old 70-point reference; **it is neither an official requirement nor a guarantee** of reaching 400 scaled points. I would still prepare to compromise every machine, including the full Active Directory set, rather than stopping at a total that only appears sufficient.

Finally, this uncertainty makes it even more important to **always submit your report**, as OffSec recommends. You might have reached the required score without knowing it, even if you think you fell short. Points are awarded only for objectives documented according to the exam requirements.

## How is the OSCP exam structured?

The OSCP exam is divided into two parts that contain **six machines** in total: three independent targets, known as *standalones*, and an Active Directory environment with another three.

The first part can include different combinations of Linux and Windows machines. For example, you might get two Linux targets and one Windows target; my exam was the other way around: **two Windows machines and one Linux machine**. They are called *standalones* because each is solved separately, outside the Active Directory chain.

Each machine is worth up to **20 raw points**. You earn 10 for initial access and another 10 for escalating privileges to `root` or administrator. Fully compromising all three would therefore give you **60 raw points**.

The second part is the **Active Directory environment**, worth the **remaining 40 points**. Unlike the standalones, its three machines belong to the same network and are connected to one another. To start this scenario, OffSec gives you credentials that simulate an *assumed breach*. In other words, you begin with initial access and must enumerate the environment to find paths toward the other objectives.

To make the point distribution easier to follow, imagine the machines are called **MS01**, **SRV01**, and **DC01**. I am using these names only as examples; they are not the names of actual exam targets:

- **MS01:** 10 points for completing the objective on the first machine.
- **SRV01:** 10 points for completing the objective on the second machine.
- **DC01:** 20 points for compromising the domain controller.

OffSec also provides the **IP addresses of all six targets**, so you can focus on the assigned machines without having to discover additional ones. Their addresses and specific instructions appear in the exam environment and your Exam Control Panel. For the official breakdown, OffSec's <a href="https://help.offsec.com/hc/en-us/articles/4547917816468-OffSec-OSCP-Exam-with-AD-Preparation" target="_blank" rel="noopener noreferrer">exam structure article</a> explains how the points are distributed.

Together, the two parts offer a maximum of **100 raw points**. You have **23 hours and 45 minutes of practical exam time** to work on those objectives. Afterward, you have **another 24 hours to submit your report**, although that deadline is measured from your scheduled exam end time, even if you finish early.

Because practical exam time also includes your breaks, plan time for meals, notes, and evidence screenshots as you work. That way, you will have what you need to explain clearly how you reached each objective in your report.

## What does OSCP really test?

In my experience, OSCP tests your methodology, your problem-solving ability, and, above all, your mental resilience when things do not go as planned. That is where OffSec's familiar **“Try Harder”** motto makes sense to me. Knowing techniques matters, but so does being able to investigate and adapt when your first approach fails.

### The standalone machines

Independent machines can present very different scenarios. On one, the entry point might be a vulnerable service; on another, you may need to enumerate a web application and understand how to exploit it. Downloading a public exploit and running it without checking the conditions on the target will not always be enough.

When you start a machine, **your objective is to find a valid path to initial access**. That access could come through a reverse shell, credentials that let you connect to a service, or another technique within the exam's scope. Keeping the objective in mind helps you decide which findings deserve attention first.

It is easy to lose time following a vulnerability that may exist but does not bring you closer to access. Imagine examining a web application and spending hours on a possible **Server-Side Template Injection**. Before going further, ask whether you have confirmed the hypothesis and whether you might be missing a simpler route. The point is not to dismiss advanced techniques, but to choose the next step based on the evidence you have.

That is an easy way to fall into a *rabbit hole*: a line of investigation that consumes time without bringing you closer to the objective. I find it useful to set a time reference so I can recognize when that is happening. For example, if I have spent **15 or 20 minutes trying to crack one or more passwords** without a useful result, that path is probably not the one to prioritize right then. It is not a hard rule, but it is a signal to pause and question my assumption.

When that happens, I go back to enumeration: I revisit the services, the application, and any findings I may have dismissed too quickly. Pushing the same idea without new evidence often helps less than taking another look at the environment. **Enumerate, enumerate again, and check what you missed: in OSCP, enumeration is your best friend.**

To make that return to enumeration more useful, I recommend reviewing the **PEN-200** syllabus. It can help you identify which skills to prioritize and what questions to ask about each service, instead of running tools without a clear purpose.

### The Active Directory environment

One point matters before you practice this part: **OSCP's AD environment is not solved solely with Active Directory techniques**. You will also need skills you would use against a standalone Windows machine. In particular, knowing how to enumerate the system, review what you find after gaining access, and escalate privileges locally may be the key to reaching the next objective.

As explained earlier, OffSec presents the environment as an *assumed breach*: you receive initial credentials to simulate an organization that has already been compromised. From that foothold, you need to investigate which users, permissions, services, and files are available to you. That information may lead to more credentials, a local privilege escalation opportunity, or a domain misconfiguration. Sometimes the path combines several of these steps.

If you focus only on AD-specific attacks, it is easy to overlook what is happening on the Windows machine you have already accessed. Even when a domain technique appears later in the chain, **incomplete local enumeration or a privilege escalation roadblock may prevent you from reaching it**. That is why I recommend practicing post-access information gathering rather than assuming every step will be solved with AD tools.

I also consider **practicing pivoting essential preparation for this environment**. If another target sits on a network segment you cannot reach directly, you will need to use a compromised machine as a route into that network. You do not have to start with extremely complex topologies, but you should know how to configure your tools and verify that you can reach internal systems before the exam. I return to pivoting later when discussing the tools I used; for now, treat it as seriously as Windows enumeration.

## Why is OSCP considered so difficult?

One of the main difficulties of OSCP is not necessarily the vulnerabilities themselves, but **the conditions under which you have to solve them**. A technique you know well can feel very different after hours of work, with limited time and without some of the tools you normally use.

With the time limit already described, every decision matters. The clock keeps running while you investigate, eat, or rest, so you need to know when to pursue a hypothesis and when to change direction. Fatigue also builds as the hours pass, and a simple mistake can take far longer than usual to resolve.

The tool restrictions add another layer of pressure. OffSec prohibits automated exploitation tools such as **SQLmap** and limits **Metasploit and Meterpreter** to one machine. **AI chatbots or assistants**, including ChatGPT, are not allowed during the exam either. You can consult documentation, your notes, and other online resources under the official rules, but you must analyze and apply that information yourself. Before taking the exam, read the complete restrictions in OffSec's <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">Exam Guide</a>.

Looking back at my attempt, **I do not think the vulnerabilities in my set were exceptionally complex**. Yet time pressure, fatigue, and those restrictions made some situations much harder than they would have been during ordinary practice. Several times I got stuck on problems that had nothing to do with finding a vulnerability: a tool returned an error, a command had the wrong syntax, or I was missing a parameter.

In those moments, an AI assistant probably could have helped me identify the cause more quickly. I could not use one during the exam, so I had to read documentation, try alternatives, and work out for myself what was going wrong. That is part of OSCP's value to me: **it tests your ability to investigate, adapt, and keep going when the solution is not obvious**.

Things will not always work on the first attempt. Sometimes you must change your approach or spend time understanding a failure before you can move forward. That is why, more than memorizing commands or relying on one tool, you need a methodology that helps you make decisions even when you are tired or stuck.

## How I prepared for OSCP

Before discussing resources, I think it helps to give you some context. I had already passed **CJCA and CPTS** when I took OSCP, although I had been studying pentesting for only about **eight months** and still considered myself relatively new to the field. That foundation shaped my preparation; **it does not mean you need prior certifications** to take the exam.

### Study material

I bought the OffSec package that included course access and an exam attempt, but used very little of the official material: I completed about **2%**. I looked at a few lessons and decided not to continue because I had just finished Hack The Box Academy's *Penetration Tester* path while preparing for CPTS. At that point, I preferred to spend more time on practice machines and learning OffSec's style.

If you want broad technical training, **I consider the CPTS path an excellent option**. In my experience, it covers practically all the technical knowledge I needed for OSCP and goes deeper into some topics. Completing the path also meets the <a href="https://help.hackthebox.com/en/articles/12741732-academy-certifications" target="_blank" rel="noopener noreferrer">training requirement to sit CPTS</a>, so the same study can support both certifications. My <a href="/en/blog/cpts/" target="_blank" rel="noopener noreferrer">CPTS preparation guide</a> explains how I worked through it.

Still, **technical knowledge alone does not prepare you for OffSec's exam style**. Knowing how to exploit a vulnerability is one part; recognizing how its scenarios are designed, managing your time, and moving forward without a known solution is another. That is why I put so much emphasis on practice.

### Practice platforms

As I prepared, I noticed that **OffSec** and **Hack The Box** machines share technical foundations but do not always present problems in the same way. Enumeration, the route to initial access, and the steps needed to complete an objective can vary considerably. I therefore tried not to apply the exact same sequence to both platforms. I wanted to understand how OffSec's scenarios were designed and adjust my methodology accordingly.

To choose machines, I used the lists by <a href="https://docs.google.com/spreadsheets/d/1dwSMIAPIam0PuRBkCiDI88pU3yzrqqHkDtBngUHNCw8/" target="_blank" rel="noopener noreferrer">TJ Null</a> and <a href="https://docs.google.com/spreadsheets/d/18weuz_Eeynr6sXFQ87Cd5F0slOj9Z6rt/" target="_blank" rel="noopener noreferrer">Lain</a>, two well-known community references. **Most of my practice took place on OffSec Proving Grounds**, because its machines helped me become familiar with the way OffSec presents these challenges. The lists can guide your practice, but no machine guarantees that it will match what appears on the exam.

That did not mean giving up Hack The Box. I used it as a complement when I needed to go deeper into a particular topic. For example, if Proving Grounds does not give you enough scenarios to practice **SQL Injection**, you can find additional machines on Hack The Box. I also used **Hack Smarter** to strengthen my knowledge and practice Active Directory environments.

### OSCP A, B, and C labs

Among the PEN-200 resources, I would pay particular attention to the **OSCP A, B, and C** labs. These practice scenarios include standalone machines and an Active Directory environment. In my view, **the AD sets are especially valuable** because their structure and the way you progress between machines are quite similar to what you might encounter in the exam.

I recommend saving them until you have a reasonably solid methodology and are close to taking the exam. Try to solve them under a time limit, without writeups, and using only tools and resources OffSec permits. This lets you see whether your approach holds up under pressure, where you still struggle, and what you need to strengthen before the real attempt.

### How I organized my practice

I grouped machines by operating system and type of environment. I worked on **Linux** first, then **Windows**, and finally **Active Directory**. My goal was not simply to complete more labs; I wanted to build and refine a methodology for each context.

Solving several Linux machines in a row helped me see which enumeration steps worked, which tools were useful, and what checks I was missing. After each machine, I updated my notes and tested those changes on the next one. I repeated the same process with Windows and AD.

Over time, I began to recognize patterns and correct mistakes before repeating them. This gave me a more consistent way to work, without having to improvise from scratch on every target. It was a crucial part of my preparation: **in OSCP, you need to know how to continue when no clear path appears**, as well as how to exploit a vulnerability once you find one.

### How I used writeups

I want to be open about another part of my preparation: **I consulted writeups to make progress on quite a few machines, even after passing CPTS**. I know some people prefer to avoid them entirely, but they helped me spot what I was missing and improve my methodology.

I did not turn to them first. I tried to exhaust the routes I had identified, test other approaches, and give the problem a reasonable amount of time. If I was still stuck, I read the solution with a specific question in mind: **what information was in front of me that I failed to use, or what alternative had I not considered?**

Copying commands until you gain access may help you finish a machine, but it does little for your ability to solve the next one. If instead you understand why you missed the path, add that lesson to your notes, and reproduce the route without help, the writeup becomes a learning tool.

In the end, preparation is not about proving that you can finish every lab without consulting anything. It is about learning from each scenario and developing the skills to investigate independently on exam day.

## Tools I used

The best tools are the ones whose results you can interpret and whose failures you can troubleshoot. These are some I incorporated into my methodology, beginning with projects I have worked on myself.

### Projects I developed or adapted

- <a href="https://github.com/y0naldez/Credential-Hunting" target="_blank" rel="noopener noreferrer"><strong>Credential Hunting</strong></a> is a fork I have adapted to search for possible credentials and sensitive files on Linux and Windows. I used it to support credential hunting while still reviewing findings and their context manually.
- <a href="https://github.com/y0naldez/PrivScout" target="_blank" rel="noopener noreferrer"><strong>PrivScout</strong></a> is one of my projects for analyzing and prioritizing possible Linux privilege escalation paths. It focuses, among other things, on SUID permissions, `sudo -l` results, and file capabilities. It uses references such as GTFOBins to help me decide which findings deserve closer inspection instead of simply producing a long list of results.
- <a href="https://github.com/y0naldez/PrivTrace" target="_blank" rel="noopener noreferrer"><strong>PrivTrace</strong></a> is my Windows privilege escalation analysis tool. It checks the current user's privileges and groups, along with services, scheduled tasks, and permissions on files or executables. Its focus is on relating those conditions to suggest possible paths that I then validate manually.

### Other tools I used

- <a href="https://github.com/brightio/penelope" target="_blank" rel="noopener noreferrer"><strong>Penelope</strong></a> helped me manage reverse shells and work with interactive sessions. I prefer it to Netcat for this task because of the features it offers for handling multiple sessions.
- <a href="https://github.com/peass-ng/PEASS-ng" target="_blank" rel="noopener noreferrer"><strong>PEASS-ng</strong></a>, which includes **LinPEAS** and **WinPEAS**, helped with local enumeration of possible privilege escalation vectors on Linux and Windows. Its output provides leads to investigate, not confirmed vulnerabilities.
- <a href="https://github.com/itm4n/PrivescCheck" target="_blank" rel="noopener noreferrer"><strong>PrivescCheck</strong></a> complemented Windows enumeration with checks for possible privilege escalation paths. I then reviewed each result in the context of the machine.
- <a href="https://github.com/Pennyw0rth/NetExec" target="_blank" rel="noopener noreferrer"><strong>NetExec</strong></a> was useful for enumerating Windows and Active Directory services or hosts, querying information through protocols such as SMB, LDAP, and WinRM, and validating credentials and permissions.
- <a href="https://github.com/login-securite/lsassy" target="_blank" rel="noopener noreferrer"><strong>Lsassy</strong></a> supports remote credential extraction on Windows when you have the necessary privileges. Whether it works can depend on the Windows version and the protections enabled.
- <a href="https://github.com/nicocha30/ligolo-ng" target="_blank" rel="noopener noreferrer"><strong>Ligolo-ng</strong></a> was my choice for pivoting: it lets you use a compromised machine as a route into internal networks. Practice configuring it before the exam so you do not have to learn it when you need to reach another segment.

None of these tools replaces manual verification. An enumeration result becomes useful only when you understand it and validate the conditions behind it. You should also test the versions you plan to use and prepare alternatives: compatibility problems on a recent version of Windows cost me several hours during my exam.

## My exam experience

### Proctoring and preparing my workstation

My exam was scheduled for **9:00 a.m.**, and I joined the proctoring session at around **8:48 a.m.** I expected to start the practical work soon afterward, but the checks took longer than planned. I was asked to uninstall several tools I used for programming and other projects, including the Codex app, Tailscale, some Cloudflare services, and several communications SDKs.

The biggest problem was **Cloudflare Tunnel**. I had forgotten that its services were still installed, and they kept appearing whenever I ran OffSec's verification script, even after I tried to remove them. I recommend checking the applications and services running on your workstation before exam day; finding them during proctoring can cost you considerable time. **This describes the checks I faced that day**, not a general ban on all those tools.

Another issue arose when the proctor's system could not match my name to my identity document. I was asked to provide a scanned copy. Before your exam, check that your full name is recorded correctly in your OffSec account and matches your ID. Having a readable digital copy available may also help if you face a similar problem.

Once that was resolved, I had to show my work area through a **360-degree camera check**, including the space beneath my desk. After the checks were complete, I received the exam VPN instructions by email and could finally begin.

### My experience with Active Directory

I chose to start with **Active Directory**. I had recently taken CPTS and practiced more complex AD environments, so I felt comfortable tackling this section first. The first **10 points** came fairly quickly: I earned them about **30 minutes** after starting.

The roadblock came soon afterward. I encountered a very recent version of Windows, and some tools I normally used were not compatible with it. Although I had a fairly clear idea of what I needed to investigate, getting the tools to work took much longer than I expected. I spent about **three hours** testing possible fixes for one of those compatibility problems.

After several hours in AD, I stopped for lunch. My break lasted around **an hour and a half**, and stepping away helped me approach the problem again. Do not be afraid to take breaks during the exam: when you have been stuck for a long time, pushing on without rest can make you miss what is in front of you. Just notify the proctor when you leave and return, following their instructions, even if you do not always receive an immediate reply.

When I came back, I continued working on the same issue. After approximately **another hour and a half**, I resolved the compatibility problem and earned the next **10 points**. I now had **20 AD points**, but part of the environment remained. I decided not to spend more time on it then; before moving to the standalone machines, I took another break of about **one hour**.

That stage taught me an important lesson: it is not enough to confirm that a tool works in the labs where you practice. Test it on newer Windows versions as well, and know what alternatives you have if it fails during the exam.

### My experience with the standalone machines

After that second break, I moved to the independent machines and made much better progress. I solved the first two in about **an hour and forty minutes each**, roughly the same time I usually needed in practice. That helped me recover some of the hours I had lost in AD.

The final machine, however, took about **three hours**. I did not find its vulnerability especially complex; the problem was how tired I had become. I started making mistakes I would normally have spotted quickly, especially with command syntax, and spent too long figuring out why commands did not work.

In hindsight, those were simple errors. During the exam, after so many hours of work, they became a real obstacle. That was when I realized **managing fatigue matters as much as managing time**.

I eventually completed all three standalones and earned their **60 raw points**. Together with the **20 points from AD**, I finished the technical work with **80 raw points** under the scoring system that applied to my attempt.

### Final hours and documenting evidence

Between the machines, lunch, dinner, and breaks, I finished the practical work at around **1:00 a.m.** Instead of trying more attack paths, I spent the remaining hours reviewing everything I would need for the report.

I used **Obsidian**, where I normally documented my practice, to organize screenshots, commands, and the sequence of steps I had followed on each machine. I had taken notes throughout the exam, but used that final period to complete explanations, review the exploitation paths, and check that no important evidence was missing.

My recommendation is to **document as you go** rather than waiting until the end. After many hours, it is easy to forget a command, a credential you used, or a step that explains how you reached an objective. Gaining access to the machines is only part of the work: you must also demonstrate it clearly in your report.

## The report is part of the exam

Gaining access is not enough: you must show **how** you met each objective and provide the required proof. OffSec's <a href="https://help.offsec.com/hc/en-us/articles/360046787731-OSCP-Reporting-Requirements" target="_blank" rel="noopener noreferrer">reporting requirements</a> and <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">Exam Guide</a> explain the documentation, screenshot, and submission rules. Points are awarded only for properly documented objectives.

If you are new to writing pentest reports, use OSCP A, B, and C to practice. Document some of the machines as though they were exam targets: objective, relevant enumeration, exploitation, privilege escalation, commands, and evidence. Reporting practice from other certifications can help, but you must adapt the result to OffSec's specific rules. My <a href="/en/blog/cja_reporte/" target="_blank" rel="noopener noreferrer">CJCA-style report example</a> shows one way to organize findings, although **it is not an OSCP template**.

## What would I change if I took OSCP again?

If I prepared for another attempt, I would focus on **making my methodology easier to follow and more adaptable**. I would not solve many more machines merely to increase the count; I would make these four specific changes to how I practice.

### I would add checklists to each enumeration phase

My methodology already included steps for analyzing a web application, but I did not always have a clear way to mark what I had checked and what remained. I would make a short list to track, for example, directory discovery, subdomain enumeration where relevant, identified technologies, and service versions.

I would also include simple checks that are easy to forget, such as reading `robots.txt` or looking up known vulnerabilities for a particular version. The checklist would let me stop, review what I had done, and see what was still missing without relying on my memory after hours of work.

### I would test my tools on recent Windows versions

Before the exam, I would set up a **Windows 11** virtual machine and run the tools I normally use for enumeration and privilege escalation. If one failed, I would investigate why, note the affected version, and prepare an alternative. That would let me find compatibility problems during practice, when I still had time to solve them.

### I would plan more breaks when I stopped making progress

If I spent too long repeating checks on the same roadblock without learning anything new, I would step away before continuing. When I returned, I would review which hypotheses I had ruled out, what evidence I had, and whether it made sense to switch targets. The goal would be to return with a clearer decision instead of continuing on autopilot.

### I would prepare alternatives for the techniques I use

For example, if Windows enumeration showed that my user had `SeImpersonatePrivilege`, I would not prepare only one tool from the *Potato* family to try to use it. I would practice **two or three alternatives** and learn the conditions each one requires. Having the privilege does not guarantee that every variant will work: a tool may fail because of the Windows version or another detail of the environment. With other options already tested, I could change approach without restarting my research from scratch.

I would apply the same idea to enumeration, file transfer, and exploitation. **The goal is not to collect tools**; it is to understand what each technique makes possible, how to check whether it applies, and when to change approach. Those changes would strengthen my methodology without turning preparation into a race to solve more machines.

## Final thoughts

After passing OSCP on my first attempt, what I value most is having tested the way I work. Practice machines gave me a technical foundation, but during the exam I still had to decide what to investigate, when to leave a hypothesis behind, and how to continue when a tool I relied on stopped working. That experience showed me that a solid methodology helps you ask better questions and make decisions with the information you have, even before the full path is clear.

I also learned to pay closer attention to fatigue. Early on, I could spot a command error almost immediately; many hours later, the same mistake could keep me stuck. Taking a break, returning to enumeration, or reviewing my notes was time well spent when it helped me come back with a clearer idea. Practicing different techniques mattered, but **recognizing when I needed to change approach** mattered just as much.

The exam also reminded me how much it matters to **return to the basics**. When it is so easy to ask an AI assistant to explain an error or complete a command, it is easy to neglect searching for answers yourself and reading technical documentation. **Googling error messages, checking tool documentation, and testing whether what I found applied to my situation** helped me through several roadblocks. The answer was not always in the first result: I had to understand what a parameter did, check the version I was using, and test the solution in the environment.

The lesson I will carry into future labs and assessments is this: **good preparation builds a process you can adjust when the scenario changes**. Every roadblock you analyze, alternative you test, and finding you document strengthens that process. Returning to those basic skills helped me keep moving during my first exam.
