# Analyse de l’APK UnCrackable Level 2 — Recherche du secret natif

---

## But de ce TP

Ce TP explore l’analyse d’une application Android distribuée sous forme d’**APK**. L’objectif est de comprendre comment une application peut masquer sa logique critique en la déléguant à du code **natif** (bibliothèques `.so`), puis comment retrouver ce qui est vérifié en combinant analyse Java et rétro-ingénierie du binaire.

L’étude est réalisée **sans recopier** le style d’un autre document : le texte de ce rapport est reformulé et structuré à partir des observations.

---

## Outils utilisés

| Outil | Rôle |
|---|---|
| Android Emulator (Pixel 3, API 28) | Exécuter l’application et observer le comportement |
| ADB | Installer l’APK sur l’émulateur |
| JADX | Décompiler le code Java et retrouver le flux d’appel |
| Ghidra | Analyser le code natif contenu dans la bibliothèque |
| PowerShell | Extraire et manipuler les fichiers de l’APK |
| Python | Scripts auxiliaires (au besoin) |

---

## Étape 1 — Installation et test de base

L’APK est déployé dans l’émulateur via **ADB** :

```bash
adb install uncrackable2.apk
```

À l’ouverture, l’interface propose un champ de saisie et un bouton **VERIFY**. Aucun indice officiel n’indique la longueur ou le format attendu du secret.

---

## Étape 2 — Observation en cas d’entrée incorrecte

Avant toute analyse, une saisie volontairement fausse est testée (ex. `test`) afin de confirmer que la vérification se fait bien en arrière-plan.

Résultat typique observé :

```text
Nope...
That's not it. Try again.
```

Cela signifie que la comparaison avec une valeur de référence existe réellement, et que l’objectif est de remonter vers cette valeur.

---

## Étape 3 — Décompilation avec JADX

L’APK est ensuite ouvert dans **JADX**.

On repère la classe principale **`MainActivity`** et la méthode liée au bouton **VERIFY** :

```java
public void verify(View view)
```

Dans cette méthode, la valeur saisie est récupérée via le champ texte, puis envoyée à un objet chargé de la validation :

- récupération du texte :

```java
String string = ((EditText) findViewById(R.id.edit_text)).getText().toString();
```

- délégation à la méthode interne :

```java
this.m.a(string);
```

Comme la validation n’est pas codée directement dans `MainActivity`, il faut chercher dans les classes utilitaires.

---

## Étape 4 — Mise au jour de `CodeCheck`

En parcourant les classes, on identifie `CodeCheck` :

```java
package sg.vantagepoint.uncrackable2;

public class CodeCheck {
    private native boolean bar(byte[] bArr);

    public boolean a(String str) {
        return bar(str.getBytes());
    }
}
```

Trois points importants :

1. `bar()` est déclarée **native** → l’implémentation est dans un fichier compilé (`.so`).
2. La chaîne saisie est convertie en bytes via `getBytes()`.
3. La logique de comparaison se trouve donc hors du code Java décompilable directement.

---

## Étape 5 — Extraction de la bibliothèque native

Un APK est un ZIP renommé. On peut donc l’extraire pour accéder aux bibliothèques natives.

```powershell
Expand-Archive uncrackable2.zip -DestinationPath uncrackable_12
```

On inspecte ensuite la structure interne, notamment `lib`, puis la variante d’architecture compatible avec l’émulateur :

```text
uncrackable_12/lib/x86/libfoo.so
```

Le fichier retenu pour l’analyse est donc :

- `uncrackable_12/lib/x86/libfoo.so`

---

## Étape 6 — Analyse dans Ghidra

La bibliothèque `libfoo.so` est importée dans **Ghidra**.

En suivant la convention JNI, on trouve aisément la fonction associée à la méthode Java `bar()`. Dans ce cas, le point d’entrée recherché correspond à :

```text
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
```

C’est cette fonction qui est exécutée au moment où l’utilisateur clique sur **VERIFY**.

---

## Étape 7 — Lecture du pseudo-code et révélation du secret

Le pseudo-code généré par Ghidra met en évidence une chaîne stockée en dur dans le binaire.

On repère notamment une copie de valeur vers un buffer local puis une comparaison de type `strncmp`, ce qui indique une égalité sur un nombre précis d’octets.

La chaîne secrète apparaît alors directement dans l’analyse :

```text
Thanks for all the fish
```

---

## Étape 8 — Validation du résultat dans l’émulateur

La chaîne récupérée est saisie dans l’application puis validée via **VERIFY**.

Résultat attendu :

```text
Success!
This is the correct secret.
```

Le secret déduit par analyse statique correspond bien au comportement observé.

---

## Résultat

Le secret attendu pour **UnCrackable Level 2** est :

```
Thanks for all the fish
```

---

## Bilan

Ce laboratoire montre comment certaines applications Android protègent leur logique critique en déportant la vérification vers du code natif compilé. En rétro-ingénierie, cette protection n’empêche pas forcément l’analyse :

- la liaison JNI rend la fonction cible identifiable,
- le décompilateur produit un pseudo-code exploitable,
- et la comparaison révèle la valeur attendue.

---

## Auteur

**lina haoufadi**

