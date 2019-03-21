# Liste des modifications par rapport au code d'origine : 

## Feature1-PctRcode 
Vérifier que le .r a bien été généré par PCT en se basant sur le timestamp du `.inc` associé.

Si le `.inc` n'existe pas, on considère que le fichier est à recompiler.

Test unitaire : Test79

Pour l'activer : `pctRcode="true"`
```abl
    <PCTCompile graphicalMode="false" destDir="build" dlcHome="${DLC}" failOnError="false" pctRcode="true">
      <fileset dir="src" includes="*.p" />
    </PCTCompile>
```

## Feature2-TempDirForClass
Pour le classes, on compile dans un répertoire temporaire et on recopie uniquement le rcode généré.

Le répertoire temporaire se trouve dans `SESSION:TEMP-DIRECTORY`.

On a un répertoire de créé par classes compilé.

Il n'y a pas de paramètre pour le désactiver.