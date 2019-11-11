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
ant ant prepare-test
ant -Duser.language=en -Duser.country=US -DDLC=/path/to/dlc -Dprofiler=true -lib dist/PCT.jar -file tests.xml test
```

# Liste des modifications par rapport au code d'origine : 

## Feature1-PctRcode 
Vérifier que le .r a bien été généré par PCT en se basant sur le timestamp du `.inc` associé.

Si le `.inc` n'existe pas, on considère que le fichier est à recompiler.

Test unitaire : Test79

Pour l'activer : `pctRcode="true"`
```xml
    <PCTCompile graphicalMode="false" destDir="build" dlcHome="${DLC}" failOnError="false" pctRcode="true">
      <fileset dir="src" includes="*.p" />
    </PCTCompile>
```
