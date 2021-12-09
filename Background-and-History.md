This Capstone project has four main components. Aside from MediaWiki itself (which is not a component, and we will not be discussing it in detail), there is the Score extension, which is what got this all started. Score is built upon Lilypond as a rendering software, which itself has significant components of Scheme (provided by Guile) and PostScript (provided by Ghostscript).

The existence of a vulnerability in Score was originally reported in July 2020, when the Wikimedia Foundation disabled the extension on their sites (including Wikipedia) [[1]](#1). This occurred at the same time the vulnerability had been reported, but the full public disclosure of the problem did not happen until August 2021. Therefore, [some communities](https://phabricator.miraheze.org/T5863) have been left with minimal information about the problem for an extended period of time. However, what was made clear from the beginning was the the problem exists in the Lilypond package as opposed to Score itself. Ultimately, for one reason or another, the Wikimedia Foundation decided against attempting fixes for Lilypond. Instead they decided to create a new sandboxing service called Shellbox that utilizes Kubernetes containerization. This provides multiple different advantages (a topic for some other time), along with mitigating the security risks.

Lilypond does not really have a security history. This is because it is generally meant for personal use as a tool to generate musical score. Compiling random files from the internet does not seem to be a consideration of the software at all. There are security options for a safe mode (`-dsafe`) and a "jail" using chroot. However, both of these are frequently reported as being not that safe [[2]](#2). The main considerations here are that the list of safe functions does not seem to be well maintained, there is no protection against resource exhaustion attacks (DoS), and the safety precautions are only targeted towards scheme (there is no provision in place for TeX input or PostScript input).

Guile itself (the scheme interpreter) doesn't have a significant security history that is particularly relevant to the situation. It is, after all, a programming language where it is generally understood that you should not run random code from the internet. Guile does, however, have an option for sandboxing [[3]](#3), however this does not appear to be utilized by Lilypond. It instead utilizes Guile's on-the-fly evaluation method, which provides the option to specify a module [[4]](#4). This module should serve to limit the code available to what has been included in the module. I cannot personally determine whether or not this is completely safe, though the reasons mentioned above specify why Lilypond's *implementation* of this feature is not considered safe.

Ghostscript and PostScript are the two biggest troublemakers. Ghostscript has a history of security vulnerabilities [[5]](#5), with 134 CVEs available on cve.mitre.org, including attacks that can escape safe mode [[6]](#6). There is no guarantee that there is not still ways to escape this safe mode, especially considering that Lilypond does not apply any restrictions on PostScript content. Essentially arbitrary code execution behaves as an expected feature rather than as a rare exception.

As far as I am aware, there is not likely to be other work on Lilypond security. Though there may be some work in progress that could possibly be seen from the Lilypond mailing list, to my knowledge this not the case. Instead the other work is being done by MediaWiki developers in the creation, implementation, and use of Shellbox.

## References
<a id="1">1:</a> https://www.mediawiki.org/wiki/Extension:Score/2021_security_advisory

<a id="2">2:</a> https://phabricator.wikimedia.org/T257062#6278732 &mdash; There is a full discussion in the task listed, but the linked comment is most pertinent

<a id="3">3:</a> https://www.gnu.org/software/guile/manual/html_node/Sandboxed-Evaluation.html

<a id="4">4:</a> https://www.gnu.org/software/guile/manual/html_node/Fly-Evaluation.html

<a id="5">5:</a> https://www.techtarget.com/searchsecurity/tip/More-Ghostscript-vulnerabilities-more-PostScript-problems

<a id="6">6:</a> https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=ghostscript &mdash; **All** CVEs issued in 2019 are related to attacks that escape `-dSAFER`