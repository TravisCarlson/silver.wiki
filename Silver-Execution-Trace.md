# silver

* a shell script, source is at [support/bin/silver](https://github.com/melt-umn/silver/blob/develop/support/bin/silver)
* sets the `$SILVER_HOME` environment variable then calls `java -Xmx1800M -Xss4M -jar /path/to/RunSilver.jar && ant`
* assumes that `RunSilver.jar` is in `../../jars/` relative to the directory containing `silver` (if `silver` is a symbolic link then the link will be followed first)

```bash
...
ME=$("$READLINK" -f "${BASH_SOURCE}")
..
# The Silver Jar will expect this to be set:
export SILVER_HOME=${ME/support\/bin\/silver//}
SILVER="$SILVER_HOME/jars/RunSilver.jar"
...
  # Stack: 4M should be sufficient for nearly everything. In fact, 2M may be...
  # Heap: 1800M just because most systems should have at least 2gb these days...
  SVJVM_FLAGS="-Xmx1800M -Xss4M"
...
java $SVJVM_FLAGS -jar "$SILVER" "$@" && ant
```

# RunSilver.jar
* see [Building-Silver#runtimejavabuildxml](https://github.com/TravisCarlson/silver/wiki/Building-Silver#runtimejavabuildxml) for details on how it is built
* source is at [`runtime/java/src/silver/Compile.java`](https://github.com/melt-umn/silver/blob/develop/runtime/java/src/silver/Compile.java)
* finds the `jars/` directory: if `$SILVER_HOME` is set then assumes `$SILVER_HOME/jars/`, otherwise appends `../jars/` to the directory containing `RunSilver.jar`
* (re)sets `$SILVER_HOME` to the parent directory of `jars/`
* loads classes from `silver.composed.Default.jar`, `SilverRuntime.jar`, `CopperCompiler.jar`, and `CopperRuntime.jar`
* calls `main()` from `silver.composed.Default.Main`

```java
public static void main(String[] args) throws MalformedURLException {
    // Step 1 : attempt to determine where we are
    File jarsLocation = find_home();
    File installRoot = jarsLocation.getParentFile();
        
    // Step 2 : create a new classloader with all the necessary jars
    
    URL urls[] = {
            new File(jarsLocation, COPPERCOMPILER).toURI().toURL(),
            new File(jarsLocation, COPPERRUNTIME).toURI().toURL(),
            new File(jarsLocation, SILVERRUNTIME).toURI().toURL(),
            new File(jarsLocation, SILVERJAR).toURI().toURL()
            };
    ClassLoader cl = Thread.currentThread().getContextClassLoader();
    cl = new URLClassLoader(urls, cl);
    
    // Step 3 : We *no longer* set SILVER_GEN. Silver defaults automatically.
    
    // Step 4 : We *no longer* set GRAMMAR_PATH. Silver defaults automatically.
    
    // Step 5 : Find silver classes using custom classloader
    
    Method svmain;
    Map<String, String> svutil;
    try {
        svmain = Class.forName("silver.composed.Default.Main",true,cl).getMethod("main", String[].class);
        svutil = (Map<String, String>) Class.forName("common.Util",true,cl).getField("environment").get(null);
    } catch (Throwable t) {
        System.err.println("Failed to find the appropriate classes to start Silver.\n");
        throw new RuntimeException("Couldn't start silver!", t); 
    }
    
    // Step 5.1: Amend environment so silver knows where it is located.
    svutil.put("SILVER_HOME", installRoot.getPath());
    
    // Step 5.2: GO!
    try {
        svmain.invoke(null, (Object)args);
    } catch (InvocationTargetException e) {
        
        throw new RuntimeException("Silver runtime error", e); 
        
    } catch (Throwable t) {
        System.err.println("Error invoking silver.  Installation problem?\n");
        throw new RuntimeException("Silver invocation error", t); 
    }    
}
```

# silver.composed.Default

* see [Building-Silver#self-compile](https://github.com/TravisCarlson/silver/wiki/Building-Silver#self-compile) for details on how it is built
* source is at [grammars/silver/composed/Default/Main.sv](https://github.com/melt-umn/silver/blob/develop/grammars/silver/composed/Default/Main.sv)

```
function main 
IOVal<Integer> ::= args::[String] ioin::IO
{
  return cmdLineRun(args, svParse, sviParse, ioin);
}
```

# BuildProcess.sv

* source is at [grammars/silver/driver/BuildProcess.sv](https://github.com/melt-umn/silver/blob/develop/grammars/silver/driver/BuildProcess.sv)

## `cmdLineRun()`

* parses command line arguments to create a `Decorated CmdArgs`
* determines build environment (`$SILVER_HOME`, `$GRAMMAR_PATH`, and `$SILVER_GEN`) to create a `BuildEnv`
* performs sanity checks in `checkPreBuild()` (e.g. grammar is specified and does not contain "/" or ".")
* calls `buildRun()` (see below) to create a `Decorated Compilation`
* calls `runAll()` to run the resulting actions contained in the `postOps` attribute of the `Compilation`

```
{--
 - Run the silver compiler, as if invoked from the command line.
 -}
function cmdLineRun
IOVal<Integer> ::= args::[String]  svParser::SVParser  sviParser::SVIParser  ioin::IO
{
  -- Figure out arguments
  local argResult :: Either<String  Decorated CmdArgs> = parseArgs(args);
  local a :: Decorated CmdArgs = case argResult of right(t) -> t end;
  local argErrors :: [String] = case argResult of | left(s) -> [s] | _ -> [] end;
  
  -- Figure out build env from environment and args
  local benvResult :: IOVal<Either<BuildEnv  [String]>> = determineBuildEnv(a, ioin);
  local benv :: BuildEnv = case benvResult.iovalue of left(t) -> t end;
  local envErrors :: [String] = case benvResult.iovalue of | right(s) -> s | _ -> [] end;
  
  -- Let's start preparing to build
  local buildGrammar :: String = head(a.buildGrammar);
  local checkbuild :: IOVal<[String]> =
    checkPreBuild(a, benv, buildGrammar, benvResult.io);

  -- Build!
  local buildrun :: IOVal<Decorated Compilation> =
    buildRun(svParser, sviParser, a, benv, buildGrammar, checkbuild.io);
  local unit :: Decorated Compilation = buildrun.iovalue;

  -- Run the resulting build actions
  local actions :: IOVal<Integer> = runAll(sortUnits(unit.postOps), buildrun.io);

  return if !null(argErrors) then
    ioval(print(head(argErrors), ioin), 1)
  else if a.displayVersion then
    ioval(print(
      "Silver Version 0.4.0-dev\n" ++
      "SILVER_HOME = " ++ benv.silverHome ++ "\n" ++
      "SILVER_GEN = " ++ benv.silverGen ++ "\n" ++
      "GRAMMAR_PATH:\n" ++ implode("\n", benv.grammarPath) ++ "\n\n" ++
      implode("\n", envErrors), benvResult.io), 1) -- exit with an error code so 'ant' isnt run.
  else if !null(envErrors ++ checkbuild.iovalue) then
    ioval(print(implode("\n", envErrors ++ checkbuild.iovalue), checkbuild.io), 1)
  else if null(unit.grammarList) then
    ioval(print("The specified grammar (" ++ buildGrammar ++ ") could not be found.\n", buildrun.io), 1)
  else
    actions;
}
```

## `buildRun()`

* finds the Silver files containing the grammar and all grammars it depends on
* parses grammars to create a list of `RootSpec`s either by calling `svParse()` on the Silver source files or by calling `sviParse()` on `generated/src/$grammar/Silver.svi` if it exists and is newer than the source
* creates a `Compilation` that wraps all of the `RootSpec`s in a single data structure

```
{--
 - Given an environment and a grammar to build, returns a Compilation.
 - Note that it's the caller's responsibility to actually evaluation that
 - compilation's actions.
 -}
function buildRun
IOVal<Decorated Compilation> ::=
  svParser::SVParser
  sviParser::SVIParser
  a::Decorated CmdArgs
  benv::BuildEnv
  buildGrammar::String
  ioin::IO
{
  -- Compile grammars. There's some tricky circular program data flow here.
  -- This does an "initial grammar stream" composed of 
  -- grammars and interface files that *locally* seem good.
  local rootStream :: IOVal<[Maybe<RootSpec>]> =
    compileGrammars(svParser, sviParser, benv, grammarStream, a.doClean, ioin);

  -- The list of grammars to build. This is circular with the above, producing
  -- a list that's terminated when the response count is equal to the number of emitted
  -- grammar names.
  local grammarStream :: [String] =
    buildGrammar :: eatGrammars(1, [buildGrammar], rootStream.iovalue, unit.grammarList);
  
  -- This is, essentially, a data structure representing a compilation.
  -- Note that it is pure: it doesn't take any actions.
  local unit :: Compilation =
    compilation(
      foldr(consGrammars, nilGrammars(), catMaybes(rootStream.iovalue)),
      foldr(consGrammars, nilGrammars(), catMaybes(reRootStream.iovalue)),
      buildGrammar, benv);
  -- This is something we should probably get rid of, someday. Somehow. It's hard.
  unit.config = a;
    
  -- There is a second circularity here where we use unit.recheckGrammars
  -- to supply the second parameter to unit.
  local reRootStream :: IOVal<[Maybe<RootSpec>]> =
    compileGrammars(svParser, sviParser, benv, unit.recheckGrammars, true, rootStream.io);

  return ioval(reRootStream.io, unit);
}
```

# compilation

* source is at [grammars/silver/driver/util/Compilation.sv](https://github.com/melt-umn/silver/blob/develop/grammars/silver/driver/util/Compilation.sv)

```
{--
 - This abstractly represents a compilation.
 - Note, in particular, that this does not *DO* any IO at all itself.
 -
 - However, it does expect some "flow":
 -  * 'g' should be examined, and then 'top.recheckGrammars' used to provide 'r'
 -
 - @param g  A list of grammar initially read in
 - @param r  A list of grammars that we re-compiled, due to dirtiness in 'g'
 - @param buildGrammar  The initial grammar requested built
 - @param silverHome  The home location of Silver
 - @param silverGen  The directory to store generated files
 -}
abstract production compilation
top::Compilation ::= g::Grammars  r::Grammars  buildGrammar::String  benv::BuildEnv
{
  -- the list of rootspecs coming out of g
  top.grammarList = g.grammarList;
  -- the list of grammars that should be re-checked
  top.recheckGrammars = g.recheckGrammars;
  
  g.compiledGrammars = directBuildTree(map(grammarPairing, g.grammarList));
  -- However, we are then forced to use the interface files that we are going to
  -- recheck in the .compiledGrammars for the recheck.
  -- That means they don't see "themselves" but their previous interface file.
  r.compiledGrammars = g.compiledGrammars;
  -- This *should* be okay, because the information should be identical in both.
  
  -- This determines what is actually needed in this build.
  -- For example, it excludes "options" and conditional builds that aren't
  -- actually used / triggered.
  production grammarsDependedUpon :: [String] =
    expandAllDeps([buildGrammar], [], g.compiledGrammars);
  
  -- Ditto the above, but rootspecs
  production grammarsRelevant :: [Decorated RootSpec] =
    keepGrammars(grammarsDependedUpon, g.grammarList);
  
  -- JUST the grammars read from source, that are relevant, ignoring rechecked grammars
  production grammarsToTranslate :: [Decorated RootSpec] =
    keepGrammars(grammarsDependedUpon, g.translateGrammars);
  
  top.allGrammars = g.grammarList ++ r.grammarList;

  top.postOps := []; -- TODO: need to make depend on top.config
} 
```

* however, `postOps` is a collection attribute that is aspect-ed in many different files
```
$ git grep 'aspect production compilation' | cut -d: -f1
grammars/silver/analysis/warnings/exporting/Graph.sv
grammars/silver/definition/flow/driver/DumpGraph.sv
grammars/silver/driver/GrammarAction.sv
grammars/silver/driver/util/FlowTypes.sv
grammars/silver/extension/doc/driver/BuildProcess.sv
grammars/silver/modification/copper/BuildProcess.sv
grammars/silver/modification/copper_mda/BuildProcess.sv
grammars/silver/modification/impide/BuildProcess.sv
grammars/silver/translation/java/driver/BuildProcess.sv
```

## GrammarAction.sv

* source is at [grammars/silver/driver/GrammarAction.sv](https://github.com/melt-umn/silver/blob/develop/grammars/silver/driver/GrammarAction.sv)
* prints errors and writes `Silver.svi` interface files
* this is where the build messages "Checking For Errors" and "Writing updated interface files" come from

```
aspect production compilation
top::Compilation ::= g::Grammars  r::Grammars  buildGrammar::String  benv::BuildEnv
{
  top.postOps <- [printAllParsingErrors(g.grammarList ++ r.grammarList)];
  top.postOps <- [doInterfaces(grammarsToTranslate, benv.silverGen)] ++
    map(touchIface(_, benv.silverGen), r.grammarList);
  top.postOps <- if top.config.noBindingChecking then [] else
    [printAllBindingErrors(g.grammarList ++ r.grammarList)]; 
}
```