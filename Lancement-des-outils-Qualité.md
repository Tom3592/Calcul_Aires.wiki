## Objectifs

* lancer les outils d'analyse statique et dynamique sur le code C++ (seulement)
* activer sonar-scanner pour batir le tableau de bord Qualité du projet

Sources: 
* https://github.com/SonarOpenCommunity/sonar-cxx/wiki/Code-checkers
* https://github.com/SonarOpenCommunity/sonar-cxx/wiki/Supported-configuration-properties


## cppcheck

Vérifier qu'aucun "include" ne manque:

`$ cppcheck --enable=all --suppress=missingIncludeSystem --check-config ./src`

Lancer l'analyse avec un export du fichier xml:

`$ cppcheck --enable=all --xml-version=2 --suppress=missingIncludeSystem ./src 2> ./build/cppcheck-report.xml`


## rats

Lancer l'analyse avec un export du fichier xml:

`$ rats --xml -w 3 ./src > ./build/rats-report.xml`

## vera++

Lancer l'analyse avec un export du fichier xml:

`$ find src -regex ".*\.cpp\|.*\.h" | vera++ - -showrules -nodup |& vera++Report2checkstyleReport.perl > ./build/vera-report.xml`

## gcovr

Après avoir lancé les tests unitaires, s'assurer que les fichiers nécéssaires à l'outil gcovr soient présents:

`$ find . -name "*.gcno" ; find . -name "*.gcda" `

Tester gcovr:
`$ gcovr -r .`

Relancer l'analyse avec un export du fichier xml:

`$ gcovr -r . --xml -o ./build/gcovr-report.xml`

## valgrind

Relancer l'analyse avec un export d'un fichier xml par test unitaire:

valgrind --xml=yes --xml-file=.build//valgrind-report_rectangle.xml  

`$ valgrind --xml=yes --xml-file=./build/valgrind-report_rectangle.xml --leak-check=full --show-leak-kinds=all /home/user/work/Calcul_Aires/build/test_Rectangle `

`$ valgrind --xml=yes --xml-file=./build/valgrind-report_triangle.xml --leak-check=full --show-leak-kinds=all /home/user/work/Calcul_Aires/build/test_Triangle`

## sonar-scanner

préparer le fichier sonar-project.properties:

```

# required metadata
sonar.projectKey=CxxPlugin:Calcul_Aires
sonar.projectName=Calcul_Aires
sonar.projectVersion=1.0
sonar.language=c++

# path to source directories (required)
sonar.sources=src
sonar.tests=tests/unittests

# path to the build artifact
sonar.artifact.path=build/calcul_aires

# paths to the reports
sonar.cxx.cppcheck.reportPath=build/cppcheck-report.xml
sonar.cxx.pclint.reportPath=build/pclint-report.xml
sonar.cxx.coverage.reportPath=build/gcovr-report*.xml
sonar.cxx.coverage.itReportPath=build/gcovr-report*.xml
sonar.cxx.coverage.overallReportPath=build/gcovr-report*.xml
sonar.cxx.valgrind.reportPath=build/valgrind-report.xml
sonar.cxx.vera.reportPath=build/vera++-report.xml
sonar.cxx.rats.reportPath=build/rats-report.xml
sonar.cxx.xunit.reportPath=build/xunit-report*.xml

sonar.cxx.includeDirectories=/usr/include/c++/4.8,/usr/include/i386-linux-gnu/c++/4.8,/usr/include,/usr/include/c++/4.8/tr1,/usr/include/linux,src
```

`$ sonar-scanner`

## tableau de bord sonarQube

Explorateur internet (par exemplefirefox) : adresse locale : [http://localhost:9000/dashboard?id=Calcul_Aires&did=1](http://localhost:9000/dashboard?id=Calcul_Aires&did=1)

![Tableau de bord SonarQube](https://user-images.githubusercontent.com/34059576/33892754-ea88365c-df59-11e7-9116-0322cb491aac.png)

## Toutes les commandes dans les cibles du Makefile

Il est courant d'utiliser le [Makefile](https://github.com/ExemplesDev/Calcul_Aires/blob/master/Makefile) pour s'affranchir des commandes ci-dessus.
Les cibles pour ce projet sont:
* sonar_cppcheck
* sonar_vera
* sonar_rats
* sonar_runtests
* sonar_coverage
* sonar_sonar

Exemple: `$ make sonar_cppcheck` `make sonar_runtests` ou encore `$ make sonar-scanner` ...
