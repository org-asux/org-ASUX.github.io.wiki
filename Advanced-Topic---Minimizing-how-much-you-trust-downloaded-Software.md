Downloading software from internet is a security risk.

You can Minimize the Risk, by working with Info-Security team.

### What can you propose to your Info-Sec team?
- By downloading just 1 “independent” software component/library<br>
  Example: Just a focused Java-Software Package<br>
  Anti-Pattern: Downloading a large combination of Java libraries, JS code, scripts, ..
- By downloading smaller focused Java/JS components/libraries, which have following advantages<br>
  No need to constantly download updates (typical for large code-bases)<br>
  Easier to do a security review with Info-Security team
- Signed Code
  - I do my best.
  - The org.ASUX Java packages are signed, in a <b>Non-customized fully-automated</b> process.
  - <b>I strictly comply with Sonatype’s Maven</b> configuration, to achieve signed-code.
  - See full-details inside “`pom-MavenCentralRepo-TopLevelParent.xml`” under “`org.ASUX.pom`” GitHub project
    - maven-gpg-plugin
    - maven-release-plugin
    - nexus-staging-maven-plugin
    - org.nuiton’s helper-maven-plugin

### How can I use org.ASUX code in a minimal-trust way, avoiding JavaScript?
Answer: See section on “[100% Pure-Java Only](https://github.com/org-asux/org-ASUX.github.io/wiki/Advanced-Topic:-100%25-Pure-Java-only)”.
