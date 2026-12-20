---
title: "Is your extensions leaking your data?"
date: 2026-12-12T00:30:03+09:00
description: "AI"
# weight: 1
tags: ["AI"]
author: "n0zk"
showToc: true
TocOpen: false
draft:  false
hidemeta: false
comments: false
disableHLJS: true # to disable highlightjs
hideSummary: false
searchHidden: true
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
UseHugoToc: true
cover:
    image: "<image path/url>" # image path/url
    alt: "<alt text>" # alt text
    caption: "<text>" # display caption under cover
    relative: false # when using page bundles set this to true
    hidden: true # only hide on current single page
---
Understanding how AI powered extensions potentially expose your data.
<!--more-->
AI is starting to be more part of our daily work or are influencing more. 

As headlines remarks many Organisatons in Enterprise scale, often try to put up blockage to stop the employees using specific models or agents based upon how they have made their governance policies.[^1] The reason all behind is different for each business. Overall setting up blocakge, may often stop or help the organisation govern how an business uses AI.  

The AI's adoption into the workload may have leaked some extend of data there may not or may be confidential.  

The fact extensions have previously been considered a risk in the various applications does not mean the risk is assiociated hasn't been eliminiated.  
The risk of having malicious browser extensions may have been eliminiated by blocking for specific extensions that were known as malicious. 

But it does not elimate the risk of extensions that underlies in the Enterprise communications platforms, as Slack or Microsoft Teams. 
The potential risk of the extentions haven't changed since, but the adaption of AI, has it only increased. 

Browser extensions may represent a form of Shadow AI, but communication platforms could pose an even greater Shadow AI risk.

It has been seen before within Microsoft Teams extenstions that the AI note taking bots can take action and without awareness be able to generate transscripts or record conversations [^2] This might be an initial starting point for an data leak of potential confidentially shared data within a meeting. 

This often doesn't leave the user of having the possibility to install their prefered AI's extensions at a browser and start to sign in to their own subscription, it leaves again to an potential data leak. 

Browsers has been now known for having malicious AI extensions, which exfiltrates the AI Chat conversatation [^3] But it doesn't leave the communication platforms such as Slack and Microsoft Teams present the same risk, which might be about time before, we'll start to see. 

-----

### Key take away   

The key take aways  

*Most of the key take aways may be relevent for environments with the Microsoft Security Suite implemented.*    

#### 1. Govern your Browser extensions.  

Browser extensions can be the important starting point of mitigating these risks, without visibility into which browser extension is installed across the environment. This leaves the users completely unmanaged for installing the prefered extension of their kind of model or agent they prefarer. 

**Key aspect to highlight:** Implementing Microsoft Defender for Cloud Apps and unsantioning specific models or agents, doesn't avoid users from accessing their preferred models or agent through browser extensions. This let's bascially users still be able to interact with unsantioned models or agents through extensions.  

The experince with as well leaving browser extensions unmanaged or unmonitored have atleast taught, it can pose significant risks because they usually have access to browser activity, sensitive business applications, authenticated user sessions or drop malware to establish better persistance.  

However one of the most recent risk is stealing entire chat histories, which can often contain propritary code, customer data, or strateic plans.  

One of way of achieving better management and control over browser extensions is establishing a process for idetifiying, monitoring and governing the browser extensions.    
A straight forward way to identify browser extensions would be to access their file path location.  

The chromioum based browsers *(Microsoft Edge, Chrome and etc.)* rely on the same path.  
`%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\Extensions`  
`%LOCALAPPDATA%\Google\Chrome\User Data\Default\Extensions`  

Besides the Firefox browser  
`LOCALAPPDATA%\Roaming\Mozilla\Firefox\Profiles`  

Monitoring & Hunting their behavior can be board. 
However the observed methodology at the chromioum based browsers has been usage of the `--load-extension [^4]

An additional way of monitoring in Microsoft based environments, will the opportunities be:

- **Microsoft Edge For Business**   

    If Microsoft Edge for Business is deployed at the environment.   

    Should the the enablement of ***Version monitoring*** and ***Extentions monitoring*** be enabled.  

    Enabling these capabilities allows telemetry to be collected, providing visibility into the extensions installed in the Edge browsers across the enviornment.  
    This enables centralized monitoring, identification and improved goverance of browser extensions across the environemnt. [^5]   

- **Microsoft Defender for Cloud Apps**

    If Defender For Cloud Apps is deployed at the environment.   
    Does the Defender for Cloud Apps provide an additional oversight of the models or agents used, but the telemetry of the Defender for Cloud Apps is based upon the network traffic telemetry that are collected from the Defender for Endpoints. [^6]   
    This can result in models or agents discovered in the environment, isn't actively used. Therefor it requires additional analysis to confirm whether the model or agent is been used.  

Both solutions have their own requirements to have them deployed.   
 
Governing the browser extensions would possible through Intune portal or Microsoft Admin Panel.    
In either of these portals will it be possible to create custom configuration or rulesets, that can be deployed across the environment. [^7]  

#### 2. Block and allow only the allowed AI models.  

It might be difficult or can be challening how to block or allow for speciifc AI models. Atleast having a risk assessment of specific models that are not allowed to use due to the compliance. Provides an guidence for what shouldn't be allowed. 

Microsoft Defender for Cloud Apps comes in handy as it allows to unsancion specific applications and specifically AI models that should be blocked. [^8]

When the providers allow for both consumer and enterprise subscriptions. The curlpit might end out being the IT Security department trying to achieve better AI Security and governance, when blocking for a model used at consumer and as enterprise. 
Were in such case will it be an good idea to start creating measurements at the network level. 




[^1]: https://sg.finance.yahoo.com/news/goldman-restricts-traders-bankers-using-063339234.html
[^2]: https://detect.fyi/hunting-ai-note-taking-bots-in-microsoft-teams-meetings-using-defender-xdr-with-kql-queries-db1fdb64ba51
[^3]: https://www.ox.security/blog/malicious-chrome-extensions-steal-chatgpt-deepseek-conversations?trk=public_post_comment-text
[^4]: https://www.zscaler.com/blogs/cybersecurity-best-practices/chromeloader
[^5]: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-extensions-monitoring#enabling-extensions-monitoring
[^6]: https://learn.microsoft.com/en-us/defender-cloud-apps/set-up-cloud-discovery
[^7]: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-extensions-monitoring
[^8]: https://learn.microsoft.com/en-us/defender-cloud-apps/governance-discovery#sanctioningunsanctioning-an-app