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

# How it works
## RunParser
* [RunParser.java](https://github.com/melt-umn/copper/blob/develop/src/edu/umn/cs/melt/copper/runtime/RunParser.java)
* Copper User Manual - Section 5.4:

> The Copper parser runtime includes a runnable class edu.umn.cs.melt.copper.runtime.
RunParser that will call into a Copper parser’s parse method from the command line. If
the parser class being run specifies a method runPostParseCode(Object) , it will then
call that method on the returned parse object.

```java
className = Class.forName(args[0]);
...
CopperParser<?,?> engine = (CopperParser<?,?>) className.newInstance();
Object parseTree = engine.parse(reader,filename);
try
{
	Method postParseCode = className.getMethod("runPostParseCode",Object.class);
	postParseCode.invoke(engine,parseTree);
}
```

## Generated parser-class.java
* `MathGrammar.x` defines optional `runPostParseCode()`
```
%aux{
    public void runPostParseCode(Object root)
    {
        System.out.println(root);
    }
%aux}
```

* generated file `parsers/MathGrammarParser.java` contains `parse()` (see [CopperParser javadoc](http://melt.cs.umn.edu/copper/current/javadoc/edu/umn/cs/melt/copper/runtime/engines/CopperParser.html)) and implements abstract methods in [SingleDFAEngine](https://github.com/melt-umn/copper/blob/develop/src/edu/umn/cs/melt/copper/runtime/engines/single/SingleDFAEngine.java), perhaps the most interesting being `runSemanticAction()` and `transition()`

```java
public class MathGrammarParser extends edu.umn.cs.melt.copper.runtime.engines.single.SingleDFAEngine<Float,edu.umn.cs.melt.copper.runtime.logging.CopperParserException>
{
...
    public Float parse(java.io.Reader input,String inputName)
    throws java.io.IOException,edu.umn.cs.melt.copper.runtime.logging.CopperParserException
    {
    this.charBuffer = edu.umn.cs.melt.copper.runtime.io.ScannerBuffer.instantiate(input);
    setupEngine();
    startEngine(edu.umn.cs.melt.copper.runtime.io.InputPosition.initialPos(inputName));
    Float parseTree = (Float) runEngine();
    return parseTree;
    }

    public void runPostParseCode(Object root)
    {
        System.out.println(root);
    }
...
    public int transition(int state,char ch)
    {
         return delta[state][cmap[ch]];
    }
...
        public java.lang.Object runSemanticAction(edu.umn.cs.melt.copper.runtime.io.InputPosition _pos,java.lang.Object[] _children,int _prod)
        throws java.io.IOException,edu.umn.cs.melt.copper.runtime.logging.CopperParserException
        {
            this._pos = _pos;
            this._children = _children;
            this._prod = _prod;
            this._specialAttributes = new edu.umn.cs.melt.copper.runtime.engines.semantics.SpecialParserAttributes(virtualLocation);
            java.lang.Object RESULT = null;
            switch(_prod)
            {
            case 21:
                RESULT = runSemanticAction_21();
                break;
            case 22:
                RESULT = runSemanticAction_22();
                break;
...
            case 31:
                RESULT = runSemanticAction_31();
                break;
            case 32:
                RESULT = runSemanticAction_32();
                break;
            default:
        runDefaultProdAction();
                 break;
            }
            return RESULT;
        }
        public java.lang.Object runSemanticAction(edu.umn.cs.melt.copper.runtime.io.InputPosition _pos,edu.umn.cs.melt.copper.runtime.engines.single.scanner.SingleDFAMatchData _terminal)
        throws java.io.IOException,edu.umn.cs.melt.copper.runtime.logging.CopperParserException
        {
            this._pos = _pos;
            this._terminal = _terminal;
            this._specialAttributes = new edu.umn.cs.melt.copper.runtime.engines.semantics.SpecialParserAttributes(virtualLocation);
            String lexeme = _terminal.lexeme;
            java.lang.Object RESULT = null;
            switch(_terminal.firstTerm)
            {
            case 1:
                RESULT = runSemanticAction_1(lexeme);
                break;
            case 2:
                RESULT = runSemanticAction_2(lexeme);
                break;
            case 8:
                RESULT = runSemanticAction_8(lexeme);
                break;
            case 9:
                RESULT = runSemanticAction_9(lexeme);
                break;
            case 14:
                RESULT = runSemanticAction_14(lexeme);
                break;
            case 15:
                RESULT = runSemanticAction_15(lexeme);
                break;
            default:
        runDefaultTermAction();
                 break;
            }
            return RESULT;
        }
        public Float runSemanticAction_21()
        throws edu.umn.cs.melt.copper.runtime.logging.CopperParserException
        {
            Float left = (Float) _children[0];
            Float right = (Float) _children[2];
            Float RESULT = null;
             RESULT = left + right; 
            return RESULT;
        }
        public Float runSemanticAction_22()
        throws edu.umn.cs.melt.copper.runtime.logging.CopperParserException
        {
            Float left = (Float) _children[0];
            Float right = (Float) _children[2];
            Float RESULT = null;
             RESULT = left - right; 
            return RESULT;
        }
...
```

# SingleDFAEngine
* abstract class [SingleDFAEngine](https://github.com/melt-umn/copper/blob/develop/src/edu/umn/cs/melt/copper/runtime/engines/single/SingleDFAEngine.java) implements `runEngine()` which is called by the generated parse subclass in `parse()`