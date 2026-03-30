# CPU Test Report


**Subject:** Rapport des tests du CPU


---

## 1. Résumé

Le rapport détaille la composition du CPU 4 bits ainsi que la vérification étape par étape de l'architecture. Les tests valident le fonctionnement de l'unité arithmétique et logique (ALU), les opérations de lecture/écriture du banc de registres et les indicateurs d'état (N flag et Z flag).

### Tableau des codes d'opération
Sur la base de l'analyse du signal, les codes d'opération ALU sont :

| OPCode | Opération | Action | N° test |
| :--- | :--- | :--- | :--- |
| **00** | **ADD** | $A + B$ | Test i |
| **01** | **SUB** | $A - B$ | Test ii, iii, iv |
| **10** | **AND** | $A \land B$ | Test 2-i |
| **11** | **OR** | $A \lor B$ | Test 2-ii |

---

## 2. Composition du CPU

### Le décodeur 2 vers 4
* Il s'agit d'un décodeur 2 entrées vers 4 sorties classique

![Décodeur](image-1.png)

---

### Le full Adder 1 bit

* Un full addeur 1 bits est composé de trois inputs, les valeurs A et B ainsi que la Carry in (un potentielle retenue d'un calcul précédent par exemple), il permet d'additionner deux bits et données en sortie son resultat sur 1 bits avec une potentielle carry out.

![Full adder 1 bit](image.png)

---

### Le full Addeur 4 bits
* Un full addeur 4 bits est composé de `4` full addeur 1 bits reliés ensemble par la carry out d'un vers la carry in de l'autre. Il permet ici d'additioner deux nombres de 4 bits et de rentre son résultat sur 4 bits plus la potentielle carry out.

* De plus, dans ce full adder j'ai rajouté une entrée `AddOrSub` qui me permet de choisir manuellement si je fais une addition ou une soustraction. Soustraction manifesté par le fait d'inverser la valeur de B sur chacun de ses bits. On a aussi la gestion du Z flag (soustraction égale à zéro) qui renvoie 1 quand tous les bits du résultat sont nuls ainsi qu'un N flag (résultat d'une soustraction négative) qui est le résultat de la carry out quand on fait une soustraction, 1 si positif et 0 si négatif (principe du complément à deux).

* Exemple d'addition de 2 + 1  

![full adder 4 bits addition](image-2.png) 

<bre>

* Exemple d'addition de 2 - 1

![full adder 4 bits soustraction](image-3.png)

---

### L'Arithmetical and Logical Unit (ALU)

* L'ALU est notre bloc permettant de faire toutes les actions que l'on décide entre addition (+), soustraction (-), ET logique ($ \land $) et le OU logique ($ \lor $).

* Le principe est 'simple', on effectue les 4 actions ensemble et ensuite on choisi ensuite selon l'entrée `Operateur` et un Démultipleur la valeur de l'action a renvoyé. Il est composé du bloc arithmetique qui s'occupe de l'addition et de la soustraction et du bloc logique qui permet d'appliquer à deux valeurs le ET ou OU logique. On a aussi comme sortie le Z flag et N flag pour la soustraction. 


![ALU](image-5.png)

---

### Le banc de registre

* Nous avons ici un banc de registre, notre mémoire. Tout d'abord nous avons un décodeur pour sélectionner sur quel registre nous allons effectuer notre action. L'entrée `Enable` nous permet de choisir d'écrire ou non dans le registre. L'entrée `Data_in` indique la valeur à ajouté dans le registre sélectionné. La `clock` actualise les actions et permet de les effectuées. Les entrées `Register_A` et `Register_B` permettent de sélectionner quels sont les valeurs de registre à rentre en sortie grâce à deux multiplexeurs. 

![register](image-4.png)

---

### Le CPU

* Le CPU est composé d'un full addeur 4 bits pour effectuer les 4 actions précédemment citées et du banc de registres pour écrire des valeurs dans des registres et effectuer des actions sur les valeurs des registres. 

* On a plusieurs entrées qui permettent de gérer manuellement toutes les étapes du CPU notamment `Register_W` pour indiquer dans quel registre nous allons écrire, `Data_IN` la valeur à écrire, `Write_or_Calcul` qui nous laisse le choix entre écrire une valeur manuellement  ou d'écrire le résultat sortant de l'ALU, `Enable` & `Clock` font exactement pareil que le banc de registre, l'entrée `OpCode` nous permet de choisir l'action a effectuée et `Sel_Reg_A` et `Sel_Reg_B` nous permet de choisir quel est le registre A et quel le registre B

* J'ai rajouté les entrées `ReadOrCalcA` et `ReadOrCalcB` à des multiplexeurs pour décider si je veux lire les valeurs du registres A et/ou B ou d'envoyer les valeurs dans l'ALU

![CPU](image-6.png)

---

## 3. Analyse détaillée des tests

### Test i : Vérification de l'addition
**Objectif :** Vérifier l'addition ($2 + 5$).

#### **t0 : Chargement du registre A**
* **Action :** Écrire la valeur `2` (`0010`) dans le registre `0` (`00`).
* **État :** Register_W = `00`, Data_IN = `0010`, Write_Or_Calcul = `0`, Sel_Reg_A = `00`, Enable = `1`, Activer la clock
* **Résultat :** Output_A devient `0010`.

#### **t1 : Chargement le registre B**
* **Action :** Écrire la valeur `5` (`0101`) dans le registre `01`.
* **État :** Register_W = `01`, Data_IN = `0101`, Write_Or_Calcul = `0`, Sel_Reg_B = `01`, Enable = `1`, Activer la clock
* **Résultat :** Output_B devient `0101`.

#### **t2 : Exécution de l'opération ALU**
* **Action :** Écrire la valeur `2` + `5` (`0111`) dans le registre `10`.
* **État :** Register_W = `10`, Write_Or_Calcul = `1`, Sel_Reg_B = `10`, Enable = `1`, ReadOrCalcA = `1`, ReadOrCalcB = `1`, OpCode = `00` Activer la clock
* **Résultat :** Registre `10` devient `0111`.


---

### Test ii: Vérification de la soustraction
**Objectif :** Vérifier l'addition ($5 - 2$).

#### **t0 : Chargement du registre A**
* **Action :** Écrire la valeur `5` (`0101`) dans le registre `0` (`00`).
* **État :** Register_W = `00`, Data_IN = `0101`, Write_Or_Calcul = `0`, Sel_Reg_A = `00`, Enable = `1`, Activer la clock
* **Résultat :** Output_A devient `0101`.

#### **t1 : Chargement le registre B**
* **Action :** Écrire la valeur `2` (`0010`) dans le registre `01`.
* **État :** Register_W = `01`, Data_IN = `0010`, Write_Or_Calcul = `0`, Sel_Reg_B = `01`, Enable = `1`, Activer la clock
* **Résultat :** Output_B devient `0010`.

#### **t2 : Exécution de l'opération ALU**
* **Action :** Écrire la valeur `5` - `2` (`0011`) dans le registre `10`.
* **État :** Register_W = `10`, Write_Or_Calcul = `1`, Sel_Reg_B = `10`, Enable = `1`, ReadOrCalcA = `1`, ReadOrCalcB = `1`, OpCode = `01`, Activer la clock
* **Résultat :** Registre `10` devient `0011`.

---

### Test iii: Vérification de la soustraction avec Z Flag
**Objectif :** Vérifier l'addition ($2 - 2$) et le Z flag.

#### **t0 : Chargement du registre A**
* **Action :** Écrire la valeur `2` (`0010`) dans le registre `0` (`00`).
* **État :** Register_W = `00`, Data_IN = `0010`, Write_Or_Calcul = `0`, Sel_Reg_A = `00`, Enable = `1`, Activer la clock
* **Résultat :** Output_A devient `0010`.

#### **t1 : Chargement le registre B**
* **Action :** Écrire la valeur `2` (`0010`) dans le registre `01`.
* **État :** Register_W = `01`, Data_IN = `0010`, Write_Or_Calcul = `0`, Sel_Reg_B = `01`, Enable = `1`, Activer la clock
* **Résultat :** Output_B devient `0010`.

#### **t2 : Exécution de l'opération ALU**
* **Action :** Écrire la valeur `2` - `2` (`0000`) dans le registre `10`.
* **État :** Register_W = `10`, Write_Or_Calcul = `1`, Sel_Reg_B = `10`, Enable = `1`, ReadOrCalcA = `1`, ReadOrCalcB = `1`, OpCode = `01`, Activer la clock
* **Résultat :** Registre `10` devient `0000` et Z Flag s'allume.

---



### Test iv: Vérification de la soustraction avec N Flag
**Objectif :** Vérifier l'addition ($2 - 3$) et le N flag

#### **t0 : Chargement du registre A**
* **Action :** Écrire la valeur `2` (`0010`) dans le registre `0` (`00`).
* **État :** Register_W = `00`, Data_IN = `0010`, Write_Or_Calcul = `0`, Sel_Reg_A = `00`, Enable = `1`, Activer la clock
* **Résultat :** Output_A devient `0010`.

#### **t1 : Chargement le registre B**
* **Action :** Écrire la valeur `3` (`0011`) dans le registre `01`.
* **État :** Register_W = `01`, Data_IN = `0011`, Write_Or_Calcul = `0`, Sel_Reg_B = `01`, Enable = `1`, Activer la clock
* **Résultat :** Output_B devient `0011`.

#### **t2 : Exécution de l'opération ALU**
* **Action :** Écrire la valeur `2` - `3` (`1111`) dans le registre `10`.
* **État :** Register_W = `10`, Write_Or_Calcul = `1`, Sel_Reg_B = `10`, Enable = `1`, ReadOrCalcA = `1`, ReadOrCalcB = `1`, OpCode = `01`, Activer la clock
* **Résultat :** Registre `10` devient `1111` et N Flag s'allume.

---

### Test 2 i: Vérification ET logique
**Objectif :** Vérifier le ET logique entre ($5 \land 3$).

#### **t0 : Chargement du registre A**
* **Action :** Écrire la valeur `5` (`0101`) dans le registre `0` (`00`).
* **État :** Register_W = `00`, Data_IN = `0101`, Write_Or_Calcul = `0`, Sel_Reg_A = `00`, Enable = `1`, Activer la clock
* **Résultat :** Output_A devient `0101`.

#### **t1 : Chargement le registre B**
* **Action :** Écrire la valeur `3` (`0011`) dans le registre `01`.
* **État :** Register_W = `01`, Data_IN = `0011`, Write_Or_Calcul = `0`, Sel_Reg_B = `01`, Enable = `1`, Activer la clock
* **Résultat :** Output_B devient `0011`.

#### **t2 : Exécution de l'opération ALU**
* **Action :** Écrire la valeur ($5 \land 3$) (`0001`) dans le registre `10`.
* **État :** Register_W = `10`, Write_Or_Calcul = `1`, Sel_Reg_B = `10`, Enable = `1`, ReadOrCalcA = `1`, ReadOrCalcB = `1`, OpCode = `01`, Activer la clock
* **Résultat :** Registre `10` devient `0001`.

---
### Test 2 ii: Vérification OU logique
**Objectif :** Vérifier le OU logique entre ($5 \lor 3$).

#### **t0 : Chargement du registre A**
* **Action :** Écrire la valeur `5` (`0101`) dans le registre `0` (`00`).
* **État :** Register_W = `00`, Data_IN = `0101`, Write_Or_Calcul = `0`, Sel_Reg_A = `00`, Enable = `1`, Activer la clock
* **Résultat :** Output_A devient `0101`.

#### **t1 : Chargement le registre B**
* **Action :** Écrire la valeur `3` (`0011`) dans le registre `01`.
* **État :** Register_W = `01`, Data_IN = `0011`, Write_Or_Calcul = `0`, Sel_Reg_B = `01`, Enable = `1`, Activer la clock
* **Résultat :** Output_B devient `0011`.

#### **t2 : Exécution de l'opération ALU**
* **Action :** Écrire la valeur ($5 \lor 3$) (`0111`) dans le registre `10`.
* **État :** Register_W = `10`, Write_Or_Calcul = `1`, Sel_Reg_B = `10`, Enable = `1`, ReadOrCalcA = `1`, ReadOrCalcB = `1`, OpCode = `01`, Activer la clock
* **Résultat :** Registre `10` devient `0111`.
