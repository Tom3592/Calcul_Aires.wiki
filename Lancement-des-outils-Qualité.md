## Objectifs

* lancer les outils d'analyse statique et dynamique sur le code C++ (seulement)
* activer sonar-scanner pour batir le tableau de bord Qualité du projet


## cppcheck

Vérifier qu'aucun "include" ne manque:

`$ cppcheck --enable=all --suppress=missingIncludeSystem --check-config ./src`

Lancer l'analyse avec un export du fichier xml:

`$ cppcheck --enable=all --xml-version=2 --suppress=missingIncludeSystem ./src 2> cppcheck-report.xml`


## rats

Lancer l'analyse avec un export du fichier xml:

`$ rats --xml -w 3 ./src > rats-report.xml`

## vera++

Lancer l'analyse avec un export du fichier xml:

`$ find $HOME/work/Calcul_Aires/src -name *.cpp -exec vera++ -c vera-report.xml {} \;`

## gcovr

Après avoir lancé les tests unitaires, s'assurer que les fichiers nécéssaires à l'outil gcovr soient présents:

`$ find . -name "*.gcno" ; find . -name "*.gcda" `

Tester gcovr:
`$ gcovr -r .`

Relancer l'analyse avec un export du fichier xml:

`$ gcovr -r . --xml -o gcovr-report.xml`

## valgrind

Relancer l'analyse avec un export d'un fichier xml par test unitaire:

valgrind --xml=yes --xml-file=./valgrind-report_rectangle.xml  

`$ valgrind --xml=yes --xml-file=valgrind-report_rectangle.xml --leak-check=full --show-leak-kinds=all /home/user/work/Calcul_Aires/build/test_Rectangle `

`$ valgrind --xml=yes --xml-file=valgrind-report_triangle.xml --leak-check=full --show-leak-kinds=all /home/user/work/Calcul_Aires/build/test_Triangle`

## sonar-scanner

préparer le fichier sonar-project.properties:

```

# required metadata
sonar.projectKey=Calcul_Aires
sonar.projectName=Calcul_Aires
sonar.projectVersion=1.0
sonar.language=c++
sonar.profile=Sonar way

# path to source directories (required)
# sonar.projectDescription=Calcul_Aires - Demo
sonar.sources=src
sonar.cxx.include_directories=src/lib
sonar.tests=tests/unittests

# paths to the reports
sonar.cxx.cppcheck.reportPath=cppcheck-report.xml
sonar.cxx.rats.reportPath=rats-report.xml
sonar.cxx.vera.reportPath=vera++-report.xml
sonar.cxx.valgrind.reportPath=valgrind-report*.xml
sonar.cxx.coverage.reportPath=gcovr-report.xml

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
