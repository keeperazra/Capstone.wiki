The goal of this milestone is to analyze the source code of LilyPond to determine safety features, as well as existing security vulnerabilities/concerns.

This is broken down roughly into
1. Code analysis
    1. Research implementation of existing safe mode. Determine which components are impacted by safe mode.
    2. Identify other safety features, ideally those that are independent to the specific safe mode above.
    3. Identify other possible vulnerabilities as a result of non-sanitized user input.
2. Additional research
    1. Current implications of safe mode. Specifically what vulnerabilities does it fix, what does it not fix, and how the user experience is impacted.
    2. Look into whether or not others have worked on improving safety in LilyPond. This may or may not have an impact on my future work.
    3. Identify and possibly test out automated code analysis tools to identify how useful they are in this situation.
3. Identify objectives for security patch. What needs to be fixed as well as what features need to be retained or not significantly impacted.
4. Optionally contact current maintainers for additional information and possibly resources.

See [tracking issue](https://github.com/keeperazra/Capstone/issues/7).  
[GitHub Milestone](https://github.com/keeperazra/Capstone/milestone/2).  
[GitHub Project](https://github.com/keeperazra/Capstone/projects/1) (Global).

## Discussion
The Score extension itself, as a component of MediaWiki is rather secure. There isn't really a problem with the PHP code itself. Instead this is an example of a supply chain issue. The actual rendering of the score notation is done through a third-party open-source program LilyPond. LilyPond itself is built upon Guile (for Scheme interpretation) and Ghostscript (for PostScript rendering). However, none of these three programs can I confidently say were made with security in mind. In fact, both Scheme and PostScript are or contain the elements of powerful programming languages.

Implementing safety in Scheme and PostScript is possible, but they both have their quirks. Guile provides options to evaluate code in a restricted sandbox, however LilyPond does not use this. Instead, LilyPond creates a Scheme module of "safe" methods and variables. The scheme code is then evaluated in the context of that module. In theory, this means that the executed code can only use that limited assortment of code, and therefore an attacker could only do what you let them do. In practice, this means you have to maintain a list of all functions and code that is considered safe. Depending on how some of your code is implemented, or on how well you keep that list up to date, this could mean many features of a program are not available in this limited environment that perhaps should be.

Ghostscript also provides safety in a similar fashion, by limiting the environment that is available to evaluated code. However, there is a history of this safe mode (called `-dSAFER`) is not very safe. Numerous exploits have been found to escape the attempted sandboxing, including some methods to expose system calls to gain access to anything.

Overall, my evaluation is that the technology, at two levels, was never made to be secure&mdash;to this level. Using it in a web application to process arbitrary user input is an exercise in executing untrusted code on your server. There's no nice way to do it, and Wikimedia's implementation of Shellbox is basically what I would do to feel more safe about the situation. Shellbox allows for the code to be evaluated in an actual sandboxing service that is further run in a containerization service (Wikimedia uses Kubernetes). I'm not sure if this is exactly how they do it, but this situation would also be improved if those Kubernetes instances are regenerated frequently to dislodge any potential foothold.

Short of that, it could instead be a much better option for someone to make a score rendering application that was built with security in mind from the ground up. This *may* be what I end up having to do to actually make safety improvements. Though, there is still time to evaluate the most effective manner to do this. While this determination was the original purpose of this project, the above observations have revealed challenges that were not originally accounted for. As well, time is the greatest enemy.

I have succeeded at identifying how LilyPond's safe-mode works ([#8](/keeperazra/Capstone/issues/8)), but some more details are needed if I am to work with it further (see also the uncompleted [#11](/keeperazra/Capstone/issues/11) task on identifying the implications of said safe-mode). I also still need to perform additional research regarding Scheme and PostScript safety mechanisms ([#9](/keeperazra/Capstone/issues/9)). I have declined to identify possible security vulnerabilities ([#10](/keeperazra/Capstone/issues/10)), not only out of fear of accidentally publishing a vulnerability before it is known, but also of the exhaustive nature of the question itself. For current purposes, my proceeding evaluation does contain many of the issues that relate to this task. In my research I have identified that finding other's work into this specific area ([#12](/keeperazra/Capstone/issues/12)) is difficult and unlikely to be worth the time and effort. Furthermore, tools for automated code analysis ([#13](/keeperazra/Capstone/issues/13)) is likewise a dead-end. After that, identifying security objectives ([#14](/keeperazra/Capstone/issues/14)) also remains uncompleted (see previous paragraph for my explanation). This is a problem for early in the implementation period.

## References
* [LilyPond source code](https://github.com/lilypond/lilypond)
* [Guile manual for sandboxed evaluation](https://www.gnu.org/software/guile/manual/html_node/Sandboxed-Evaluation.html)
* [Article about Ghostscript/PostScript vulnerabilities](https://www.techtarget.com/searchsecurity/tip/More-Ghostscript-vulnerabilities-more-PostScript-problems)
* [Artifex blog about hardening Ghostscript](https://artifex.com/blog/security-hardening-ghostscript). Notable in that it highlight several of the challenges of making a PostScript interpreter that is actually safe.