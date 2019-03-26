# How to build

```
ant clean classDoc jar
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
