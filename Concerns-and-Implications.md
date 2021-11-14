## Health and Safety
Health and Safety impacts are negligible. The vulnerability under investigation can only provide access to the server and the documents stored on it. While it is possible that an attacker could pivot to obtain information relevant to this category, it is rather unlikely.

However, there are safety concerns worth discussing, but I have included them under Social and Cultural due to their relevance to that particular topic.

## Environmental
Not Applicable

## Social and Cultural
This whole project is rather tied into Wikipedia and the open source community. Part of my endeavor is to ensure that the free sharing of ideas is as open and possible as can be.

Musical communities cannot create and share musical score as easily on this software until changes have been made to make it more safe.

## Safety implications
The WikiMedia Foundation has recently removed NDA access [[1]](#1) from individuals living under the rule of certain countries wherein there is credible threat that the government of that country would force these individuals to disclose private information. It is assumed that they would do so to discover the identities of political dissidents who are spreading their ideas online, as well as the identities of individuals who consume dissenting rhetoric. This vulnerability could be a target for these groups to gain access to this information.

In a less specific sense, this vulnerability could also be leveraged by trolls or hackers to cause damage to whomever they are targeting (whether it be wiki users or the wiki host itself). As a personal anecdote, a wiki hosting site called Referata was taken offline after a hack that was done to target and harass a specific user.

Both of these matters are mitigated by proper security controls, as well the handling of the ethical concerns below. 

## Legal
Again there are privacy concerns, as I have gone over above in the section on safety implications.

Legal matters will also be impacted by computer hacking and unauthorized access laws [[4]](#4) [[5]](#5). Again, this matter is handled by proper security procedures, as well as not doing anything myself that could be construed as illegal.

## Economic
Previously there was a lack of funding to obtain a developer to work on this issue. Currently, there is funding, but no developer [[2]](#2). Additionally, as an extension that is not part of MediaWiki core, maintenance is a rather low priority. Especially considering that the issue is not really resolvable in the MediaWiki extension, but in a piece of third-party software. My work here could effectively resolve this issue by contributing a potential fix.

## Ethical
Testing must be done in a secure environment. It is unlikely this would be abused to cause damages, but it also would be unethical to run tests against live environments.

Creating a Proof of Concept exploitation of any vulnerability has some serious implications [[3]](#3). On the one hand, you can be educating a defense team on how to protect against the problem. On the other, you've just given an attacker a snippet of functioning code that can be modified to take full advantage of the vulnerability. In this situation, as the vulnerability is already disclosed (including the original researcher's proof of concept), it should be fine to publish further proof of concept snippets, excepting if something new is discovered.

## References
<a id="1">1</a>: https://meta.wikimedia.org/w/index.php?title=Confidentiality_agreement_for_nonpublic_information&oldid=21926747
> The Foundation shall not grant Foundation volunteer NDA recognition to applicant(s) for volunteer roles if the applicants live in jurisdictions that block(ed) access to Wikimedia projects AND there is reason to believe that their domicile is known to others than the individual applicant(s) and the Foundation. Exemptions may be granted in individual cases following a request for review by the Legal department. Granting such NDAs would put the applicant(s) as well as other volunteers relying on the Foundation’s platform at undue risk. All NDA-based access rights granted to users fulfilling both criteria in the proposed adjustment shall be revoked at the point of policy adjustment.

<a id="2">2</a>: https://www.mediawiki.org/wiki/Extension:Score/2021_security_advisory
> The Wikimedia Foundation is looking to fund someone to contribute upstream to LilyPond to improve safe mode. If you're interested, please contact Tim Starling.

<a id="3">3</a>: https://www.helpnetsecurity.com/2021/05/05/publishing-poc-exploits/

<a id="4">4</a>: https://www.justice.gov/sites/default/files/criminal-ccips/legacy/2015/01/14/ccmanual.pdf

<a id="5">5</a>: https://legislature.vermont.gov/statutes/fullchapter/13/087

<a id="6">6</a>: https://techbeacon.com/security/anatomy-rce-are-open-source-vendors-repeating-app-sec-mistakes