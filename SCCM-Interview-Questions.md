If you're looking for SCCM Interview Questions, you are at right place. There are lot of opportunities from many reputed companies in the world. According to research SCCM has a market share of about 7.6%. So, You still have opportunity to move ahead in your career in SCCM Tutorial. Mindmajix offers advanced SCCM Interview Questions 2019 that helps you in cracking your interview & acquire dream career as [SCCM 2016](https://mindmajix.com/sccm-training) Developer.

Enroll for Live Instructor-Led Online SCCM Training
Q1) Difference Between SCCM & WSUS?

SCCM Vs WSUS
SCCM	WSUS
It is an Enterprise Management sys for which encompassing	It is a patching solution so it does only one thing
It is used for pushing images of all types of OS's	It cannot be used for pushing images for OS's
It includes asset management	It does not include asset management
It pushes out's apps other than windows update	It cannot push out apps
Outside Patching SCCM includes: Operating Sys Deployment, App Installation, Config Management	It does Uses SCCM
WithIn Patching SCCM provides: Detailed reporting, 3rd party patching supporting.	It uses to manage 3rd party & create a huge amount of work
Q2) What is SCCM?

System center configuration manager (CM12 or CM07 or ConfigMgr or Configuration Manager), formerly Systems Management Server (SMS), is a systems management software product by Microsoft for managing large groups of Windows-based computer systems. Configuration Manager provides remote control, patch management, software distribution, operating system deployment, network access protection, and hardware and software inventory.

Q3) What is SMS Provider?

The SMS Provider is a WMI provider that allows both read and write access to the Networking Configuration Manager 2007 site database. The SMS Provider is used by the Configuration Manager console

The SMS Provider can be installed on the site database server computer, site server computer or another server class third computer during Configuration Manager 2007 Setup. After setup has completed, the current installed location of the SMS Provider is displayed on the site properties general tab

Q4) What is ITMU?

SMS 2003 Inventory Tool for Microsoft Updates

Q5) What is the use of WSUS (Windows Server Update Service)?

It enables administrators to deploy the latest Microsoft product updates to computers that are running the Windows operating system.

Q6) Can you assign clients to a secondary site?

No. If you have a secondary site, the client must be assigned to the primary parent of the secondary site. However, Configuration Manager knows how to manage clients at the child secondary site. If there is a distribution point at the secondary site that has the content the clients need, the clients will probably get the content from the local distribution point instead of crossing the WAN link to the primary site.

Q7) Can Configuration Manager 2007 be used to package software for distribution?

No. Configuration Manager 2007 delivers command lines to clients and can force those command lines to run with administrative rights using the Local System account. Configuration Manager 2007 command lines can be batch files, scripts, Windows Installer files with .msi extensions, executable files – any file that the operating system can run, Configuration Manager 2007 can distribute. However, Configuration Manager 2007 does not actually package any software for distribution.

Q8) Can computers show up in the Configuration Manager console before they have the Configuration Manager client installed?

Yes. If you use a discovery method, Configuration Manager can find many resources and create data discovery records (DDRs) for them, and those DDRs are stored in the database. However, you cannot use Configuration Manager features such as software distribution, software updates management, and inventory until you install the client components.

Q9) Can a site have more than one default management point?

No. You can configure more than one management points in a site, but only one of those management points can be configured as the default management point to support intranet clients in the site. If you are concerned about performance, you can configure more than one management point, configure them to be part of a Network Load Balancing (NLB) cluster, and them configure the NLB cluster as the default management point.