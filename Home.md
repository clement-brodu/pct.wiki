# How to build

Remove pct in the `%ANT_HOME%/lib` and execute this code : 
```
REM go in PCT dir
cd pct

REM set var
for /f %%i in ('git rev-parse HEAD') do set curr_com=%%i
for /f %%i in ('git rev-parse --abbrev-ref HEAD') do set curr_bran=%%i

REM build all
ant -Denv.BRANCH_NAME=%curr_bran% -DGIT_COMMIT=%curr_com% clean classDoc jar
```

# How to test

```
REM go in PCT dir
cd pct

set vDLC=C:\Openedge\OE117
set PROMSGS=%vDLC%\prolang\eng\promsgs.eng
set ANT_OPTS=-Duser.language=en -Duser.country=US -Xmx1G -Xms512m 
set JAVA_TOOL_OPTIONS=-Duser.language=en -Duser.country=US

ant prepare-test
ant -Duser.language=en -Duser.country=US -D"DLC=%vDLC%" -Dprofiler=true -lib dist/PCT.jar -file tests.xml test
```

# Liste des modifications par rapport au code d'origine : 

## Feature1-PctRcode 
Vérifier que le .r a bien été généré par PCT en se basant sur le timestamp du `.inc` associé.

Si le `.inc` n'existe pas, on considère que le fichier est à recompiler.

Test unitaire : Test79specif

Pour l'activer : `pctRcode="true"`
```xml
    <PCTCompile graphicalMode="false" destDir="build" dlcHome="${DLC}" failOnError="false" pctRcode="true">
      <fileset dir="src" includes="*.p" />
    </PCTCompile>
```
