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
