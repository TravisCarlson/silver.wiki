# Background
* [Issue #81](https://github.com/melt-umn/silver/issues/81)

# Progress
* [feature/ide](https://github.com/TravisCarlson/silver/tree/feature/ide) branch
* [1c7b38e](https://github.com/TravisCarlson/silver/commit/1c7b38e5e90dfe34861461107e723f7d73f1635e):  rename TerminalRecord as Terminal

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
## Have every terminal be a subclass of Terminal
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