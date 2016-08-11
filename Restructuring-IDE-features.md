# Background
* [Issue #81](https://github.com/melt-umn/silver/issues/81)

# Progress
* [feature/ide](https://github.com/TravisCarlson/silver/tree/feature/ide) branch
* [1c7b38e](https://github.com/TravisCarlson/silver/commit/1c7b38e5e90dfe34861461107e723f7d73f1635e):  rename TerminalRecord as Terminal
* [f9fe05a](https://github.com/TravisCarlson/silver/commit/f9fe05ae5c00a3446189d66f7ad1df0abae0bf49): generate subclasses of Terminal
* [0037268](https://github.com/TravisCarlson/silver/commit/0037268e606a05ff64796ba3c17432e66d10b9bc): remove duplicate T in class name 
* [347d85c](https://github.com/TravisCarlson/silver/commit/347d85ce52c801c2011903bc45d13083ecfa38ca): make Terminal subclasses public
* [c8b3369](https://github.com/TravisCarlson/silver/commit/c8b3369d8da7542af95ec5fbad8c8a5a91362fb0): change terminalConstructor types to be more specific
* [0e5f29b](https://github.com/TravisCarlson/silver/commit/0e5f29b0bdd6a6d0e83279e9f59648bccbfb96ff): replace remaining Terminals with subclasses
* [0c1468a](https://github.com/TravisCarlson/silver/commit/0c1468a912c4757ab80270fc1e79ea74786937c4): add abstract methods to Terminal 
* [4852d04](https://github.com/TravisCarlson/silver/commit/4852d0427231187b2c5e3daa0e59bae4f8083929): implement getLexerClasses()
* [98b4ecb](https://github.com/TravisCarlson/silver/commit/98b4ecbc6814e030cd87b537fef3036ab311f59b): build a list of tokens
* [e1f05fd](https://github.com/TravisCarlson/silver/commit/e1f05fdf4e1a92f55002063786e184a10a1819d3): rm copper parse from imp plugin
* [da1345d](https://github.com/TravisCarlson/silver/commit/da1345d94175baf71e599adbb16c6b296f7513a5): replace CopperToken/IToken with Terminal 
* [20252ef](https://github.com/TravisCarlson/silver/commit/20252ef907fb3f63b30cb0873e3ae785c12a5d4f): rm unused nxmlCopper 

# Notes
## Terminal Constructors
* [runtime/java/src/common/Terminal.java](https://github.com/TravisCarlson/silver/blob/feature/ide/runtime/java/src/common/Terminal.java)
```java
public final class Terminal {
	final public StringCatter lexeme;
	final public NLocation location;
	
	/**
	 * Construct a terminal from a Copper VirtualLocation, used during parse tree construction.
	 */
	public Terminal(final String lexeme, final VirtualLocation vl, final int index, final int endIndex){
		this.lexeme = new StringCatter(lexeme);
		final int line = vl.getLine();
		final int column = vl.getColumn();
		vl.defaultUpdate(lexeme);
		this.location = new Ploc(
				new StringCatter(vl.getFileName()),
				line,
				column,
				vl.getLine(),
				vl.getColumn(),
				index,
				endIndex);
	}
			
	/**
	 * The standard manual constructor for a terminal object.
	 */
	public Terminal(final StringCatter lexeme, final NLocation location) {
		this.lexeme = lexeme;
		this.location = location;
	}
...
```
## Terminal Instantiation
* [grammars/silver/translation/java/core/BuiltInFunctions.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/translation/java/core/BuiltInFunctions.sv)
```
aspect production terminalConstructor
top::Expr ::= 'terminal' '(' t::Type ',' es::Expr ',' el::Expr ')'
{
  top.translation = "new common.Terminal(" ++ es.translation ++ ", (core.NLocation)" ++ el.translation ++ ")";

  top.lazyTranslation = wrapThunk(top.translation, top.blockContext.lazyApplication);
}
```
* [grammars/silver/definition/concrete_syntax/ast/Syntax.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/definition/concrete_syntax/ast/Syntax.sv)
```
{--
 - A terminal, and regular expression.
 -}
abstract production syntaxTerminal
top::SyntaxDcl ::= n::String regex::Regex_R modifiers::SyntaxTerminalModifiers
{
  top.sortKey = "CCC" ++ n;
  top.cstDcls = [pair(n, top)];
  -- TODO get errors from modifiers
  top.cstErrors := if length(searchEnvTree(n, top.cstEnv)) == 1 then []
                   else ["Name conflict with terminal " ++ n];

  top.cstNormalize = [top];
  top.allIgnoreTerminals = if modifiers.ignored then [top] else [];
  top.allMarkingTerminals = if modifiers.marking then [top] else [];

  production pfx :: [String] = searchEnvTree(n, top.prefixesForTerminals);

  top.xmlCopper =
    "  <Terminal id=\"" ++ makeCopperName(n) ++ "\">\n" ++
    "    <PP>" ++ n ++ "</PP>\n" ++
    "    <Regex>" ++ regex.xmlCopper ++ "</Regex>\n" ++ 
    (if modifiers.opPrecedence.isJust || modifiers.opAssociation.isJust then
    "    <Operator>\n" ++
    "      <Class>main</Class>\n" ++
    "      <Precedence>" ++ toString(fromMaybe(0, modifiers.opPrecedence)) ++ "</Precedence>\n" ++
    "      " ++ convertAssocNXML(modifiers.opAssociation) ++ "\n" ++ -- TODO
    "    </Operator>\n"
    else "") ++
    "    <Type>common.Terminal</Type>\n" ++ 
    "    <Code><![CDATA[\n" ++ 
    "RESULT = new common.Terminal(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());\n" ++
      modifiers.acode ++
    "]]></Code>\n" ++ 
    "    <InClasses>" ++ modifiers.lexerclassesXML ++ "</InClasses>\n" ++ 
    (if null(pfx) then ""
     else "    <Prefix><TerminalRef id=\"" ++ head(pfx) ++ "\"/></Prefix>\n") ++ 
    "    <Submits>" ++ modifiers.submitsXML ++ "</Submits>\n" ++ 
    "    <Dominates>" ++ modifiers.dominatesXML ++ "</Dominates>\n" ++
    "  </Terminal>\n";

  top.unparses = ["term('" ++ n ++ "', /" ++ regex.regString ++ "/, " ++ unparseNonStrings(modifiers.unparses) ++ ")"];
}
```
* [grammars/silver/modification/impide/cstast/Syntax.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/modification/impide/cstast/Syntax.sv)
```

aspect production syntaxTerminal
top::SyntaxDcl ::= n::String regex::Regex_R modifiers::SyntaxTerminalModifiers
{
  top.termFontPairList = [
    -- First element: full qualifier name. E.g. host$silver_definition_core_Ident_t
    -- Actually, when isUnitary=true, then we don't need the host$ bit...
    -- Second element: font name. Either from terminal, otherwise from *some* lexer class.
    pair(makeCopperName(n),
      if modifiers.fontAttr == "" then modifiers.fontAttrFromClass else modifiers.fontAttr)];
  
  top.nxmlCopper =
    "  <Terminal id=\"" ++ makeCopperName(n) ++ "\">\n" ++
    "    <PP>" ++ n ++ "</PP>\n" ++
    "    <Regex>" ++ regex.xmlCopper ++ "</Regex>\n" ++ 
    (if modifiers.opPrecedence.isJust || modifiers.opAssociation.isJust then
    "    <Operator>\n" ++
    "      <Class>main</Class>\n" ++
    "      <Precedence>" ++ toString(fromMaybe(0, modifiers.opPrecedence)) ++ "</Precedence>\n" ++
    "      " ++ convertAssocNXML(modifiers.opAssociation) ++ "\n" ++ -- TODO
    "    </Operator>\n"
    else "") ++
    "    <Type>common.Terminal</Type>\n" ++ 
    "    <Code><![CDATA[\n" ++ 
    "RESULT = new common.Terminal(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());\n" ++
    -- BEGIN DIFFERENCE FROM NORMAL xmlCopper ATTRIBUTE ************************
    "  addToken(_terminal, (int)getStartRealLocation().getPos(), (int)getEndRealLocation().getPos());\n" ++
    -- END DIFFERENCE FROM NORMAL *********************************************
      modifiers.acode ++
    "]]></Code>\n" ++ 
    "    <InClasses>" ++ modifiers.lexerclassesXML ++ "</InClasses>\n" ++ 
    (if null(pfx) then ""
     else "    <Prefix><TerminalRef id=\"" ++ head(pfx) ++ "\"/></Prefix>\n") ++ 
    "    <Submits>" ++ modifiers.submitsXML ++ "</Submits>\n" ++ 
    "    <Dominates>" ++ modifiers.dominatesXML ++ "</Dominates>\n" ++
    "  </Terminal>\n";
}
```

## Terminal Generation
* [grammars/silver/translation/java/core/BuiltInFunctions.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/translation/java/core/BuiltInFunctions.sv) generates Terminal instantiation in `evalForward()` in these files:
```
generated/src/silver/modification/autocopyattr/PattributeDclAuto.java
generated/src/silver/modification/copper/PseperatedTerminalPrefix.java
generated/src/silver/modification/copper/PpushTokenStmt.java
generated/src/silver/modification/copper/PdisambiguateParserComponent.java
generated/src/silver/translation/java/core/Init.java
generated/src/silver/extension/deprecation/PemptyProductionBodySemi.java
generated/src/silver/extension/deprecation/PbuildsStmt.java
generated/src/silver/extension/functorattrib/PmakeArgs.java
generated/src/silver/extension/functorattrib/PpropagateOne.java
generated/src/silver/extension/functorattrib/PmakeAnnoArgs.java
generated/src/silver/extension/patternmatching/Init.java
generated/src/silver/extension/patternmatching/PensureDecoratedExpr.java
generated/src/silver/extension/patternmatching/PmakeLet.java
generated/src/silver/extension/patternmatching/PconvStringsToVarBinders.java
generated/src/silver/extension/patternmatching/PcaseExpr_c.java
generated/src/silver/extension/patternmatching/PallConCaseTransform.java
generated/src/silver/extension/doc/core/PdocFunctionDcl.java
generated/src/silver/extension/doc/core/PdocProductionDecl.java
generated/src/silver/extension/doc/core/PnoDocGlobalValueDclConcrete.java
generated/src/silver/extension/doc/core/PnoDocConcreteProductionDcl.java
generated/src/silver/extension/doc/core/PdocConcreteProductionDcl.java
generated/src/silver/extension/doc/core/PdocAnnotationDcl.java
generated/src/silver/extension/doc/core/PdocGlobalValueDclConcrete.java
generated/src/silver/extension/doc/core/PdocNonterminalWithDcl.java
generated/src/silver/extension/doc/core/PnoDocProductionDecl.java
generated/src/silver/extension/doc/core/PdocAttributionDcl.java
generated/src/silver/extension/doc/core/PnoDocAttributionDcl.java
generated/src/silver/extension/doc/core/PdocAspectProductionDcl.java
generated/src/silver/extension/doc/core/PnoDocAspectFunctionDcl.java
generated/src/silver/extension/doc/core/PnoDocAspectProductionDcl.java
generated/src/silver/extension/doc/core/PnoDocAnnotationDcl.java
generated/src/silver/extension/doc/core/PnoDocNonterminalWithDcl.java
generated/src/silver/extension/doc/core/PdocAspectFunctionDcl.java
generated/src/silver/extension/doc/core/PnoDocFunctionDcl.java
generated/src/silver/extension/doc/core/PdocNonterminalDcl.java
generated/src/silver/extension/doc/core/PnoDocNonterminalDcl.java
generated/src/silver/extension/treegen/PderiveArbitraryOn.java
generated/src/silver/extension/treegen/Init.java
generated/src/silver/extension/treegen/PderiveGenerateOn.java
generated/src/silver/extension/treegen/PderiveEqOn.java
generated/src/silver/extension/treegen/Ptestforagdcl.java
generated/src/silver/extension/treegen/PgenerateExprChain.java
generated/src/silver/extension/treegen/PcallGenArb.java
generated/src/silver/extension/treegen/PgenerateTestFor.java
generated/src/silver/extension/treegen/PgenerateCheckEqMRuleList.java
generated/src/silver/extension/treegen/Pfoldpattlist.java
generated/src/silver/extension/treegen/PzipCheckEqCalls.java
generated/src/silver/extension/treegen/Pfoldmrl.java
generated/src/silver/extension/templating/Init.java
generated/src/silver/extension/templating/PsingleLineTemplateExpr.java
generated/src/silver/extension/templating/PtemplateExpr.java
generated/src/silver/extension/easyterminal/PregExprEasyTerm.java
generated/src/silver/extension/easyterminal/PterminalExprReg.java
generated/src/silver/extension/easyterminal/PaspectRHSElemEasyReg.java
generated/src/silver/extension/testing/PmainTestSuite_p.java
generated/src/silver/extension/testing/PstrCnst.java
generated/src/silver/extension/testing/PequalityTest2_p.java
generated/src/silver/extension/testing/PfoldStringExprs.java
generated/src/silver/extension/testing/PattrAcc.java
generated/src/silver/extension/testing/PmakeTestSuite_p.java
generated/src/silver/extension/convenience/PproductionDclStmt.java
generated/src/silver/extension/convenience/PshortLocalDecl.java
generated/src/silver/extension/convenience/PshortProductionDecl.java
generated/src/silver/extension/convenience/PmakeOccursDclsHelp.java
generated/src/silver/extension/auto_ast/PaccessAst.java
generated/src/silver/extension/auto_ast/PautoAstDcl.java
generated/src/silver/extension/list/Init.java
generated/src/silver/extension/list/PlistType.java
generated/src/silver/extension/monad/PcondDoBodyElse.java
generated/src/silver/extension/monad/PmName.java
generated/src/silver/extension/monad/PreturnExpr.java
generated/src/silver/extension/monad/PreturnUnitExpr.java
generated/src/silver/extension/monad/PconsDoBodyStmt.java
generated/src/silver/extension/monad/PcondDoBody.java
generated/src/silver/extension/monad/PbindExpr.java
generated/src/silver/extension/monad/PletExprDoBodyStmts.java
generated/src/silver/definition/type/syntax/PbotlNone.java
generated/src/silver/definition/concrete_syntax/PconcreteProductionDcl.java
generated/src/silver/definition/regex/PconcatenateRegex.java
generated/src/silver/definition/core/PterminalFunction.java
generated/src/silver/definition/core/PaccessBounceDecorate.java
generated/src/silver/definition/core/PterminalFunctionInherited.java
generated/src/silver/definition/core/PapplicationExpr.java
generated/src/silver/definition/core/PforwardsToWith.java
generated/src/silver/definition/core/PapplicationEmpty.java
generated/src/silver/definition/core/PannotateDcl.java
generated/src/silver/definition/core/PterminalFunctionLineCol.java
generated/src/silver/definition/core/PfoldAppExprs.java
generated/src/silver/definition/core/PqName.java
generated/src/silver/definition/core/PaccessBounceUndecorate.java
generated/src/silver/definition/core/PapplicationAnno.java
generated/src/silver/definition/core/PproductionAttributeDcl.java
generated/src/silver/definition/core/Pname.java
generated/src/silver/definition/core/PproductionRHSElemType.java
generated/src/silver/definition/core/PmkFunctionInvocation.java
```

* A seemingly representative example from generated/src/silver/definition/core/PapplicationExpr.java:
```java
@Override
public common.Node evalForward(final common.DecoratedNode context) {
        return ((silver.definition.core.NExpr)new
silver.definition.core.Papplication(common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.definition.core.PapplicationExpr.i_e)),
context.childAsIsLazy(silver.definition.core.PapplicationExpr.i__G_2),
common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.definition.core.PapplicationExpr.i_es)),
new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context)
{ return new common.Terminal((new common.StringCatter(",")), (core.NLocation)((core.NLocation)new core.Ploc((new
common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1),
Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, new common.Thunk<Object>
context) { public final Object doEval(final common.DecoratedNode context) { return
((silver.definition.core.NAnnoAppExprs)new silver.definition.core.PemptyAnnoAppExprs(((core.NLocation)
(common.Terminal)context.childAsIs(silver.definition.core.PapplicationExpr.i__G_0)).location))); } },
context.childAsIsLazy(silver.definition.core.PapplicationExpr.i__G_0), new common.Thunk<Object>(context) { public
final Object doEval(final common.DecoratedNode context) { return ((core.NLocation)
(silver.definition.core.NExpr)context.undecorate()).getAnno_core_location()); } }));
}
```

* [grammars/silver/definition/concrete_syntax/ast/Syntax.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/definition/concrete_syntax/ast/Syntax.sv) generates Terminal instantiation in `runSemanticAction_*()` in these files:
```
generated/src/silver/composed/Default/Parser_silver_composed_Default_svParse.copper
generated/src/silver/composed/Default/Parser_silver_composed_Default_svParse.java
generated/src/silver/composed/Default/Parser_silver_composed_Default_sviParse.java
generated/src/silver/composed/Default/Parser_silver_composed_Default_sviParse.copper
generated/src/silver/definition/concrete_syntax/ast/PsyntaxTerminal.java
```

* Representative lines from the *Parse.copper and *Parse.java files are below. PsyntaxTerminal.java instantiates the Terminal in an unreadable 7500-character-long line.
```
  <Terminal id="silver_definition_concrete_syntax_Association_kwd">
    <PP>silver:definition:concrete_syntax:Association_kwd</PP>
    <Regex><Concatenation><CharacterSet><SingleCharacter char="a"/></CharacterSet><CharacterSet><SingleCharacter char="s"/></CharacterSet><CharacterSet><SingleCharacter char="s"/></CharacterSet><CharacterSet><SingleCharacter char="o"/></CharacterSet><CharacterSet><SingleCharacter char="c"/></CharacterSet><CharacterSet><SingleCharacter char="i"/></CharacterSet><CharacterSet><SingleCharacter char="a"/></CharacterSet><CharacterSet><SingleCharacter char="t"/></CharacterSet><CharacterSet><SingleCharacter char="i"/></CharacterSet><CharacterSet><SingleCharacter char="o"/></CharacterSet><CharacterSet><SingleCharacter char="n"/></CharacterSet></Concatenation></Regex>
    <Type>common.Terminal</Type>
    <Code><![CDATA[
RESULT = new common.Terminal(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());
]]></Code>
    <InClasses><TerminalClassRef id="silver_definition_core_KEYWORD" grammar="host" /></InClasses>
    <Submits></Submits>
    <Dominates></Dominates>
  </Terminal>
```

```java
public common.Terminal runSemanticAction_1(final String lexeme)
throws edu.umn.cs.melt.copper.runtime.logging.CopperParserException
{
    common.Terminal RESULT = null;
         
    RESULT = new common.Terminal(lexeme,virtualLocation (int)getStartRealLocation().getPos(),int)getEndRealLocation().getPos());

    return RESULT;
}
```

* After running ./make-ide, [grammars/silver/modification/impide/cstast/Syntax.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/modification/impide/cstast/Syntax.sv) generates Terminal instantiation in the following files in addition to a single unreadable 7500-character-long line in generated/src/silver/modification/impide/cstast/Init.java. The generated code is similar to the *Parse.copper and *Parse.java code above with the addition of an `addToken()` line.
```
generated/ide/silver.composed.idetest/plugin/resource/grammars/silver/modification/impide/cstast/Syntax.sv
generated/ide/silver.composed.idetest/plugin/src/silver/composed/idetest/copper/parser/Parser_silver_composed_Default_svParse.copper
generated/ide/silver.composed.idetest/plugin/src/silver/composed/idetest/copper/parser/Parser_silver_composed_Default_svParse.java
generated/ide/silver.composed.idetest/plugin/target/classes/silver/composed/idetest/copper/parser/Parser_silver_composed_Default_svParse.copper
```
```
  <Terminal id="silver_definition_concrete_syntax_Association_kwd">
    <PP>silver:definition:concrete_syntax:Association_kwd</PP>
    <Regex><Concatenation><CharacterSet><SingleCharacter char="a"/></CharacterSet><CharacterSet><SingleCharacter char="s"/></CharacterSet><CharacterSet><SingleCharacter char="s"/></CharacterSet><CharacterSet><SingleCharacter char="o"/></CharacterSet><CharacterSet><SingleCharacter char="c"/></CharacterSet><CharacterSet><SingleCharacter char="i"/></CharacterSet><CharacterSet><SingleCharacter char="a"/></CharacterSet><CharacterSet><SingleCharacter char="t"/></CharacterSet><CharacterSet><SingleCharacter char="i"/></CharacterSet><CharacterSet><SingleCharacter char="o"/></CharacterSet><CharacterSet><SingleCharacter char="n"/></CharacterSet></Concatenation></Regex>
    <Type>common.Terminal</Type>
    <Code><![CDATA[
RESULT = new  common.Terminal(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());
  addToken(_terminal, (int)getStartRealLocation().getPos(), (int)getEndRealLocation().getPos());
]]></Code>
    <InClasses><TerminalClassRef id="silver_definition_core_KEYWORD" grammar="host" /></InClasses>
    <Submits></Submits>
    <Dominates></Dominates>
  </Terminal>
```

```java
public common.Terminal runSemanticAction_1(final String lexeme)
throws edu.umn.cs.melt.copper.runtime.logging.CopperParserException
{
    common.Terminal RESULT = null;
            
    RESULT = new  common.Terminal(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());
    addToken(_terminal, (int)getStartRealLocation().getPos(), (int)getEndRealLocation().getPos());

    return RESULT;
}
```
## Have every terminal be a subclass of Terminal (first attempt)
* Start with something like this change to [grammars/silver/definition/concrete_syntax/ast/Syntax.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/definition/concrete_syntax/ast/Syntax.sv) which generates the generated/src/silver/composed/Default/Parser_silver_composed_Default_svParse.java further below.
* Trim the name from Tsilver_definition_concrete_syntax_Association_kwd to TAssociation_kwd?
* Where to generate the TAssocation_kwd class as described in [this comment](https://github.com/melt-umn/silver/issues/81#issuecomment-228157722)?

```diff
diff --git a/grammars/silver/definition/concrete_syntax/ast/Syntax.sv b/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
index 7d5e6ac..714f7c9 100644
--- a/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
+++ b/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
@@ -119,8 +119,11 @@ top::SyntaxDcl ::= n::String regex::Regex_R modifiers::SyntaxTerminalModifiers
 
   production pfx :: [String] = searchEnvTree(n, top.prefixesForTerminals);
 
+  local attribute copperName::String;
+  copperName = makeCopperName(n);
+
   top.xmlCopper =
-    "  <Terminal id=\"" ++ makeCopperName(n) ++ "\">\n" ++
+    "  <Terminal id=\"" ++ copperName ++ "\">\n" ++
     "    <PP>" ++ n ++ "</PP>\n" ++
     "    <Regex>" ++ regex.xmlCopper ++ "</Regex>\n" ++ 
     (if modifiers.opPrecedence.isJust || modifiers.opAssociation.isJust then
@@ -130,9 +133,9 @@ top::SyntaxDcl ::= n::String regex::Regex_R modifiers::SyntaxTerminalModifiers
     "      " ++ convertAssocNXML(modifiers.opAssociation) ++ "\n" ++ -- TODO
     "    </Operator>\n"
     else "") ++
-    "    <Type>common.Terminal</Type>\n" ++ 
+    "    <Type>common.T" ++ copperName ++ "</Type>\n" ++ 
     "    <Code><![CDATA[\n" ++ 
-    "RESULT = new common.Terminal(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());\n" ++
+    "RESULT = new common.T" ++ copperName ++ "(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());\n" ++
       modifiers.acode ++
     "]]></Code>\n" ++ 
     "    <InClasses>" ++ modifiers.lexerclassesXML ++ "</InClasses>\n" ++ 
```

```java
public common.Tsilver_definition_concrete_syntax_Association_kwd runSemanticAction_1(final String lexeme)
throws edu.umn.cs.melt.copper.runtime.logging.CopperParserException
{
    common.Tsilver_definition_concrete_syntax_Association_kwd RESULT = null;
            
    RESULT = new common.Tsilver_definition_concrete_syntax_Association_kwd(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());

    return RESULT;     
}
```

* How to do something similar in [grammars/silver/translation/java/core/BuiltInFunctions.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/translation/java/core/BuiltInFunctions.sv)?
* Something like this? Is t.pp the terminal name? See the new generated/src/silver/extension/patternmatching/Init.java after this change.
```diff
diff --git a/grammars/silver/translation/java/core/BuiltInFunctions.sv b/grammars/silver/translation/java/core/BuiltInFunctions.sv
index 05c0cd1..b6a4bec 100644
--- a/grammars/silver/translation/java/core/BuiltInFunctions.sv
+++ b/grammars/silver/translation/java/core/BuiltInFunctions.sv
@@ -58,7 +58,7 @@ top::Expr ::= 'new' '(' e::Expr ')'
 aspect production terminalConstructor
 top::Expr ::= 'terminal' '(' t::Type ',' es::Expr ',' el::Expr ')'
 {
-  top.translation = "new common.Terminal(" ++ es.translation ++ ", (core.NLocation)" ++ el.translation ++ ")";
+  top.translation = "new common.T" ++ t.pp ++ "(" ++ es.translation ++ ", (core.NLocation)" ++ el.translation ++ ")";
 
   top.lazyTranslation = wrapThunk(top.translation, top.blockContext.lazyApplication);
 }
```

```java
@Override
public common.Node evalForward(final common.DecoratedNode context) {
        return ((silver.definition.core.NExpr)new silver.definition.core.Papplication(common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.definition.core
.PapplicationExpr.i_e)), context.childAsIsLazy(silver.definition.core.PapplicationExpr.i__G_2),
common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.definition.core.PapplicationExpr.i_es)), new
common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new
common.Tsilver:definition:core:Comma_t((new common.StringCatter(",")), (core.NLocation)((core.NLocation)new
core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1),
Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, new
common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return
((silver.definition.core.NAnnoAppExprs)new silver.definition.core.PemptyAnnoAppExprs(((core.NLocation
((common.Terminal)context.childAsIs(silver.definition.core.PapplicationExpr.i__G_0)).location))); } },
context.childAsIsLazy(silver.definition.core.PapplicationExpr.i__G_0), new common.Thunk<Object>(context) { public
final Object doEval(final common.DecoratedNode context) { return ((core.NLocation
((silver.definition.core.NExpr)context.undecorate()).getAnno_core_location()); } }));
}
```

* Ted: "[That's more of a step 3 thing.](https://github.com/melt-umn/silver/issues/81#issuecomment-229725562)"
* Come back to this later ...

## Generate subclasses of Terminal
* [f9fe05a](https://github.com/TravisCarlson/silver/commit/f9fe05ae5c00a3446189d66f7ad1df0abae0bf49): generate subclasses of Terminal
* [0037268](https://github.com/TravisCarlson/silver/commit/0037268e606a05ff64796ba3c17432e66d10b9bc): remove duplicate T in class name
* [347d85c](https://github.com/TravisCarlson/silver/commit/347d85ce52c801c2011903bc45d13083ecfa38ca): make Terminal subclasses public 
```diff
diff --git a/grammars/silver/translation/java/core/TerminalDcl.sv b/grammars/silver/translation/java/core/TerminalDcl.sv
new file mode 100644
index 0000000..be8a99d
--- /dev/null
+++ b/grammars/silver/translation/java/core/TerminalDcl.sv
@@ -0,0 +1,32 @@
+grammar silver:translation:java:core;
+
+imports silver:definition:concrete_syntax;
+
+aspect production terminalDclDefault
+top::AGDcl ::= t::TerminalKeywordModifier id::Name r::RegExpr
+tm::TerminalModifiers
+{
+  local className :: String = "T" ++ id.name;
+
+
+  top.genFiles := [pair(className ++ ".java",
+s"""
+package ${makeName(top.grammarName)};
+
+import edu.umn.cs.melt.copper.runtime.engines.semantics.VirtualLocation;
+import core.NLocation;
+
+public class ${className} extends common.Terminal {
+  public ${className}(final String lexeme, final VirtualLocation vl, final int index, final int endIndex) {
+    super(lexeme, vl, index, endIndex);
+  }
+
+  public ${className}(final common.StringCatter lexeme, final NLocation location) {
+    super(lexeme, location);
+  }
+}
+
+""")];
+
+}
+
diff --git a/runtime/java/src/common/Terminal.java b/runtime/java/src/common/Terminal.java
index a85ee7b..d55cfdd 100644
--- a/runtime/java/src/common/Terminal.java
+++ b/runtime/java/src/common/Terminal.java
@@ -10,7 +10,7 @@ import core.Alocation;
  *
  * @author tedinski
  */
-public final class Terminal {
+public class Terminal {
        final public StringCatter lexeme;
        final public NLocation location;
```
* This generates the following files:
```
generated/src/silver/translation/java/core/Init.java
generated/src/silver/extension/patternmatching/TOpt_Vbar_t.java
generated/src/silver/extension/patternmatching/TCase_kwd.java
generated/src/silver/extension/patternmatching/TArrow_kwd.java
generated/src/silver/extension/patternmatching/TOf_kwd.java
generated/src/silver/extension/patternmatching/TVbar_kwd.java
generated/src/silver/extension/treegen/TDerive_t.java
generated/src/silver/extension/treegen/TEq_t.java
generated/src/silver/extension/treegen/TArbitrary_t.java
generated/src/silver/extension/treegen/TTestFor_T.java
generated/src/silver/extension/deprecation/TBuild_kwd.java
generated/src/silver/extension/deprecation/TFunction_tkwd.java
generated/src/silver/extension/deprecation/TIdTick_t.java
generated/src/silver/extension/deprecation/TProduction_tkwd.java
generated/src/silver/extension/deprecation/TIdTickTick_t.java
generated/src/silver/extension/deprecation/TDeprecated_kwd.java
generated/src/silver/extension/templating/TSLPPTemplate_kwd.java
generated/src/silver/extension/templating/syntax/TQuoteWater.java
generated/src/silver/extension/templating/syntax/TOpenEscape.java
generated/src/silver/extension/templating/syntax/TLiteralTab.java
generated/src/silver/extension/templating/syntax/TLiteralNewline.java
generated/src/silver/extension/templating/syntax/TSingleLineQuoteWater.java
generated/src/silver/extension/templating/syntax/TLiteralBackslash.java
generated/src/silver/extension/templating/syntax/TLiteralQuote.java
generated/src/silver/extension/templating/syntax/TTripleQuote.java
generated/src/silver/extension/templating/syntax/TDoubleDollar.java
generated/src/silver/extension/templating/TPPTemplate_kwd.java
generated/src/silver/extension/templating/TSLTemplate_kwd.java
generated/src/silver/extension/templating/TTemplate_kwd.java
generated/src/silver/extension/list/TRSqr_t.java
generated/src/silver/extension/list/TLSqr_t.java
generated/src/silver/extension/convenience/TProductions_kwd.java
generated/src/silver/extension/convenience/TChildren_kwd.java
generated/src/silver/extension/convenience/TProdVBar.java
generated/src/silver/extension/easyterminal/TTerminal_t.java
generated/src/silver/extension/doc/core/TCommentOpenSquare_t.java
generated/src/silver/extension/doc/core/TCommentText_t.java
generated/src/silver/extension/doc/core/TConfigHeader_t.java
generated/src/silver/extension/doc/core/TConfigOpen_t.java
generated/src/silver/extension/doc/core/TConfigNoDoc_t.java
generated/src/silver/extension/doc/core/TCommentLink_t.java
generated/src/silver/extension/doc/core/TNoDclComment_t.java
generated/src/silver/extension/doc/core/TClose_t.java
generated/src/silver/extension/doc/core/TCommentCloseSquare_t.java
generated/src/silver/extension/doc/core/TCommentId_t.java
generated/src/silver/extension/doc/core/TCommentOpen_t.java
generated/src/silver/extension/doc/core/TConfigValue_t.java
generated/src/silver/extension/doc/core/TConfigSplitFiles_t.java
generated/src/silver/extension/testing/TEqualityTest_t.java
generated/src/silver/extension/testing/TMakeTestSuite_t.java
generated/src/silver/extension/testing/TWrongCode_kwd.java
generated/src/silver/extension/testing/TMainTestSuite_t.java
generated/src/silver/extension/testing/TWrongFlowCode_kwd.java
generated/src/silver/extension/monad/TDo_kwd.java
generated/src/silver/extension/monad/TNoElse_t.java
generated/src/silver/extension/monad/TLArrow_t.java
generated/src/silver/extension/monad/TSequence_t.java
generated/src/silver/extension/monad/TBind_kwd.java
generated/src/silver/extension/functorattrib/TPropagate_kwd.java
generated/src/silver/extension/functorattrib/TFunctor_kwd.java
generated/src/silver/modification/copper/TLexer_kwd.java
generated/src/silver/modification/copper/TLayout_kwd.java
generated/src/silver/modification/copper/TClass_kwd.java
generated/src/silver/modification/copper/TPrint_kwd.java
generated/src/silver/modification/copper/TParser_kwd.java
generated/src/silver/modification/copper/TDisambiguation_kwd.java
generated/src/silver/modification/copper/env_parser/TParseAttrTerm.java
generated/src/silver/modification/copper/env_parser/TLexerClassTerm.java
generated/src/silver/modification/copper/env_parser/TPrefixSeperatorTerm.java
generated/src/silver/modification/copper/TAction_kwd.java
generated/src/silver/modification/copper/TOver_t.java
generated/src/silver/modification/copper/TPrefix_t.java
generated/src/silver/modification/copper/TPrefer_t.java
generated/src/silver/modification/copper/TSeparator_kwd.java
generated/src/silver/modification/copper/TDominates_t.java
generated/src/silver/modification/copper/TPluck_kwd.java
generated/src/silver/modification/copper/TPushToken_kwd.java
generated/src/silver/modification/copper/TClasses_kwd.java
generated/src/silver/modification/copper/TSubmits_t.java
generated/src/silver/modification/ffi/TFFI_kwd.java
generated/src/silver/modification/ffi/env_parser/TFTTerm.java
generated/src/silver/modification/typedecl/env_parser/TTypeTerm.java
generated/src/silver/modification/typedecl/TType_t.java
generated/src/silver/modification/defaultattr/TDefault_kwd.java
generated/src/silver/modification/collection/TContains_t.java
generated/src/silver/modification/collection/env_parser/TInhColTerm.java
generated/src/silver/modification/collection/env_parser/TPlusPlusLst.java
generated/src/silver/modification/collection/env_parser/TLocColTerm.java
generated/src/silver/modification/collection/env_parser/TBOrTerm.java
generated/src/silver/modification/collection/env_parser/TPlusPlusStr.java
generated/src/silver/modification/collection/env_parser/TSynColTerm.java
generated/src/silver/modification/collection/env_parser/TPAndTerm.java
generated/src/silver/modification/collection/TBaseContains_t.java
generated/src/silver/modification/autocopyattr/env_parser/TAutoCopyTerm.java
generated/src/silver/modification/autocopyattr/TAutoCopy_kwd.java
generated/src/silver/modification/impide/TImpIde_PropType_path_t.java
generated/src/silver/modification/impide/TImpIde_t.java
generated/src/silver/modification/impide/TImpIde_Wizard_NewFile.java
generated/src/silver/modification/impide/TImpIde_PropType_url_t.java
generated/src/silver/modification/impide/TImpIde_ProdInfo_Version_t.java
generated/src/silver/modification/impide/TImpIde_OptFunc_Folder.java
generated/src/silver/modification/impide/TImpIde_OptFunc_PostBuilder.java
generated/src/silver/modification/impide/TBold_kwd.java
generated/src/silver/modification/impide/TColor_kwd.java
generated/src/silver/modification/impide/TImpIde_PropOption_Display_t.java
generated/src/silver/modification/impide/TImpIde_PropType_integer_t.java
generated/src/silver/modification/impide/TImpIde_ProdInfo_Name_t.java
generated/src/silver/modification/impide/TImpIde_Wizard_StubGen.java
generated/src/silver/modification/impide/env_parser/TFontTerm.java
generated/src/silver/modification/impide/TImpIde_OptFunc_Exporter.java
generated/src/silver/modification/impide/TImpIde_OptFunc_Builder.java
generated/src/silver/modification/impide/TFont_kwd.java
generated/src/silver/modification/impide/TImpIde_PropOption_Required_t.java
generated/src/silver/modification/impide/TImpIde_Wizard.java
generated/src/silver/modification/impide/TImpIde_PropOption_Default_t.java
generated/src/silver/modification/impide/TItalic_kwd.java
generated/src/silver/modification/impide/TImpIde_OptFunc_Property.java
generated/src/silver/modification/impide/TImpIde_IdeResource.java
generated/src/silver/modification/impide/TImpIde_PropType_string_t.java
generated/src/silver/modification/impide/TImpFont_t.java
generated/src/silver/modification/let_fix/TEnd_kwd.java
generated/src/silver/modification/let_fix/TIn_kwd.java
generated/src/silver/modification/let_fix/TLet_kwd.java
generated/src/silver/modification/primitivepattern/TMatch_kwd.java
generated/src/silver/modification/copper_mda/TCopperMDA.java
generated/src/silver/modification/lambda_fn/TArrow_t.java
generated/src/silver/modification/lambda_fn/TLambda_kwd.java
generated/src/silver/definition/regex/TKleene_t.java
generated/src/silver/definition/regex/TPlus_t.java
generated/src/silver/definition/regex/TRegexLBrack_t.java
generated/src/silver/definition/regex/TRegexWildcard_t.java
generated/src/silver/definition/regex/TOptional_t.java
generated/src/silver/definition/regex/TRegexNot_t.java
generated/src/silver/definition/regex/TRegexLParen_t.java
generated/src/silver/definition/regex/TRegexRBrack_t.java
generated/src/silver/definition/regex/TEscapedChar_t.java
generated/src/silver/definition/regex/TChoice_t.java
generated/src/silver/definition/regex/TRange_t.java
generated/src/silver/definition/regex/TRegexChar_t.java
generated/src/silver/definition/regex/TRegexRParen_t.java
generated/src/silver/definition/env/env_parser/TAllDepsTerm.java
generated/src/silver/definition/env/env_parser/TIntegerTerm.java
generated/src/silver/definition/env/env_parser/TComma_t.java
generated/src/silver/definition/env/env_parser/TCondBuildTerm.java
generated/src/silver/definition/env/env_parser/TExportedGrammarsTerm.java
generated/src/silver/definition/env/env_parser/TModuleNamesTerm.java
generated/src/silver/definition/env/env_parser/TLB_t.java
generated/src/silver/definition/env/env_parser/TId_t.java
generated/src/silver/definition/env/env_parser/TFloatTerm.java
generated/src/silver/definition/env/env_parser/TDefsTerm.java
generated/src/silver/definition/env/env_parser/TAnno_t.java
generated/src/silver/definition/env/env_parser/TEscapedStringTerm.java
generated/src/silver/definition/env/env_parser/TTerminalTerm.java
generated/src/silver/definition/env/env_parser/TDefaultTerm.java
generated/src/silver/definition/env/env_parser/TSemi.java
generated/src/silver/definition/env/env_parser/TDeclaredNameTerm.java
generated/src/silver/definition/env/env_parser/TRB_t.java
generated/src/silver/definition/env/env_parser/TOptionalGrammarsTerm.java
generated/src/silver/definition/env/env_parser/TT_t.java
generated/src/silver/definition/env/env_parser/TEq.java
generated/src/silver/definition/env/env_parser/TFunctionTerm.java
generated/src/silver/definition/env/env_parser/TGrammarSourceTerm.java
generated/src/silver/definition/env/env_parser/TSignatureElementTerm.java
generated/src/silver/definition/env/env_parser/TWS.java
generated/src/silver/definition/env/env_parser/TSynthesizedTerm.java
generated/src/silver/definition/env/env_parser/TITyVar.java
generated/src/silver/definition/env/env_parser/TProductionTerm.java
generated/src/silver/definition/env/env_parser/TIOTerm.java
generated/src/silver/definition/env/env_parser/TGlobTerm.java
generated/src/silver/definition/env/env_parser/TAnnoAt_t.java
generated/src/silver/definition/env/env_parser/TStringTerm.java
generated/src/silver/definition/env/env_parser/TBooleanTerm.java
generated/src/silver/definition/env/env_parser/TLParent_t.java
generated/src/silver/definition/env/env_parser/TProdAttrTerm.java
generated/src/silver/definition/env/env_parser/TNonterminalTerm.java
generated/src/silver/definition/env/env_parser/TRegExprDelim.java
generated/src/silver/definition/env/env_parser/TRParent_t.java
generated/src/silver/definition/env/env_parser/TGrammarTimeTerm.java
generated/src/silver/definition/env/env_parser/TForwardTerm.java
generated/src/silver/definition/env/env_parser/TLocalTerm.java
generated/src/silver/definition/env/env_parser/TInheritedTerm.java
generated/src/silver/definition/env/env_parser/TOccursTerm.java
generated/src/silver/definition/env/env_parser/TDecoratedTerm.java
generated/src/silver/definition/env/env_parser/TF_t.java
generated/src/silver/definition/env/env_parser/TSigturnstile.java
generated/src/silver/definition/env/env_parser/TNum_t.java
generated/src/silver/definition/env/env_parser/TSignatureTerm.java
generated/src/silver/definition/type/syntax/TString_tkwd.java
generated/src/silver/definition/type/syntax/TInteger_tkwd.java
generated/src/silver/definition/type/syntax/TFloat_tkwd.java
generated/src/silver/definition/type/syntax/TBoolean_tkwd.java
generated/src/silver/definition/type/syntax/TDecorated_tkwd.java
generated/src/silver/definition/core/TGlobal_kwd.java
generated/src/silver/definition/core/TPlus_t.java
generated/src/silver/definition/core/TTerminal_kwd.java
generated/src/silver/definition/core/TIdLower_t.java
generated/src/silver/definition/core/TComma_t.java
generated/src/silver/definition/core/TWith_kwd.java
generated/src/silver/definition/core/TClosed_kwd.java
generated/src/silver/definition/core/TInherited_kwd.java
generated/src/silver/definition/core/TConcrete_kwd.java
generated/src/silver/definition/core/TElse_kwd.java
generated/src/silver/definition/core/TAnd_t.java
generated/src/silver/definition/core/TFloat_t.java
generated/src/silver/definition/core/TToInt_kwd.java
generated/src/silver/definition/core/TMultiply_t.java
generated/src/silver/definition/core/TAspect_kwd.java
generated/src/silver/definition/core/TDecorate_kwd.java
generated/src/silver/definition/core/TThen_kwd.java
generated/src/silver/definition/core/TDivide_t.java
generated/src/silver/definition/core/TForward_kwd.java
generated/src/silver/definition/core/TCCEQ_t.java
generated/src/silver/definition/core/TAbstract_kwd.java
generated/src/silver/definition/core/TSemi_t.java
generated/src/silver/definition/core/TGTEQ_t.java
generated/src/silver/definition/core/TForwards_kwd.java
generated/src/silver/definition/core/TAttribute_kwd.java
generated/src/silver/definition/core/TReturn_kwd.java
generated/src/silver/definition/core/TLocal_kwd.java
generated/src/silver/definition/core/TTo_kwd.java
generated/src/silver/definition/core/THiding_kwd.java
generated/src/silver/definition/core/TTrue_kwd.java
generated/src/silver/definition/core/TGT_t.java
generated/src/silver/definition/core/TDot_t.java
generated/src/silver/definition/core/TRParen_t.java
generated/src/silver/definition/core/TLCurly_t.java
generated/src/silver/definition/core/TImport_kwd.java
generated/src/silver/definition/core/TToString_kwd.java
generated/src/silver/definition/core/TNot_t.java
generated/src/silver/definition/core/TMinus_t.java
generated/src/silver/definition/core/TAs_kwd.java
generated/src/silver/definition/core/TString_t.java
generated/src/silver/definition/core/TIdUpper_t.java
generated/src/silver/definition/core/TComments.java
generated/src/silver/definition/core/TAnnotation_kwd.java
generated/src/silver/definition/core/TColonColon_t.java
generated/src/silver/definition/core/TOccurs_kwd.java
generated/src/silver/definition/core/TImports_kwd.java
generated/src/silver/definition/core/TFalse_kwd.java
generated/src/silver/definition/core/TOr_t.java
generated/src/silver/definition/core/TUnderScore_t.java
generated/src/silver/definition/core/TExports_kwd.java
generated/src/silver/definition/core/TInt_t.java
generated/src/silver/definition/core/TIf_kwd.java
generated/src/silver/definition/core/TModulus_t.java
generated/src/silver/definition/core/TOn_kwd.java
generated/src/silver/definition/core/TNonTerminal_kwd.java
generated/src/silver/definition/core/TLTEQ_t.java
generated/src/silver/definition/core/TRCurly_t.java
generated/src/silver/definition/core/TLT_t.java
generated/src/silver/definition/core/TForwarding_kwd.java
generated/src/silver/definition/core/TLength_kwd.java
generated/src/silver/definition/core/TWhiteSpace.java
generated/src/silver/definition/core/TProduction_kwd.java
generated/src/silver/definition/core/TLParen_t.java
generated/src/silver/definition/core/TColon_t.java
generated/src/silver/definition/core/TSynthesized_kwd.java
generated/src/silver/definition/core/TGrammar_kwd.java
generated/src/silver/definition/core/TOptional_kwd.java
generated/src/silver/definition/core/TEQEQ_t.java
generated/src/silver/definition/core/TNEQ_t.java
generated/src/silver/definition/core/TEqual_t.java
generated/src/silver/definition/core/TPlusPlus_t.java
generated/src/silver/definition/core/TOnly_kwd.java
generated/src/silver/definition/core/TFunction_kwd.java
generated/src/silver/definition/core/TNew_kwd.java
generated/src/silver/definition/core/TBlockComments.java
generated/src/silver/definition/core/TToFloat_kwd.java
generated/src/silver/definition/flow/env_parser/TAnonVTerm.java
generated/src/silver/definition/flow/env_parser/TNtRefDefTerm.java
generated/src/silver/definition/flow/env_parser/TLhsSynVTerm.java
generated/src/silver/definition/flow/env_parser/TExtraTerm.java
generated/src/silver/definition/flow/env_parser/TFlowTerm.java
generated/src/silver/definition/flow/env_parser/TAnonEqVTerm.java
generated/src/silver/definition/flow/env_parser/TFwdInhTerm.java
generated/src/silver/definition/flow/env_parser/TAnonTerm.java
generated/src/silver/definition/flow/env_parser/TNonHostSynTerm.java
generated/src/silver/definition/flow/env_parser/TRhsVTerm.java
generated/src/silver/definition/flow/env_parser/TAnonInhTerm.java
generated/src/silver/definition/flow/env_parser/TLocalEqVTerm.java
generated/src/silver/definition/flow/env_parser/TLhsInhVTerm.java
generated/src/silver/definition/flow/env_parser/TLocalVTerm.java
generated/src/silver/definition/flow/env_parser/TImplicitFwdAffectsTerm.java
generated/src/silver/definition/flow/env_parser/TDefTerm.java
generated/src/silver/definition/flow/env_parser/TLocalTerm.java
generated/src/silver/definition/flow/env_parser/TLocalInhTerm.java
generated/src/silver/definition/concrete_syntax/TMarking_kwd.java
generated/src/silver/definition/concrete_syntax/TAssociation_kwd.java
generated/src/silver/definition/concrete_syntax/TRight_kwd.java
generated/src/silver/definition/concrete_syntax/TOperator_kwd.java
generated/src/silver/definition/concrete_syntax/TIgnore_kwd.java
generated/src/silver/definition/concrete_syntax/TPrecedence_kwd.java
generated/src/silver/definition/concrete_syntax/TLeft_kwd.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TClassesTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TSyntaxTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TAssocTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TDomTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TSubTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TParserTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TParAttr.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TPrecTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TParsersTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TIgnoreTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TAcodeTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TDisTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TLClassTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TLayoutTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TMarkingTerm.java
generated/src/silver/definition/concrete_syntax/ast/env_parser/TOperTerm.java
```

* `generated/src/silver/definition/concrete_syntax/ast/env_parser/TOperTerm.java`:
```java
package silver.definition.concrete_syntax.ast.env_parser;

import edu.umn.cs.melt.copper.runtime.engines.semantics.VirtualLocation;
import core.NLocation;
import core.Ploc;
import core.Alocation;

class TOperTerm extends common.Terminal {
  public TOperTerm(final String lexeme, final VirtualLocation vl, final int index, final int endIndex) {
    super(lexeme, vl, index, endIndex);
  }
}
```

## Change the types to be more specific
* Replace common.Terminal with the new subterminal in [grammars/silver/translation/java/core/BuiltInFunctions.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/translation/java/core/BuiltInFunctions.sv)
* How do we know the subterminal name, including the package?
* We have access to `Type` in [grammars/silver/definition/type/syntax/Type.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/definition/type/syntax/Type. Maybe use `t.pp` / `t.grammarName`?
```nonterminal Type      with config, location, grammarName, errors, env, pp, typerep, lexicalTypeVariables;```

* Something like this?
```diff
diff --git a/grammars/silver/translation/java/core/BuiltInFunctions.sv b/grammars/silver/translation/java/core/BuiltInFunctions.sv
index 05c0cd1..1deecab 100644
--- a/grammars/silver/translation/java/core/BuiltInFunctions.sv
+++ b/grammars/silver/translation/java/core/BuiltInFunctions.sv
@@ -58,7 +58,7 @@ top::Expr ::= 'new' '(' e::Expr ')'
 aspect production terminalConstructor
 top::Expr ::= 'terminal' '(' t::Type ',' es::Expr ',' el::Expr ')'
 {
-  top.translation = "new common.Terminal(" ++ es.translation ++ ", (core.NLocation)" ++ el.translation ++ ")";
+  top.translation = "new " ++ makeTerminalName(t.pp) ++ "(" ++ es.translation ++ ", (core.NLocation)" ++ el.translation ++ ")";
 
   top.lazyTranslation = wrapThunk(top.translation, top.blockContext.lazyApplication);
 }
diff --git a/grammars/silver/translation/java/core/Project.sv b/grammars/silver/translation/java/core/Project.sv
index 5960260..bc6c824 100644
--- a/grammars/silver/translation/java/core/Project.sv
+++ b/grammars/silver/translation/java/core/Project.sv
@@ -40,6 +40,12 @@ String ::= s::String
   return substituteLast(".", ".A", makeName(s));
 }
 
+function makeTerminalName
+String ::= s::String
+{
+  return substituteLast(".", ".T", makeName(s));
+}
+
 function makeParserName
 String ::= s::String
 {
```

* But `t.pp` doesn't always include the grammar name (as when it is set to "EqualityTest_t" or "Int_t") and `t.grammarName` doesn't seem to be the subterminal's grammar name.
```
    [javac] /project/melt4/People/travis/silver/generated/src/silver/extension/treegen/PgenerateTestFor.java:122: error: cannot find symbol
    [javac] 		return (silver.definition.core.NAGDcl)(((silver.definition.core.NAGDcl)core.Pfoldr.invoke(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return silver.definition.core.PappendAGDcl.factory.invokeNamedPartial(null, new int[]{0}, new Object[]{common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l))}); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NAGDcl)new silver.definition.core.PemptyAGDcl(common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((common.ConsCell)core.Pcons.invoke(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NAGDcl)new silver.definition.core.PfunctionDcl(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TFunction_kwd((new common.StringCatter("function")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NName)silver.definition.core.Pname.invoke(context.localAsIsLazy(silver.extension.treegen.Init.generatedName__ON__silver_extension_treegen_generateTestFor), common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, common.Thunk.transformUndecorate(context.localDecoratedLazy(silver.extension.treegen.Init.sig__ON__silver_extension_treegen_generateTestFor)), common.Thunk.transformUndecorate(context.localDecoratedLazy(silver.extension.treegen.Init.body__ON__silver_extension_treegen_generateTestFor)), common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((common.ConsCell)core.Pcons.invoke(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NAGDcl)new silver.extension.testing.PequalityTest2_p(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new EqualityTest_t((new common.StringCatter("equalityTest")), (core.NLocation)context.childDecorated(silver.extension.treegen.PgenerateTestFor.i_l).undecorate()); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TLParen_t((new common.StringCatter("(")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NExpr)silver.definition.core.PmkStrFunctionInvocation.invoke(common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)), (new common.StringCatter("repeatTestTimes")), new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((common.ConsCell)core.Pcons.invoke(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NExpr)new silver.definition.core.PbaseExpr(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NQName)silver.definition.core.PqName.invoke(common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)), context.localAsIsLazy(silver.extension.treegen.Init.generatedName__ON__silver_extension_treegen_generateTestFor))); } }, common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((common.ConsCell)core.Pcons.invoke(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NExpr)new silver.definition.core.PintConst(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new Int_t((new common.StringCatter("10")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((common.ConsCell)core.Pnil.invoke()); } })); } })); } })); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TComma_t((new common.StringCatter(",")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.core.NExpr)new silver.definition.core.PtrueConst(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TTrue_kwd((new common.StringCatter("true")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TComma_t((new common.StringCatter(",")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((silver.definition.type.syntax.NType)new silver.definition.type.syntax.PbooleanType(new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.type.syntax.TBoolean_tkwd((new common.StringCatter("Boolean")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TComma_t((new common.StringCatter(",")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_testSuite)), new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TRParen_t((new common.StringCatter(")")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return new silver.definition.core.TSemi_t((new common.StringCatter(";")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1)))); } }, common.Thunk.transformUndecorate(context.childDecoratedLazy(silver.extension.treegen.PgenerateTestFor.i_l)))); } }, new common.Thunk<Object>(context) { public final Object doEval(final common.DecoratedNode context) { return ((common.ConsCell)core.Pnil.invoke()); } })); } })); } })));
    [javac]
 	                                                                           ^
    [javac]   symbol: class Int_t
```

* From the error message above you can see that `t.pp` correctly expanded to `silver:definition:core:Function_kwd` but unexpectedly expanded to `Int_t` rather than `silver:definition:core:Int_t`.

```
...
return new silver.definition.core.TFunction_kwd((new common.StringCatter("function")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1))));
...
return new Int_t((new common.StringCatter("10")), (core.NLocation)((core.NLocation)new core.Ploc((new common.StringCatter("??")), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1), Integer.valueOf((int)-1))));
```

* Replace common.Terminal with the new subterminal in [grammars/silver/translation/java/type/TypeExp.sv](https://github.com/TravisCarlson/silver/blob/feature/ide/grammars/silver/translation/java/type/TypeExp.sv)
```diff
diff --git a/grammars/silver/translation/java/type/TypeExp.sv b/grammars/silver/translation/java/type/TypeExp.sv
index a4cd982..1a8f289 100644
--- a/grammars/silver/translation/java/type/TypeExp.sv
+++ b/grammars/silver/translation/java/type/TypeExp.sv
@@ -1,7 +1,7 @@
 grammar silver:translation:java:type;
 
 import silver:definition:type;
-import silver:translation:java:core only makeNTClassName;
+import silver:translation:java:core only makeNTClassName, makeTerminalName;
 
 -- The Java type corresponding to the Silver Type
 synthesized attribute transType :: String;
@@ -66,8 +66,8 @@ top::TypeExp ::= fn::String params::[TypeExp]
 aspect production terminalTypeExp
 top::TypeExp ::= fn::String
 {
-  top.transType = "common.Terminal";
-  top.transClassType = "common.Terminal";
+  top.transType = makeTerminalName(fn);
+  top.transClassType = makeTerminalName(fn);
 }
```

* Casting problems, will need to look more closely later.
```
(silver.definition.core.PnameIdLower in PnameIdLower.java:35): common.Terminal cannot be cast to silver.definition.core.TIdLower_t
```

* Ted: [`t.typerep.typeName`](https://github.com/melt-umn/silver/issues/81#issuecomment-230911102)

* [c8b3369](https://github.com/TravisCarlson/silver/commit/c8b3369d8da7542af95ec5fbad8c8a5a91362fb0): change terminalConstructor types to be more specific
```diff
diff --git a/grammars/silver/translation/java/core/BuiltInFunctions.sv b/grammars/silver/translation/java/core/BuiltInFunctions.sv
index 05c0cd1..f1409a0 100644
--- a/grammars/silver/translation/java/core/BuiltInFunctions.sv
+++ b/grammars/silver/translation/java/core/BuiltInFunctions.sv
@@ -58,7 +58,7 @@ top::Expr ::= 'new' '(' e::Expr ')'
 aspect production terminalConstructor
 top::Expr ::= 'terminal' '(' t::Type ',' es::Expr ',' el::Expr ')'
 {
-  top.translation = "new common.Terminal(" ++ es.translation ++ ", (core.NLocation)" ++ el.translation ++ ")";
+  top.translation = "new " ++ makeTerminalName(t.typerep.typeName) ++ "(" ++ es.translation ++ ", (core.NLocation)" ++ el.translation ++ ")";
 
   top.lazyTranslation = wrapThunk(top.translation, top.blockContext.lazyApplication);
 }
diff --git a/grammars/silver/translation/java/core/Project.sv b/grammars/silver/translation/java/core/Project.sv
index 5960260..bc6c824 100644
--- a/grammars/silver/translation/java/core/Project.sv
+++ b/grammars/silver/translation/java/core/Project.sv
@@ -40,6 +40,12 @@ String ::= s::String
   return substituteLast(".", ".A", makeName(s));
 }
 
+function makeTerminalName
+String ::= s::String
+{
+  return substituteLast(".", ".T", makeName(s));
+}
+
 function makeParserName
 String ::= s::String
 {
```

* [0e5f29b](https://github.com/TravisCarlson/silver/commit/0e5f29b0bdd6a6d0e83279e9f59648bccbfb96ff): replace remaining Terminals with subclasses 

```diff
diff --git a/grammars/silver/definition/concrete_syntax/ast/Syntax.sv b/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
index 7d5e6ac..f1ba3a3 100644
--- a/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
+++ b/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
@@ -1,5 +1,7 @@
 grammar silver:definition:concrete_syntax:ast;
 
+imports silver:translation:java:core only makeTerminalName;
+
 -- For looking syntax elements up by name.
 synthesized attribute cstDcls :: [Pair<String Decorated SyntaxDcl>];
 autocopy attribute cstEnv :: EnvTree<Decorated SyntaxDcl>;
@@ -130,9 +132,9 @@ top::SyntaxDcl ::= n::String regex::Regex_R modifiers::SyntaxTerminalModifiers
     "      " ++ convertAssocNXML(modifiers.opAssociation) ++ "\n" ++ -- TODO
     "    </Operator>\n"
     else "") ++
-    "    <Type>common.Terminal</Type>\n" ++ 
+    "    <Type>" ++ makeTerminalName(n) ++ "</Type>\n" ++
     "    <Code><![CDATA[\n" ++ 
-    "RESULT = new common.Terminal(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());\n" ++
+    "RESULT = new " ++ makeTerminalName(n) ++ "(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());\n" ++
       modifiers.acode ++
     "]]></Code>\n" ++ 
     "    <InClasses>" ++ modifiers.lexerclassesXML ++ "</InClasses>\n" ++ 
diff --git a/grammars/silver/translation/java/type/TypeExp.sv b/grammars/silver/translation/java/type/TypeExp.sv
index a4cd982..1a8f289 100644
--- a/grammars/silver/translation/java/type/TypeExp.sv
+++ b/grammars/silver/translation/java/type/TypeExp.sv
@@ -1,7 +1,7 @@
 grammar silver:translation:java:type;
 
 import silver:definition:type;
-import silver:translation:java:core only makeNTClassName;
+import silver:translation:java:core only makeNTClassName, makeTerminalName;
 
 -- The Java type corresponding to the Silver Type
 synthesized attribute transType :: String;
@@ -66,8 +66,8 @@ top::TypeExp ::= fn::String params::[TypeExp]
 aspect production terminalTypeExp
 top::TypeExp ::= fn::String
 {
-  top.transType = "common.Terminal";
-  top.transClassType = "common.Terminal";
+  top.transType = makeTerminalName(fn);
+  top.transClassType = makeTerminalName(fn);
 }
 
 aspect production decoratedTypeExp
```

## Add new methods to get the name and lexer classes
* [0c1468a](https://github.com/TravisCarlson/silver/commit/0c1468a912c4757ab80270fc1e79ea74786937c4): add abstract methods to Terminal 
* [4852d04](https://github.com/TravisCarlson/silver/commit/4852d0427231187b2c5e3daa0e59bae4f8083929): implement getLexerClasses()

## Modify the normal parsers to also build a list of tokens.
* To build a list of tokens, add a call to `addToken()` in `grammars/silver/definition/concrete_syntax/ast/Syntax.sv`.

```diff
--- a/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
+++ b/grammars/silver/definition/concrete_syntax/ast/Syntax.sv
@@ -135,6 +135,7 @@ top::SyntaxDcl ::= n::String regex::Regex_R modifiers::SyntaxTerminalModifiers
     "    <Type>" ++ makeTerminalName(n) ++ "</Type>\n" ++
     "    <Code><![CDATA[\n" ++ 
     "RESULT = new " ++ makeTerminalName(n) ++ "(lexeme,virtualLocation,(int)getStartRealLocation().getPos(),(int)getEndRealLocation().getPos());\n" ++
+    "  addToken(_terminal, (int)getStartRealLocation().getPos(), (int)getEndRealLocation().getPos());\n" ++
       modifiers.acode ++
     "]]></Code>\n" ++ 
     "    <InClasses>" ++ modifiers.lexerclassesXML ++ "</InClasses>\n" ++ 
```

* Define `addToken()` in `grammars/silver/definition/concrete_syntax/ast/CstAst.sv`. The `getParseTreeCode()` function will be similar (identical?) to the one in `grammars/silver/modification/impide/cstast/CstAst.sv`.

* Call `getParseTreeCode()` within a `<ClassAuxiliaryCode>` tag in `top.xmlCopper`. What `tokenClassifierClass` string will be passed in? The `impide` code uses `top.jPkgName` and `top.jParserName` attributes. Will these need to be added?

* Add `reset()` within `<ParserInitCode>` and various imports to `<Preamble>`.

```diff
--- a/grammars/silver/definition/concrete_syntax/ast/CstAst.sv
+++ b/grammars/silver/definition/concrete_syntax/ast/CstAst.sv
@@ -4,7 +4,7 @@ imports silver:definition:regex;
 imports silver:definition:type;
 imports silver:definition:env;
 
-imports silver:translation:java:core only makeIdName, makeClassName, makeNTClassName;
+imports silver:translation:java:core only makeName, makeIdName, makeClassName, makeNTClassName;
 imports silver:translation:java:type only transType;
 
 {--
@@ -61,6 +61,12 @@ s"""    <StartLayout>${univLayout}</StartLayout>
 --"    <ClassName>SingleParser</ClassName>\n" ++
 -- This stuff gets dumped onto the outer class:
 --"    <ClassAuxiliaryCode><Code><![CDATA[  ]]></Code></ClassAuxiliaryCode>\n" ++
+
+-- FIXME: wrong argument to getParseTreeCode()
+s"""    <ClassAuxiliaryCode><Code><![CDATA[
+          ${getParseTreeCode(makeName(parsername) ++ "_TokenClassifier")}
+        ]]></Code></ClassAuxiliaryCode>
+""" ++
 -- If not otherwise specified. We always specify.
 --"    <DefaultProductionCode><Code><![CDATA[  ]]></Code></DefaultProductionCode>\n" ++
 -- If not otherwise specified. We should do this, maybe...
@@ -73,6 +79,25 @@ s"""    <StartLayout>${univLayout}</StartLayout>
 --"    <Preamble><Code><![CDATA[  ]]></Code></Preamble>\n" ++
 -- This stuff gets dumped onto the semantic action container class:
 --"    <SemanticActionAuxiliaryCode><Code><![CDATA[  ]]></Code></SemanticActionAuxiliaryCode>\n" ++
+
+s"""    <ParserInitCode>
+      <Code><![CDATA[
+        reset();
+      ]]></Code>
+    </ParserInitCode>
+    <Preamble>
+<Code><![CDATA[
+import java.util.ArrayList;
+import java.util.Iterator;
+import java.util.List;
+import java.util.HashMap;
+import java.util.Map;
+import edu.umn.cs.melt.copper.runtime.engines.single.scanner.SingleDFAMatchData;
+import edu.umn.cs.melt.copper.*;
+]]></Code>
+    </Preamble>
+""" ++
+
 s"""  </Parser>
 
   <Grammar id="${s2.containingGrammar}">
@@ -108,3 +133,36 @@ String ::= str::String
   return makeIdName(str);
 }
 
+function getParseTreeCode
+String ::= tokenClassifierClass::String
+{
+return
+s"""protected List<CopperToken> tokenList = null;
+
+  private void addToken(SingleDFAMatchData _terminal, int start, int end){
+    if(start == end) return;
+    CopperToken t = new CopperToken(getKind(_terminal), start, end);
+    tokenList.add(t);
+  }
+
+
+  /**
+   * Called at start of parsing
+  */
+  public void reset(){
+      tokenList = new ArrayList<CopperToken>();
+  }
+
+  public List<CopperToken> getTokens() {
+    return tokenList; // The way we reset this iterator when parsing again is to create a new list, so this is defacto immutable
+  }
+
+  protected int getKind(SingleDFAMatchData scanResult){
+    String term = getSymbolNames()[scanResult.firstTerm];
+    return ${tokenClassifierClass}.getKind(term);
+  }
+""";
+}
```

## Modify the normal parser to build a list of tokens
* [98b4ecb](https://github.com/TravisCarlson/silver/commit/98b4ecbc6814e030cd87b537fef3036ab311f59b): build a list of tokens

## Remove the duplicate parser
* [e1f05fd](https://github.com/TravisCarlson/silver/commit/e1f05fdf4e1a92f55002063786e184a10a1819d3): rm copper parse from imp plugin
* [da1345d](https://github.com/TravisCarlson/silver/commit/da1345d94175baf71e599adbb16c6b296f7513a5): replace CopperToken/IToken with Terminal 
* [20252ef](https://github.com/TravisCarlson/silver/commit/20252ef907fb3f63b30cb0873e3ae785c12a5d4f): rm unused nxmlCopper 