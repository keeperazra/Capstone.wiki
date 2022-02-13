**This page was used early in the design process, but is now heavily outdated. For current progress, see [[Home#Sprints]] or [[Implementation Documentation]]**

![](https://raw.githubusercontent.com/keeperazra/Capstone/main/Images/Score_LilyPond%20Mind%20Map%2020210912.png)
# MediaWiki extension Score

## LilyPond

### Fixing it

Attempt to identify and implement possible remediations to the vulnerabilities.

* Contact maintainers

	See security disclosure for point of contact  
	[https://www.mediawiki.org/wiki/Extension:Score/2021_security_advisory](https://www.mediawiki.org/wiki/Extension:Score/2021_security_advisory)
* Code analysis

	Strictly identify possible problems, and plan possible solutions.
	* Tools

		Need to be identified, but also shouldn't be relied upon. There is only so much a tool can do
	* Manual Review

		Proceed this step with research on common vulnerabilities and their solutions.
* Code rewrite/bug fixing

	Test and retest every change. Changes made should also not impact existing functionality except where absolutely required for security. This step must be broken down into more clear objectives following code analysis.
* Attempt to identify other problems

	Return to code analysis step after completing Code rewrite/bug fixing.

### Sandoxing/containerization

Investigate methods to sandbox/containerize the vulnerable code to mitigate the risks of utilizing it in an environment

* Firejail

	Previous recommended sandbox, no longer recommended following an escape.  
	[https://phabricator.wikimedia.org/T258763](https://phabricator.wikimedia.org/T258763)
* Shellbox

	Documentation, linked below, suggests it is not safe to run this on a container that runs anything else.  
	[https://www.mediawiki.org/wiki/Shellbox](https://www.mediawiki.org/wiki/Shellbox)
	* Kubernetes/Containerization

		Running Shellbox inside a kubernetes or other virtual container may additionally improve security.
* Pen testing/escape

	Attempt to exploit vulnerability in LilyPond. Determine access granted in target server, and attempt to escalate.
* Compare & Contrast

	Identify advantages and disadvantages of utilizing either Firejail or Shellbox.

## GhostScript

Unknown impact, may be related to some vulnerabilities

## Requirements

For install instructions see  
[https://www.mediawiki.org/wiki/Manual:Installation_guide](https://www.mediawiki.org/wiki/Manual:Installation_guide)  
[https://www.mediawiki.org/wiki/Extension:Score](https://www.mediawiki.org/wiki/Extension:Score)

### POC exploit code

Proof of Concept code for exploit may be found in security task. Contacting maintainers may be required for further details.  
[https://phabricator.wikimedia.org/T257062](https://phabricator.wikimedia.org/T257062)

### Windows

Uncertain if tested on windows, will have to install and test. Windows 11, may also be a worthy candidate.

### Linux (Debian probably)

Install MediaWiki with Extension:Score on a Linux server. Cursory research is required to determine if using a different distribution (eg Debian or Ubuntu) would have any impact.
