## Background
* [Issue #81](https://github.com/melt-umn/silver/issues/81)

## Progress
* [feature/ide](https://github.com/TravisCarlson/silver/tree/feature/ide) branch
* [1c7b38e](https://github.com/TravisCarlson/silver/commit/1c7b38e5e90dfe34861461107e723f7d73f1635e):  rename TerminalRecord as Terminal

## Notes
### Terminal Constructors
* Terminal constructors are in [runtime/java/src/common/Terminal.java](https://github.com/TravisCarlson/silver/blob/feature/ide/runtime/java/src/common/Terminal.java)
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
### Terminal Instantiation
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