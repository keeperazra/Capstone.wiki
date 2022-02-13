Welcome to the Capstone wiki!

[[Abstract]]

[[Background and History]]

[[Implementation Plan]]

[[Implementation Documentation]]

# Sprints
[[Sprint 1]]

[[Sprint 2]]

[[Sprint 3]]

[[Sprint 4]]

# Project milestones
[[Project One Milestone]] - [GitHub issues milestone](https://github.com/keeperazra/Capstone/milestone/1).

[[Project Two Milestone]] - [GitHub issues milestone](https://github.com/keeperazra/Capstone/milestone/2).

# CORE Components
[[Concerns and Implications]]

# Project Ideas
[[Project Decomposition]]

## Score
MediaWiki extension [Score](https://mediawiki.org/wiki/Extension:Score) has a massive as of yet unpatched RCE (Remote Code Execution) vulnerability ([security disclosure](https://www.mediawiki.org/wiki/Extension:Score/2021_security_advisory)). This has had an impact on some communities<sup>[1]</sup> since the issue was initially hinted at last year.

[1]: <https://phabricator.miraheze.org/T5863>

There are actually (at least) two possible projects out of this itself.

### Fixing LilyPond
The primary vulnerability in this situation is caused by improper validation of input in LilyPond, the software that converts text notation into musical score. It is possible to escape safe-mode and arbitrarily execute code against the host. It may be possible for me to fix some (or all) of these exploits. However, it will require that I work with software that I am not currently familiar with. I do believe this can be done, but I also worry that I would not have the time to do a thorough job, which is why I have another option.

### ShellBox and Firejail review
Firejail is an existing containerization service that can be used to run potentially unsecure code in a secure environment. Initially it was already required for using Score, however, as can be seen in the security disclosure above, it was possible to escape from Firejail. This lead to the creation of ShellBox, which should be a more lightweight implementation of the same. This project would be to investigate the security of ShellBox (to test and verify how well it works) as well as to compare it to Firejail. See how the two software compare, and how reasonable each would be for an organization to implement.

Based on initial review, I am worried that ShellBox looks to require additional resources that may make it difficult for smaller organizations to properly support.

## Others
I don't really have other project ideas at the moment aside from the two above. However, I would like to do something with C# or other programming languages as my [previous foray](https://github.com/keeperazra/MaybeMalicious) into security related programming was quite fun.