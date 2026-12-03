# Gestion scolaire en Java

Projet de groupe de programmation orientée objet. Il modélise les élèves, les enseignants, les cours et les adresses, puis illustre leur gestion dans un scénario lancé en console.

## Fonctionnalités démontrées

- Enregistrer des demandes d’inscription et les valider individuellement ou en bloc.
- Ajouter ou retirer des enseignants et des cours, puis affecter des enseignants aux cours.
- Inscrire des élèves à un cours, les retirer d’un cours ou les retirer de l’école.
- Afficher les élèves, les cours et les cours d’un enseignant.

La classe [`Main`](src/fr/fms/school/Main.java) exécute un scénario prédéfini. Il n’y a ni menu interactif ni persistance : les données restent en mémoire pendant l’exécution.

## Installation et utilisation

Avec un JDK installé :

```bash
git clone https://github.com/john7440/School--Group--Java.git
cd School--Group--Java
javac -encoding UTF-8 -d out src/fr/fms/school/*.java
java -cp out fr.fms.school.Main
```

## Documentation

- [Spécifications de l’exercice](doc/specs.md)
- [Diagramme de classes](doc/DiagramClass.puml)
- [Diagramme de cas d’utilisation](doc/DiagramUseCase.puml)

Projet réalisé avec Rafael Da Silva, Rémi Campistron, Rafaël Ducasse et Théo Sarhane.
