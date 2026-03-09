# TP Programmation dynamique par réflexion



## 📋 Description

Ce TP porte sur la création d'une application Java utilisant la **réflexion** (`java.lang.reflect`) pour instancier dynamiquement des classes, injecter des dépendances et invoquer des méthodes — sans configuration statique. Les implémentations des interfaces `IDao` et `IMetier` sont chargées à l'exécution depuis un **fichier de configuration externe**.

---

## 🎯 Objectifs

- Comprendre le principe de l'**injection de dépendances**
- Utiliser la **réflexion Java** (`Class.forName`, `newInstance`, `getDeclaredMethod`)
- Charger dynamiquement des classes depuis un fichier de configuration
- Découpler les couches métier et données via des interfaces


```

## 📁 Fichier de configuration

Le fichier `config.txt` contient les noms complets des classes à instancier :

implementations.DaoImpl
implementations.MetierImpl


> L'ordre est important : la première ligne désigne l'implémentation de `IDao`, la seconde celle de `IMetier`.

---

## 🔍 Mécanisme de réflexion
```java
// Lecture du fichier de config
BufferedReader br = new BufferedReader(new FileReader("config.txt"));

// Chargement dynamique de IDao
String daoClassName = br.readLine();
Class<?> daoClass = Class.forName(daoClassName);
IDao dao = (IDao) daoClass.newInstance();

// Chargement dynamique de IMetier
String metierClassName = br.readLine();
Class<?> metierClass = Class.forName(metierClassName);
IMetier metier = (IMetier) metierClass.newInstance();

// Injection de la dépendance
Method setDao = metierClass.getDeclaredMethod("setDao", IDao.class);
setDao.invoke(metier, dao);

// Appel du calcul
System.out.println("Résultat : " + metier.calcul());
```
## 🔄 Changer d'implémentation

| `config.txt` | Valeur DAO | Opération Métier | Résultat |
|---|---|---|---|
| `DaoImpl` + `MetierImpl` | 333.99 | × 6 | **2003.94** |
| `DaoImpl2` + `MetierImpl2` | 887.6 | × 9 | **7988.40** |
---
## Version 1 de "Config.txt" : 
<img width="1330" height="432" alt="1" src="https://github.com/user-attachments/assets/c06f96fc-efa7-4f80-9549-e255fc3107ee" />

## Version 2 de "Config.txt" :
<img width="1326" height="407" alt="2" src="https://github.com/user-attachments/assets/ec30b634-aa15-4c9c-8b28-a82a322c6e71" />




## 📚 Concepts clés

| Concept | Description |
|---|---|
| `Class.forName(String)` | Charge une classe par son nom complet |
| `newInstance()` | Instancie la classe (constructeur vide requis) |
| `getDeclaredMethod()` | Récupère une méthode par réflexion |
| `invoke()` | Invoque la méthode sur une instance |
| Couplage faible | Les couches communiquent uniquement via les interfaces |

---

