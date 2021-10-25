## Health and Safety
Health and Safety impacts are negligible. The vulnerability under investigation can only provide access to the server and the documents stored on it. While it is possible that an attacker could pivot to obtain information relevant to this category, it is rather unlikely.

However, there are safety concerns worth discussing, but I have included them under Social and Cultural due to their relevance to that particular topic.

## Environmental
Not Applicable

## Social and Cultural
This whole project is rather tied into Wikipedia and the open source community. Part of my endeavor is to ensure that the free sharing of ideas is as open and possible as can be.

Musical communities cannot create and share musical score as easily on this software until changes have been made to make it more safe.

## Safety implications
The WikiMedia Foundation has recently removed NDA access from individuals living under the rule of certain countries wherein there is credible threat that the government of that country would force these individuals to disclose private information. It is assumed that they would do so to discover the identities of political dissidents who are spreading their ideas online, as well as the identities of individuals who consume dissenting rhetoric.

In a less specific sense, this vulnerability could also be leveraged by trolls or hackers to cause damage to whomever they are targeting (whether it be wiki users or the wiki host itself).

## Legal
Again their are privacy concerns, as I have gone over above in the section on safety implications.

Legal matters will also be impacted by computer hacking and unauthorized access laws.

## Economic
Previously there was a lack of funding to obtain a developer to work on this issue. Currently, there is funding, but no developer. Additionally, as an extension that is not part of MediaWiki core, maintenance is a rather low priority. Especially considering that the issue is not really resolvable in the MediaWiki extension, but in a piece of third-party software.

## Ethical
Testing must be done in a secure environment. It is unlikely this would be abused to cause damages, but it also would be unethical to run tests against live environments.

Creating a Proof of Concept exploitation of any vulnerability has some serious implications. On the one hand, you can be educating a defense team on how to protect against the problem. On the other, you've just given an attacker a snippet of functioning code that can be modified to take full advantage of the vulnerability. In this situation, as the vulnerability is already disclosed (including the original researcher's proof of concept), it should be fine to publish further proof of concept snippets, excepting if something new is discovered.