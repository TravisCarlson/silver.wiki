This page is intended as a log for errors encountered while building or running silver.

## ableC java.lang.NoClassDefFoundError

```
$ cd ~/melt/ableC/extensions/conditional-tables
$ ./build
...
$ java -jar ableC.jar example1.xc 
Exception in thread "main" java.lang.NoClassDefFoundError: common/TerminalRecord
	at edu.umn.cs.melt.ableC.concretesyntax.gcc_exts.PP_edu_umn_cs_melt_ableC_concretesyntax_gcc_extsExpr_sv_38_0.<clinit>(PP_edu_umn_cs_melt_ableC_concretesyntax_gcc_extsExpr_sv_38_0.java:14)
	at edu.umn.cs.melt.ableC.concretesyntax.gcc_exts.Init.setupInheritedAttributes(Init.java:211)
	at edu.umn.cs.melt.ableC.concretesyntax.gcc_exts.Init.init(Init.java:32)
	at edu.umn.cs.melt.ableC.concretesyntax.debug.Init.init(Init.java:32)
	at edu.umn.cs.melt.exts.ableC.tables.tableExpr.Init.init(Init.java:34)
	at artifact.Init.init(Init.java:34)
	at artifact.Main.main(Main.java:7)
Caused by: java.lang.ClassNotFoundException: common.TerminalRecord
	at java.net.URLClassLoader$1.run(URLClassLoader.java:366)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:355)
	at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:354)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:425)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:308)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:358)
	... 7 more
```
* Commit [1c7b38e](https://github.com/melt-umn/silver/commit/1c7b38e5e90dfe34861461107e723f7d73f1635e) renamed `TerminalRecord` to `Terminal`.
* Files generated for ableC still existed under `silver/generated/src/` but were not updated by silver's `deep-rebuild` or ableC's `build`. They also were not removed by ableC or silver's `./deep-clean`.

### Solution
* To remove the old generated files, run silver's `./deep-clean -delete all` with given arguments.

## Finding attributes belonging to nonterminals
* See [this comment](https://github.com/melt-umn/silver/issues/81#issuecomment-231129030)
