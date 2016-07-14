# Links
* http://melt.cs.umn.edu/copper/
* http://melt.cs.umn.edu/copper/current/javadoc/
* https://github.com/melt-umn/copper
* https://github.com/melt-umn/copper/blob/develop/doc/manual/CopperUserManual.tex (run `pdflatex CopperUserManual.tex`, does the PDF exist anywhere online?)

# Example Usage
```
$ cd copper/tests/grammars
$ mkdir parsers
$ java -jar ../../jar/CopperCompiler.jar -o parsers/MathGrammarParser.java MathGrammar.x
===== FINAL REPORT =====
17 terminals, 3 nonterminals,
13 productions, and 1 disambiguation function declared,
producing 24 unique parse states
and 20 unique scanner states.
0 useless nonterminals.
20 parse table conflicts detected
   (20 shift/reduce, 0 reduce/reduce); 20 resolved.
3 lexical ambiguities detected; 3 resolved,
   2 by context, 1 by disambiguation function/group.
Parser code output to parsers/MathGrammarParser.java.
$ javac -classpath ../../jar/CopperRuntime.jar parsers/MathGrammarParser.java
$ ls parsers/
MathGrammarParser.class  MathGrammarParser$Semantics.class
MathGrammarParser.java   MathGrammarParser$Terminals.class
$ echo '5 + 2' | java -classpath ../../jar/CopperRuntime.jar:. edu.umn.cs.melt.copper.runtime.RunParser parsers.MathGrammarParser
Matched 1 space(s) at <stdin>:1.1
Matched 1 space(s) at <stdin>:1.3
Matched 1 newline(s) at <stdin>:1.5
7.0
```

