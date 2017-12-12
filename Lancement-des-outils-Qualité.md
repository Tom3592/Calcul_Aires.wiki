## Objectifs

* lancer les outils d'analyse statique et dynamique sur le code C++ (seulement)
* activer sonar-scanner pour batir le tableau de bord Qualité du projet


## cppcheck

Vérifier qu'aucun "include" ne manque:

`$ cppcheck --enable=all --suppress=missingIncludeSystem --check-config ./src`

Lancer l'analyse avec un export du fichier xml:

`$ cppcheck --enable=all --suppress=missingIncludeSystem ./src 2> cppcheck-report.xml`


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

## sonar-scanner

