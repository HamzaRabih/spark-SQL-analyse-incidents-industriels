# 🚀 TP Spark SQL – Analyse des incidents industriels

Ce projet illustre l’utilisation de Spark SQL avec Java pour analyser des données issues d’un fichier CSV contenant les incidents d’une entreprise industrielle.
L’application est pensée pour s’exécuter localement, mais elle peut également être déployée sur un cluster Spark (ex. via Docker).

---
## 🎯 Objectifs du TP

À partir du fichier incidents.csv, l’application doit permettre de :

 1. Compter le nombre d’incidents par service.
 2. Identifier les deux années ayant enregistré le plus d’incidents.

### Exercice
[énoncé_d'exercice_TP_spark_sql.pdf](%C3%A9nonc%C3%A9_d%27exercice_TP_spark_sql.pdf)

### 🗂️ Structure des données :
```csv
Id,titre,description,service,date
1,Panne serveur,Serveur crashé,IT,2023-03-15
2,Fuite d'eau,Canalisation percée,Maintenance,2022-06-20
...
```
## 📦 Organisation du projet
TP_SparkSQL/

    ├── src/
    
    │   └── main/java/ServiceIncidents.java
    
    ├── incidents.csv
    
    ├── pom.xml

## 🔧 Stack technique
- Langage : Java 11+

- Framework : Apache Spark 3.5.5

- Module : Spark SQL

- Build Tool : Maven

## 📸 Résultats attendus
- Nombre d’incidents par service (IT, Maintenance, etc.)
![Terminal output](images/1.png)

- Top 2 des années les plus critiques (par ex. : 2023 et 2022)
![Terminal output](images/2.png)

---
## ✍️ Réalisé par
#### Hamz RABIH - TP Big Data- Spark SQL- Master II-BDCC- ENSET
