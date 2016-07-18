# self-compile

* creates artifact: `build/silver.composed.Default.jar`

```bash
#!/bin/bash

set -e

mkdir -p build
cd build

# These can be fun sometimes:
# -XX:+PrintCompilation
# -verbose:gc -XX:+PrintGCTimeStamps -XX:+PrintGCDetails -XX:-PrintGC
if [ -z "$SVJVM_FLAGS" ]; then
  SVJVM_FLAGS="-Xmx1800M -Xss6M"
fi

time java $SVJVM_FLAGS -jar ../jars/RunSilver.jar --relative-jar $@ silver:composed:Default
ant

echo -e "\a"
```

## RunSilver.jar

* creates artifacts: `build/build.xml` and many .java files under `generated/src/{lib,silver,core}/`

```
$ cd build
$ time java -Xmx1800M -Xss6M -jar ../jars/RunSilver.jar --relative-jar silver:composed:Default
Compiling Grammar: silver:composed:Default
	[/project/melt4/People/travis/silver/grammars/silver/composed/Default/Main.sv]
Compiling Grammar: silver:translation:java
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/Project.sv]
Compiling Grammar: silver:driver
	[/project/melt4/People/travis/silver/grammars/silver/driver/CompileGrammar.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/CompileFiles.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/BuildProcess.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/GrammarAction.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/CompileInterface.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/CompileGrammars.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/Command.sv]
Compiling Grammar: silver:analysis:warnings:defs
	[/project/melt4/People/travis/silver/grammars/silver/analysis/warnings/defs/Syn.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/warnings/defs/Occurs.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/warnings/defs/Inh.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/warnings/defs/Fwd.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/warnings/defs/EqDef.sv]
Compiling Grammar: silver:analysis:warnings:exporting
	[/project/melt4/People/travis/silver/grammars/silver/analysis/warnings/exporting/Graph.sv]
Compiling Grammar: silver:host
	[/project/melt4/People/travis/silver/grammars/silver/host/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/host/Project.sv]
Compiling Grammar: silver:extension:convenience
	[/project/melt4/People/travis/silver/grammars/silver/extension/convenience/Lists.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/convenience/Children.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/convenience/Convenience.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/convenience/ShortLocalProdAttrDeclDef.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/convenience/Productions.sv]
Compiling Grammar: silver:extension:list
	[/project/melt4/People/travis/silver/grammars/silver/extension/list/List.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/list/TypeExp.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/list/Project.sv]
Compiling Grammar: silver:extension:easyterminal
	[/project/melt4/People/travis/silver/grammars/silver/extension/easyterminal/TerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/easyterminal/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/easyterminal/Env.sv]
Compiling Grammar: silver:extension:deprecation
	[/project/melt4/People/travis/silver/grammars/silver/extension/deprecation/BuildWith.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/deprecation/ProductionSemi.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/deprecation/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/deprecation/TypeExpr.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/deprecation/Deprecation.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/deprecation/NameTicks.sv]
Compiling Grammar: silver:extension:testing
	[/project/melt4/People/travis/silver/grammars/silver/extension/testing/MainTestSuite.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/testing/WrongCode.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/testing/Helper.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/testing/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/testing/EqualityTest.sv]
Compiling Grammar: silver:extension:auto_ast
	[/project/melt4/People/travis/silver/grammars/silver/extension/auto_ast/AutoAst.sv]
Compiling Grammar: silver:extension:templating
	[/project/melt4/People/travis/silver/grammars/silver/extension/templating/StringTemplating.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/templating/DocConfig.sv]
Compiling Grammar: silver:extension:patternmatching
	[/project/melt4/People/travis/silver/grammars/silver/extension/patternmatching/PatternTypes.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/patternmatching/Case.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/patternmatching/DocConfig.sv]
Compiling Grammar: silver:extension:treegen
	[/project/melt4/People/travis/silver/grammars/silver/extension/treegen/Arbitrary.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/treegen/TypeExp.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/treegen/TestFor.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/treegen/Eq.sv]
Compiling Grammar: silver:extension:doc
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/Project.sv]
Compiling Grammar: silver:extension:functorattrib
	[/project/melt4/People/travis/silver/grammars/silver/extension/functorattrib/ProductionBody.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/functorattrib/Terminals.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/functorattrib/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/functorattrib/Project.sv]
Compiling Grammar: silver:extension:monad
	[/project/melt4/People/travis/silver/grammars/silver/extension/monad/AbstractSyntax.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/monad/Terminals.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/monad/Name.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/monad/Project.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/monad/ConcreteSyntax.sv]
Compiling Grammar: silver:modification:let_fix
	[/project/melt4/People/travis/silver/grammars/silver/modification/let_fix/Let.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/let_fix/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/let_fix/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/let_fix/Project.sv]
Compiling Grammar: silver:modification:lambda_fn
	[/project/melt4/People/travis/silver/grammars/silver/modification/lambda_fn/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/lambda_fn/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/lambda_fn/Lambda.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/lambda_fn/Project.sv]
Compiling Grammar: silver:modification:collection
	[/project/melt4/People/travis/silver/grammars/silver/modification/collection/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/collection/Collection.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/collection/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/collection/Project.sv]
Compiling Grammar: silver:modification:primitivepattern
	[/project/melt4/People/travis/silver/grammars/silver/modification/primitivepattern/PrimitiveMatch.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/primitivepattern/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/primitivepattern/Types.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/primitivepattern/VarBinders.sv]
Compiling Grammar: silver:modification:autocopyattr
	[/project/melt4/People/travis/silver/grammars/silver/modification/autocopyattr/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/autocopyattr/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/autocopyattr/Project.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/autocopyattr/AutoCopy.sv]
Compiling Grammar: silver:modification:ffi
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/TypeDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/FunctionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/TypeExp.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/Project.sv]
Compiling Grammar: silver:modification:typedecl
	[/project/melt4/People/travis/silver/grammars/silver/modification/typedecl/TypeDecl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/typedecl/DocConfig.sv]
Compiling Grammar: silver:modification:copper
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/LexerClass.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/TerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/Expr.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/ParserAttributes.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/ActionCode.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/BuildProcess.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/DisambiguationGroup.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/BlockContext.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/ParserDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/Env.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/Prefix.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/CustomLayout.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/ProductionStmt.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/Project.sv]
Compiling Grammar: silver:modification:defaultattr
	[/project/melt4/People/travis/silver/grammars/silver/modification/defaultattr/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/defaultattr/DefaultAttr.sv]
Compiling Grammar: silver:modification:copper_mda
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper_mda/Analysis.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper_mda/Root.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper_mda/BuildProcess.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper_mda/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper_mda/Syntax.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper_mda/SyntaxMdaRoot.sv]
Compiling Grammar: silver:modification:impide
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/FontModifiers.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/Root.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/BuildProcess2.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/Properties.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/BuildProcess.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/FontDecl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/Env.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/IdeDecl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/Project.sv]
Compiling Grammar: silver:host:env
	[/project/melt4/People/travis/silver/grammars/silver/host/env/Project.sv]
Compiling Grammar: silver:definition:flow:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env_parser/Parser.sv]
Compiling Grammar: silver:modification:collection:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/modification/collection/env_parser/Parser.sv]
Compiling Grammar: silver:modification:autocopyattr:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/modification/autocopyattr/env_parser/Parser.sv]
Compiling Grammar: silver:modification:ffi:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/env_parser/Parser.sv]
Compiling Grammar: silver:modification:typedecl:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/modification/typedecl/env_parser/Parser.sv]
Compiling Grammar: silver:modification:copper:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/modification/copper/env_parser/Parser.sv]
Compiling Grammar: silver:modification:impide:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/env_parser/Parser.sv]
Compiling Grammar: silver:extension:list:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/extension/list/env_parser/Parser.sv]
Compiling Grammar: core
	[/project/melt4/People/travis/silver/grammars/core/Either.sv]
	[/project/melt4/People/travis/silver/grammars/core/Location.sv]
	[/project/melt4/People/travis/silver/grammars/core/Pair.sv]
	[/project/melt4/People/travis/silver/grammars/core/List.sv]
	[/project/melt4/People/travis/silver/grammars/core/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/core/String.sv]
	[/project/melt4/People/travis/silver/grammars/core/Maybe.sv]
	[/project/melt4/People/travis/silver/grammars/core/Unit.sv]
	[/project/melt4/People/travis/silver/grammars/core/IO.sv]
	[/project/melt4/People/travis/silver/grammars/core/ParseResult.sv]
	[/project/melt4/People/travis/silver/grammars/core/Project.sv]
	[/project/melt4/People/travis/silver/grammars/core/HackyUnParse.sv]
Compiling Grammar: silver:translation:java:core
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/Root.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/ProductionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/Annotation.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/ProductionBody.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/TerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/NonTerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/RootSpec.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/Expr.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/BuiltInFunctions.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/FunctionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/GlobalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/NamedSignature.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/Project.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/AspectDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/core/OccursDcl.sv]
Compiling Grammar: silver:translation:java:type
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/type/TypeExp.sv]
Compiling Grammar: silver:translation:java:driver
	[/project/melt4/People/travis/silver/grammars/silver/translation/java/driver/BuildProcess.sv]
Compiling Grammar: silver:definition:core
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/AGDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Root.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Attributes.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/ProductionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Annotation.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/ProductionBody.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Terminals.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/NonTerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/ModuleStmts.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Name.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/QName.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Expr.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/BuiltInFunctions.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/BlockContext.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/FunctionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/TypeExp.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/GrammarParts.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/GlobalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Message.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/AttributeDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/Project.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/AspectDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/core/OccursDcl.sv]
Compiling Grammar: silver:definition:env
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/Defs.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/EnvItem.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/Attributes.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/Location.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/DclInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/EnvScope.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/EnvTree.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/Env.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/TypeExp.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/NamedSignature.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/Unparsing.sv]
Compiling Grammar: silver:definition:env:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/definition/env/env_parser/Parser.sv]
Compiling Grammar: silver:util
	[/project/melt4/People/travis/silver/grammars/silver/util/Utils.sv]
	[/project/melt4/People/travis/silver/grammars/silver/util/DocConfig.sv]
Compiling Grammar: silver:util:cmdargs
	[/project/melt4/People/travis/silver/grammars/silver/util/cmdargs/CmdArgs.sv]
Compiling Grammar: silver:driver:util
	[/project/melt4/People/travis/silver/grammars/silver/driver/util/BuildEnv.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/util/ModuleGraph.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/util/FlowTypes.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/util/RootSpec.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/util/GrammarAction.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/util/Compilation.sv]
	[/project/melt4/People/travis/silver/grammars/silver/driver/util/Util.sv]
Compiling Grammar: silver:analysis:warnings
	[/project/melt4/People/travis/silver/grammars/silver/analysis/warnings/Project.sv]
Compiling Grammar: silver:definition:type
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/Helpers.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/Unification.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/Legacy.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/TypeExp.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/PrettyPrinting.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/Substitutions.sv]
Compiling Grammar: silver:definition:type:syntax
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/syntax/ProductionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/syntax/Terminals.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/syntax/Type.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/syntax/FunctionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/type/syntax/AspectDcl.sv]
Compiling Grammar: silver:definition:flow:ast
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/ast/ExprVertexInfo.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/ast/Vertex.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/ast/Flow.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/ast/VertexType.sv]
Compiling Grammar: silver:definition:flow:driver
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/driver/FlowTypes.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/driver/DumpGraph.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/driver/FlowGraph.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/driver/ProductionGraph.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/driver/StitchPoint.sv]
Compiling Grammar: silver:util:raw:treeset
	[/project/melt4/People/travis/silver/grammars/silver/util/raw/treeset/TreeSet.sv]
Compiling Grammar: silver:definition:concrete_syntax
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/Root.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ParserSpec.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ProductionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/TerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/NonTerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/RootSpec.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/Project.sv]
Compiling Grammar: silver:definition:regex
	[/project/melt4/People/travis/silver/grammars/silver/definition/regex/Regex.sv]
Compiling Grammar: silver:analysis:typechecking:core
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/ProductionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/ProductionBody.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/Expr.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/BuiltInFunctions.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/FunctionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/GlobalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/Checking.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/Project.sv]
	[/project/melt4/People/travis/silver/grammars/silver/analysis/typechecking/core/AspectDcl.sv]
Compiling Grammar: silver:extension:list:java
	[/project/melt4/People/travis/silver/grammars/silver/extension/list/java/TypeExp.sv]
Compiling Grammar: lib:extcore
	[/project/melt4/People/travis/silver/grammars/lib/extcore/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/lib/extcore/String.sv]
	[/project/melt4/People/travis/silver/grammars/lib/extcore/Equality.sv]
Compiling Grammar: silver:extension:templating:syntax
	[/project/melt4/People/travis/silver/grammars/silver/extension/templating/syntax/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/templating/syntax/Templating.sv]
Compiling Grammar: silver:definition:flow:env
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/FlowEnv.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/Root.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/ProductionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/ProductionBody.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/NonterminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/RootSpec.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/Expr.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/Occurs.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/flow/env/FunctionDcl.sv]
Compiling Grammar: silver:extension:doc:core
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/CommentItem.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/Root.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/ProductionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/Annotation.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/Terminals.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/NonTerminalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/RootSpec.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/Expr.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/DclComment.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/DocConfig.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/Environment.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/Paths.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/FunctionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/GlobalDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/Project.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/AspectDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/core/OccursDcl.sv]
Compiling Grammar: silver:extension:doc:driver
	[/project/melt4/People/travis/silver/grammars/silver/extension/doc/driver/BuildProcess.sv]
Compiling Grammar: silver:langutil:pp
	[/project/melt4/People/travis/silver/grammars/silver/langutil/pp/Document.sv]
Compiling Grammar: silver:modification:let_fix:java
	[/project/melt4/People/travis/silver/grammars/silver/modification/let_fix/java/Let.sv]
Compiling Grammar: silver:modification:lambda_fn:java
	[/project/melt4/People/travis/silver/grammars/silver/modification/lambda_fn/java/Lambda.sv]
Compiling Grammar: silver:modification:collection:java
	[/project/melt4/People/travis/silver/grammars/silver/modification/collection/java/Collection.sv]
Compiling Grammar: silver:modification:autocopyattr:java
	[/project/melt4/People/travis/silver/grammars/silver/modification/autocopyattr/java/Autocopy.sv]
Compiling Grammar: silver:modification:autocopyattr:convenience
	[/project/melt4/People/travis/silver/grammars/silver/modification/autocopyattr/convenience/Convenience.sv]
Compiling Grammar: silver:modification:ffi:java
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/java/FunctionDcl.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/java/TypeExp.sv]
Compiling Grammar: core:monad
	[/project/melt4/People/travis/silver/grammars/core/monad/List.sv]
	[/project/melt4/People/travis/silver/grammars/core/monad/Maybe.sv]
	[/project/melt4/People/travis/silver/grammars/core/monad/State.sv]
	[/project/melt4/People/travis/silver/grammars/core/monad/IO.sv]
Compiling Grammar: silver:definition:concrete_syntax:ast
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ast/TerminalModifiers.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ast/Regex.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ast/LexerClassModifiers.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ast/ProductionModifiers.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ast/CstAst.sv]
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ast/Syntax.sv]
Compiling Grammar: silver:modification:impide:cstast
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/cstast/TerminalModifiers.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/cstast/LexerClassModifiers.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/cstast/CstAst.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/cstast/Syntax.sv]
Compiling Grammar: silver:modification:impide:spec
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/spec/IdeFunction.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/spec/IdeProperty.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/spec/IdeWizard.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/spec/IdeSpec.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/spec/IdeFont.sv]
	[/project/melt4/People/travis/silver/grammars/silver/modification/impide/spec/Project.sv]
Compiling Grammar: silver:definition:concrete_syntax:ast:env_parser
	[/project/melt4/People/travis/silver/grammars/silver/definition/concrete_syntax/ast/env_parser/Parser.sv]
Compiling Grammar: silver:util:raw:treemap
	[/project/melt4/People/travis/silver/grammars/silver/util/raw/treemap/TreeMap.sv]
Compiling Grammar: silver:util:raw:graph
	[/project/melt4/People/travis/silver/grammars/silver/util/raw/graph/Graph.sv]
Compiling Grammar: silver:util:treemap
	[/project/melt4/People/travis/silver/grammars/silver/util/treemap/TreeMap.sv]
Compiling Grammar: silver:util:deque
	[/project/melt4/People/travis/silver/grammars/silver/util/deque/Deque.sv]
Compiling Grammar: silver:modification:ffi:util
	[/project/melt4/People/travis/silver/grammars/silver/modification/ffi/util/FFIUtil.sv]
Checking For Errors.
Writing updated interface files
	[silver:composed:Default]
	[silver:translation:java]
	[silver:driver]
	[silver:analysis:warnings:defs]
	[silver:analysis:warnings:exporting]
	[silver:host]
	[silver:extension:convenience]
	[silver:extension:list]
	[silver:extension:easyterminal]
	[silver:extension:deprecation]
	[silver:extension:testing]
	[silver:extension:auto_ast]
	[silver:extension:templating]
	[silver:extension:patternmatching]
	[silver:extension:treegen]
	[silver:extension:doc]
	[silver:extension:functorattrib]
	[silver:extension:monad]
	[silver:modification:let_fix]
	[silver:modification:lambda_fn]
	[silver:modification:collection]
	[silver:modification:primitivepattern]
	[silver:modification:autocopyattr]
	[silver:modification:ffi]
	[silver:modification:typedecl]
	[silver:modification:copper]
	[silver:modification:defaultattr]
	[silver:modification:copper_mda]
	[silver:modification:impide]
	[silver:host:env]
	[silver:definition:flow:env_parser]
	[silver:modification:collection:env_parser]
	[silver:modification:autocopyattr:env_parser]
	[silver:modification:ffi:env_parser]
	[silver:modification:typedecl:env_parser]
	[silver:modification:copper:env_parser]
	[silver:modification:impide:env_parser]
	[silver:extension:list:env_parser]
	[core]
	[silver:translation:java:core]
	[silver:translation:java:type]
	[silver:translation:java:driver]
	[silver:definition:core]
	[silver:definition:env]
	[silver:definition:env:env_parser]
	[silver:util]
	[silver:util:cmdargs]
	[silver:driver:util]
	[silver:analysis:warnings]
	[silver:definition:type]
	[silver:definition:type:syntax]
	[silver:definition:flow:ast]
	[silver:definition:flow:driver]
	[silver:util:raw:treeset]
	[silver:definition:concrete_syntax]
	[silver:definition:regex]
	[silver:analysis:typechecking:core]
	[silver:extension:list:java]
	[lib:extcore]
	[silver:extension:templating:syntax]
	[silver:definition:flow:env]
	[silver:extension:doc:core]
	[silver:extension:doc:driver]
	[silver:langutil:pp]
	[silver:modification:let_fix:java]
	[silver:modification:lambda_fn:java]
	[silver:modification:collection:java]
	[silver:modification:autocopyattr:java]
	[silver:modification:autocopyattr:convenience]
	[silver:modification:ffi:java]
	[core:monad]
	[silver:definition:concrete_syntax:ast]
	[silver:modification:impide:cstast]
	[silver:modification:impide:spec]
	[silver:definition:concrete_syntax:ast:env_parser]
	[silver:util:raw:treemap]
	[silver:util:raw:graph]
	[silver:util:treemap]
	[silver:util:deque]
	[silver:modification:ffi:util]
Generating Java Translation.
	[silver:composed:Default]
	[silver:translation:java]
	[silver:driver]
	[silver:analysis:warnings:defs]
	[silver:analysis:warnings:exporting]
	[silver:host]
	[silver:extension:convenience]
	[silver:extension:list]
	[silver:extension:easyterminal]
	[silver:extension:deprecation]
	[silver:extension:testing]
	[silver:extension:auto_ast]
	[silver:extension:templating]
	[silver:extension:patternmatching]
	[silver:extension:treegen]
	[silver:extension:doc]
	[silver:extension:functorattrib]
	[silver:extension:monad]
	[silver:modification:let_fix]
	[silver:modification:lambda_fn]
	[silver:modification:collection]
	[silver:modification:primitivepattern]
	[silver:modification:autocopyattr]
	[silver:modification:ffi]
	[silver:modification:typedecl]
	[silver:modification:copper]
	[silver:modification:defaultattr]
	[silver:modification:copper_mda]
	[silver:modification:impide]
	[silver:host:env]
	[silver:definition:flow:env_parser]
	[silver:modification:collection:env_parser]
	[silver:modification:autocopyattr:env_parser]
	[silver:modification:ffi:env_parser]
	[silver:modification:typedecl:env_parser]
	[silver:modification:copper:env_parser]
	[silver:modification:impide:env_parser]
	[silver:extension:list:env_parser]
	[core]
	[silver:translation:java:core]
	[silver:translation:java:type]
	[silver:translation:java:driver]
	[silver:definition:core]
	[silver:definition:env]
	[silver:definition:env:env_parser]
	[silver:util]
	[silver:util:cmdargs]
	[silver:driver:util]
	[silver:analysis:warnings]
	[silver:definition:type]
	[silver:definition:type:syntax]
	[silver:definition:flow:ast]
	[silver:definition:flow:driver]
	[silver:util:raw:treeset]
	[silver:definition:concrete_syntax]
	[silver:definition:regex]
	[silver:analysis:typechecking:core]
	[silver:extension:list:java]
	[lib:extcore]
	[silver:extension:templating:syntax]
	[silver:definition:flow:env]
	[silver:extension:doc:core]
	[silver:extension:doc:driver]
	[silver:langutil:pp]
	[silver:modification:let_fix:java]
	[silver:modification:lambda_fn:java]
	[silver:modification:collection:java]
	[silver:modification:autocopyattr:java]
	[silver:modification:autocopyattr:convenience]
	[silver:modification:ffi:java]
	[core:monad]
	[silver:definition:concrete_syntax:ast]
	[silver:modification:impide:cstast]
	[silver:modification:impide:spec]
	[silver:definition:concrete_syntax:ast:env_parser]
	[silver:util:raw:treemap]
	[silver:util:raw:graph]
	[silver:util:treemap]
	[silver:util:deque]
	[silver:modification:ffi:util]
Generating Parser silver:composed:Default:svParse.
Generating Parser silver:composed:Default:sviParse.

real    0m25.275s
user    2m4.668s
sys     0m10.908s
```

## ant

* creates artifact: `build/silver.composed.Default.jar`
* the .jar is created by zipping up .class files which are compiled with `javac` from the .java files generated by `RunSilver.jar` and by Copper
* Copper is used to convert the parser .copper files to .java files

```
$ cd build/
$ ant
Buildfile: /project/melt4/People/travis/silver/build/build.xml

init:

copper:
   [copper] Compiling 1 input file:
   [copper] 	Parser_silver_composed_Default_svParse.copper
   [copper] ===== FINAL REPORT =====
   [copper] 214 terminals, 131 nonterminals,
   [copper] 453 productions, and 2 disambiguation functions declared,
   [copper] producing 1130 unique parse states
   [copper] and 919 unique scanner states.
   [copper] 0 useless nonterminals.
   [copper] 326 parse table conflicts detected
   [copper]    (324 shift/reduce, 2 reduce/reduce); 326 resolved.
   [copper] 204 lexical ambiguities detected; 204 resolved,
   [copper]    204 by context, 0 by disambiguation function/group.
   [copper] Parser code output to /project/melt4/People/travis/silver/generated/src/silver/composed/Default/Parser_silver_composed_Default_svParse.java.
   [copper] Compiling 1 input file:
   [copper] 	Parser_silver_composed_Default_sviParse.copper
   [copper] ===== FINAL REPORT =====
   [copper] 109 terminals, 52 nonterminals,
   [copper] 176 productions, and 2 disambiguation functions declared,
   [copper] producing 708 unique parse states
   [copper] and 417 unique scanner states.
   [copper] 0 useless nonterminals.
   [copper] No parse table conflicts detected.
   [copper] 14 lexical ambiguities detected; 14 resolved,
   [copper]    14 by context, 0 by disambiguation function/group.
   [copper] Parser code output to /project/melt4/People/travis/silver/generated/src/silver/composed/Default/Parser_silver_composed_Default_sviParse.java.

grammars:
    [javac] Compiling 2047 source files to /project/melt4/People/travis/silver/generated/bin
    [javac] Note: Some input files use unchecked or unsafe operations.
    [javac] Note: Recompile with -Xlint:unchecked for details.

jars:
      [jar] Building jar: /project/melt4/People/travis/silver/build/silver.composed.Default.jar

dist:

BUILD SUCCESSFUL
Total time: 40 seconds
```

### build.xml

```xml
<project name='silver:composed:Default' default='dist' basedir='.'>
...
  <target name='dist' depends='jars'>
...
  <target name='jars' depends='grammars'>
    <pathconvert refid='lib.classpath' pathsep=' ' property='man.classpath'>
      <flattenmapper />
    </pathconvert>
    <jar destfile='silver.composed.Default.jar' basedir='${bin}'>
      <include name='silver/util/deque/*.class' />
      <include name='silver/analysis/warnings/*.class' />
      <include name='silver/util/raw/treeset/*.class' />
...
      <include name='silver/modification/lambda_fn/java/*.class' />
      <include name='silver/modification/let_fix/java/*.class' />
      <include name='silver/extension/list/java/*.class' />
      <include name='silver/composed/Default/*.class' />
      <manifest>
        <attribute name='Built-By' value='${user.name}' />
        <attribute name='Implementation-Version' value='${TIME}' />
        <attribute name='Main-Class' value='silver.composed.Default.Main' />
        <attribute name='Class-Path' value='${man.classpath}' />
      </manifest>
    </jar>
  </target>
...
  <target name='grammars' depends='init, copper'>
    <javac debug='on' classpathref='compile.classpath' srcdir='${src}' destdir='${bin}' includeantruntime='false'>
      <include name='silver/util/deque/*.java' />
      <include name='silver/analysis/warnings/*.java' />
      <include name='silver/util/raw/treeset/*.java' />
...
      <include name='silver/modification/let_fix/java/*.java' />
      <include name='silver/extension/list/java/*.java' />
      <include name='silver/composed/Default/*.java' />
    </javac>
  </target>
...
  <target name='init'>
    <tstamp>
      <format property='TIME' pattern='yyyy.MM.dd.HH.mm.ss'/>
    </tstamp>
    <mkdir dir='${bin}'/>
  </target>
...
  <taskdef name='copper' classname='edu.umn.cs.melt.copper.ant.CopperAntTask' classpathref='compile.classpath'/>

  <target name='copper'>
    <copper packageName='silver.composed.Default' parserName='Parser_silver_composed_Default_svParse' outputFile='${src}/silver/composed/Default/Parser_silver_composed_Default_svParse.java' useSkin='XML' warnUselessNTs='false' avoidRecompile='true' dump='ERROR_ONLY' dumpFormat='HTML' dumpFile='Parser_silver_composed_Default_svParse.copperdump.html'>
      <inputs file='${src}/silver/composed/Default/Parser_silver_composed_Default_svParse.copper'/>
    </copper>
    <copper packageName='silver.composed.Default' parserName='Parser_silver_composed_Default_sviParse' outputFile='${src}/silver/composed/Default/Parser_silver_composed_Default_sviParse.java' useSkin='XML' warnUselessNTs='false' avoidRecompile='true' dump='ERROR_ONLY' dumpFormat='HTML' dumpFile='Parser_silver_composed_Default_sviParse.copperdump.html'>
      <inputs file='${src}/silver/composed/Default/Parser_silver_composed_Default_sviParse.copper'/>
    </copper>
  </target>

```

# runtime/java/build.xml

* creates artifacts: `runtime/java/SilverRuntime.jar` and `runtime/java/RunSilver.jar`
* `SilverRuntime.jar` is created by zipping up .class files which are compiled with javac from the .java files under `runtime/src/` and generated by RunSilver.jar under `generated/src/`
* `RunSilver.jar` is created from `runtime/java/src/silver/Compile.java`

```xml
<project name='SilverRuntime' default='dist' basedir='.'>
  <description>Build the silver runtime.</description>

  <property environment='env'/>
  <property name='grammars' location='../../generated/src'/>
  <property name='src' location='./src'/>
  <property name='bin' location='../../generated/bin'/>
  <property name='dist' location='.'/>
  <property name='version' value='0.0.1'/><!--dummy value for OSGi-->

  <path id='compile.classpath'>
    <fileset dir='../../jars' includes='CopperRuntime.jar CopperCompiler.jar jeromq-0.3.4.jar json-simple-1.1.1.jar' />
  </path>

  <target name='init'>
    <tstamp>
      <format property='TIME' pattern='MM/dd/yyyy hh:mm aa'/>
    </tstamp>
    <mkdir dir='${bin}'/>
    <fail message='Generated java of grammars not found (for core, etc) at ${grammars}'>
      <condition>
        <not><available file='${grammars}/core' type='dir' /></not>
      </condition>
    </fail>
  </target>

  <target name='build' depends='init'>
    <javac debug='on' classpathref='compile.classpath' srcdir='${src}:${grammars}' destdir='${bin}' includeantruntime='false'>
      <include name='common/**/*.java' />
      <include name='core/*.java' />
      <include name='monto/*.java' />
      <include name='lib/xml/ast/*.java' />
      <include name='silver/*.java' />
    </javac>
  </target>
  
  <target name='dist' depends='build'>
    <jar destfile='${dist}/SilverRuntime.jar' basedir='${bin}' compress='true' level='9'>
      <zipgroupfileset includes='jeromq-0.3.4.jar json-simple-1.1.1.jar' dir='../../jars'/>
      <include name='monto/*.class' />
      <include name='common/**/*.class' />
      <manifest>
        <attribute name='Built-By' value='${user.name}'/>
        <attribute name='Bundle-Name' value='Silver Runtime support'/>
        <attribute name='Bundle-Vendor' value='melt.cs.umn.edu'/>
        <attribute name='Bundle-Version' value='${version}'/>
        <attribute name='Bundle-SymbolicName' value='common'/>
        <attribute name='Export-Package' value='common;version="${version}", common.exceptions;version="${version}", common.javainterop;version="${version}", common.rawlib;version="${version}"'/>
        <section name='version'>
          <attribute name='Build' value='${TIMESTAMP}'/>
        </section>
      </manifest>
    </jar>
    <jar destfile='${dist}/RunSilver.jar' basedir='${bin}' compress='true' level='9'>
      <include name='silver/*.class' />
      <manifest>
        <attribute name='Main-Class' value='silver.Compile' />
      </manifest>
    </jar>
  </target>

</project>

```