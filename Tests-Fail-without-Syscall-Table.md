If you are building auditd on an unsupported CPU architecture, it will fail to build in the unit test section. Commit
https://github.com/linux-audit/audit-userspace/commit/7ec7033c5d05d2d0ebe8be805ca408e9293934a3 was added to output an error message that the architecture is not supported instead of some cryptic error message. If the arch is not supported, nothing good can come from building. I considered adding --bypass-native-tests to configure and allowing the test to pass. But, there are repercussions in doing that:

Bypassing the test would accept a build with functional gaps throughout the package. These problems already exist; skipping the test would let them through validation.

1.  Ordinary syscall rules cannot be installed. Named syscalls require a table, but individual numeric -S rules also require architecture detection. Supplying an unsupported numeric arch value does not escape the architecture validation. See rule construction (lib/libaudit.c:1030).

2.  Modern filesystem permission rules are affected. Architecture-qualified path/dir rules using perm=rwx a need userspace to select the corresponding syscalls. Without that table, userspace cannot construct the masks. Legacy watches provide no lasting fallback given their planned removal. See permission expansion (lib/libaudit.c:1576).

3.  Configured monitoring coverage is lost. Consequently, existing rule sets can fail to load, leaving some or all of the requested monitoring absent. Collecting other events does not provide the coverage those rules were intended to establish.

4.  Interpretation can give the wrong syscall name. An unrecognized record architecture currently allows print_syscall() to fall back to the reader’s native architecture. Reading unsupported-architecture logs on a supported machine can therefore produce a plausible but incorrect name. Merely preserving numbers on the unsupported host would not fix this. See the fallback (auparse/interpret.c:1043).

5.  Syscall argument interpretation is lost. Decoding a0–a3 into flags, modes, signals, directory descriptors, and other meanings often depends on the syscall name. Numeric syscall output alone cannot preserve those interpretations. See argument decoding (auparse/interpret.c:2791).

6.  Normalization loses meaning without necessarily reporting failure. The normalizer classifies operations using syscall names. Without them, it can return generic actions such as triggered-unknown-audit-rule while still reporting successful normalization. Consumers cannot assume success means complete interpretation. See the generic fallback (auparse/normalize.c:980).

7.  CSV and normalized text need more than numeric substitution. CSV contains normalized action and object fields; its current schema has no dedicated architecture or syscall columns. Replacing a name with a number somewhere would not preserve the missing information or restore the classification. See CSV output (src/ausearch-report.c:435).

8.  Name-based searches and expressions change behavior. Syscall-name searches cannot resolve the unsupported ABI. Interpreted expressions comparing against names can silently stop matching; inequality expressions can instead start matching. That affects applications using these expressions for selection or detection. See interpreted comparisons (auparse/expression.c:1180).

9.  Reports have incomplete fallback paths. Syscall lookup is used beyond the dedicated syscall report. There is also a concrete defect: the unknown-architecture lookup can return ? without filling the caller’s buffer, while an interpreted syscall-summary caller ignores that return and uses the buffer. Furthermore, numeric summaries need architecture alongside syscall number to avoid combining different operations across ABIs. See lookup (src/ausearch-lookup.c:75) and summary aggregation (src/aureport-scan.c:484).

10.  Daemon enrichment propagates the limitations. Auditd defaults to enriched logging and uses auparse interpretation when enriching fields. Incomplete or incorrect interpretations can therefore enter stored and forwarded logs before ausearch runs. An ausearch warning would address only one consumer.

11.  Plugins and library consumers inherit the problems. Consumers of interpreted or normalized fields—including the syslog and IDS plugins—can receive degraded results. Python bindings and external applications share those APIs. A warning printed at the end of a command provides no useful capability indication to a long-running plugin.

12.  Collection still encounters syscall-bearing events. Failing to install syscall rules does not eliminate every need for syscall interpretation. SECCOMP records contain architecture and syscall fields; AVC events can have accompanying syscall records; imported logs can contain either. Native lookup through ausyscall is also unavailable.

13.  Passing the remaining tests would overstate validation. Skipping the failing test removes its rule-parser regression coverage on that architecture. It also does nothing to establish cross-build correctness. Unsupported architecture, omitted tables, architecture-detection failure, and an unknown syscall number remain different conditions requiring different handling.

Raw collection of some event types remains possible, but that capability does not establish correct behavior across the shipped tools and libraries. Keeping the native test failure, with a clear unsupported-architecture diagnostic, makes the limitation explicit to whoever is building.

Correcting all the behavior to ignore these problems looks substantial, too. The safest thing to do is reject the build.