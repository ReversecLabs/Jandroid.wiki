# Welcome to the Jandroid Wiki

## What is Jandroid?
Jandroid started out as "Joern for Android": a tool for creating queryable code property graphs. But where Joern targets C/C++ applications, Jandroid targets Android apps. The goal was a tool to automatically identify _logic bugs_. This was primarily for pwn2own-style challenges where the ultimate aim is to gain code execution with little or no user interaction.

At present, Jandroid identifies _possible_ logic bugs, as opposed to confirmed bugs. The identified bugs will need to be manually verified, but even this is preferable to manually grepping through smali code for hundreds of apps.

_**Notes**_
* _A logic bug is a bug in code that causes unexpected behaviour rather than code crashes._
* _In the general way, pwn2own allows for starting an exploit by clicking one link within the mobile device's browser._
* _See "Chainspotting" and "The Mate Escape" on the F-Secure Labs site for details on logic bug chains that won Mobile Pwn2Own two years in a row._

## How does it work?
"Joern for Android" already exists in different forms: the tools [FlowDroid](https://github.com/secure-software-engineering/FlowDroid) and [Amandroid](http://pag.arguslab.org/argus-saf) allow for data flow analysis, while the python-based [Androguard](https://github.com/androguard/androguard) enables call graph generation for APKs. However, the output of these tools will be complex and likely difficult to wade through. For this reason, Jandroid uses Androguard to decompile APKs and create analysis objects, and then uses the Androguard APIs to filter this data down to what is really needed.

## Templates
When developing Jandroid, there was a choice between hard-coding all known logic bugs or using a more extensible approach. The second option was favoured, and the concept of _templates_ was introduced. A template is essentially a JSON file that specifies a pattern to look for with an APK. In general, a template corresponds to one (or part of one) logic bug. By testing a number of apps against multiple bug templates and linking the bugs together, we might be able to identify an exploit chain.

## Where can I get more info?
Use the following links to get more info:  
0. Start - This page. Mainly just for orienting yourself.
1. [Installation and Execution](1. Installation and Execution)
2. [Configuration](2. Configuration) - Options for configuring a run of Jandroid (parallelisation, etc).
3. [Templates](3. Templates) - How to define templates.
4. [Vis.js Graph](4. Navigating the Vis.js Graph for Android) - Using the vis.js graph for Android