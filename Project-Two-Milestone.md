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