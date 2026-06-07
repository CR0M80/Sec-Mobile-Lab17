# Sec-Mobile-Lab17
# LAB 17 : Cracker OWASP Uncrackable Android Level 3

## 1. Objectifs de l’étude

Ce travail a pour but d’explorer les techniques avancées de rétro-ingénierie appliquées à une application Android protégée.  
Les objectifs principaux incluent :

- Analyse et modification d’une application Android (DEX / Smali)
- Étude d’une bibliothèque native (.so)
- Identification et contournement de mécanismes de protection (anti-debug, anti-Frida, anti-root)
- Utilisation d’outils de debug bas niveau (GDB)
- Analyse de transformations XOR sur des données binaires
- Extraction d’un secret caché dans une logique obfusquée

Les outils utilisés sont exclusivement open-source :
Android Studio (émulateur), Ghidra, apktool, JADX.

---

## 2. Préparation de l’environnement

Plusieurs outils ont été installés et configurés afin de mettre en place un environnement de reverse engineering :

- Android Studio pour l’émulation Android (API 30+ recommandé, architecture ARM64/x86_64)
- Ghidra pour l’analyse statique des bibliothèques natives
- JADX-GUI pour la lecture du code Java décompilé
- apktool pour la décompilation et recompilation des APK
- Python 3 pour les scripts de décodage

Une application de test (UnCrackable-Level3.apk) a ensuite été installée sur l’émulateur afin de servir de cible d’analyse.

---

## 3. Analyse statique de l’application

L’APK a été ouvert avec JADX afin d’observer sa structure logique côté Java.

### Observations principales

- La classe principale contient une fonction de validation utilisateur
- Une méthode dédiée vérifie l’intégrité de l’application (root, modification, debug)
- Une bibliothèque native est chargée dynamiquement via `System.loadLibrary`

Il apparaît clairement que la logique critique n’est pas entièrement implémentée en Java, mais déléguée à du code natif.

---

## 4. Décompilation et modification de l’APK

L’APK a été extrait avec apktool afin d’obtenir une structure modifiable incluant les fichiers Smali et les bibliothèques natives.

```bash
apktool d UnCrackable-Level3.apk -o uncrackable3
```
<img width="790" height="236" alt="image" src="https://github.com/user-attachments/assets/d18653f3-b7be-4f63-aa20-9f836eced92f" />

<img width="1113" height="414" alt="image" src="https://github.com/user-attachments/assets/53c994ec-832e-4df7-a7f9-c1a457e00113" />

### Modification de la logique Smali

Le code responsable de la détection de modification ou de root a été identifié dans la méthode d’initialisation.

L’analyse montre une séquence de vérifications multiples (root, intégrité, debug).

Afin de neutraliser ces contrôles, le flux d’exécution a été modifié pour empêcher l’affichage du message d’erreur et forcer la continuité normale de l’application.

Résultat :

* Suppression du bloc de détection
* Désactivation du comportement bloquant
* Application fonctionnelle après reconstruction

---

## 5. Analyse de la bibliothèque native

La partie critique du challenge est déplacée dans une bibliothèque compilée (.so), chargée au runtime.

### Découverte de la fonction principale

Dans Ghidra, une fonction JNI liée à la validation du code utilisateur a été identifiée.
Cette fonction redirige vers une routine native complexe contenant une forte obfuscation.

---

## 6. Étude de la logique obfusquée

L’analyse du pseudo-code révèle :

* Structures répétitives artificielles
* Allocations mémoire inutiles
* Chaînes de calcul inutilisées (LCG)
* Construction de structures chaînées sans impact fonctionnel direct

Ces éléments sont caractéristiques d’une obfuscation visant à rendre l’analyse statique difficile.
<img width="820" height="661" alt="image" src="https://github.com/user-attachments/assets/3eec5132-5a7e-4f65-90a5-81c8d1843ead" />

---

## 7. Extraction de la donnée utile

En se concentrant uniquement sur la fin de la fonction native, une zone mémoire contenant des constantes importantes a été identifiée.

Ces valeurs correspondent à une clé encodée stockée sous forme binaire.

La clé est structurée sur 24 octets et nécessite un traitement supplémentaire pour être interprétée correctement.

---

## 8. Analyse du flux de données

L’analyse du flux montre que :

* Une comparaison est effectuée octet par octet
* L’entrée utilisateur est transformée avant validation
* Une condition de taille stricte est imposée
* Toute différence entraîne un échec immédiat

Ainsi, la logique critique repose uniquement sur la comparaison finale du buffer, et non sur les blocs obfusqués intermédiaires.

---

## 9. Décodage de la clé

La valeur extraite est encodée et nécessite une opération XOR avec une clé statique.

Un script Python a été utilisé pour effectuer la reconstruction :

```python
encoded = bytes.fromhex("1d0811130f1749150d0003195a1d1315080e5a0017081314")
xor_key = b"pizzapizzapizzapizzapizzapizza"

secret = bytes(a ^ b for a, b in zip(encoded, xor_key))
print(secret.decode())
```

Résultat obtenu :

```
making owasp great again
```
<img width="232" height="98" alt="image" src="https://github.com/user-attachments/assets/d54eb63e-9e14-482d-9f00-02457920cece" />

---

## 10. Résultat final

En injectant la clé obtenue dans l’application, le message de validation apparaît, confirmant la réussite du challenge.

<img width="844" height="778" alt="image" src="https://github.com/user-attachments/assets/5c575302-fbbd-4909-9d7d-787e1649eea7" />

---

## 11. Conclusion

Ce travail met en évidence plusieurs techniques avancées utilisées dans les applications sécurisées :

* Externalisation de la logique critique dans des bibliothèques natives
* Obfuscation volontaire pour compliquer l’analyse statique
* Vérification byte-by-byte des entrées utilisateur
* Encodage XOR comme mécanisme de protection simple mais efficace

L’analyse démontre également que malgré un niveau élevé d’obfuscation, la logique fonctionnelle reste toujours récupérable en suivant le flux de données réel plutôt que la structure du code.

---
