## Vue d'ensemble du projet

Le projet `secos-ng` fournit une base de code noyau, en C et assembleur,
contenant l'implémentation de quelques composants de base tels que : 

* `printf` / `debug` pour pouvoir afficher des messages sur le port série
* `memcpy`, `memset`, ...
* L'accès aux structures multiboot de Grub
* Les structures matérielles du mode protégé pour x86 : GDT/IDT/LDT,
  descripteurs, sélecteurs, tables de pages, PTE/PDE, TSS, registres de
  contrôle (CR), registres de flags, etc.

Ces fonctionnalités sont implémentées dans le répertoire [kernel](https://github.com/agantet/secos-ng/tree/main/kernel) et sont représentées
par la partie "code existant" dans le schéma ci-dessous.

![secos-ng-archi](./img/secos-ng-archi.png)


Le but est alors de compléter cette base de code afin d'obtenir un système
d'exploitation composé d'un noyau et de deux applications utilisateur. On
peut en particulier constater qu'il manque plusieurs fonctionnalités
essentielles que l'on attend un noyau de système d'exploitation, comme par
exemple la gestion de la mémoire ou la configuration de la gestion des
interruptions, des appels systèmes, la définition de niveaux de privilèges.
Pour cela, le code de SECOS est organisé de la façon suivante :

```bash
$ cd secos-ng ; ls
kernel  README  tp0  tp1  tp2  tp3  tp4  tp5  tp_exam  utils
```

Chaque répertoire `tpX` possède le squelette de code et l'environnement
nécessaire pour créer un noyau incluant de plus en plus de fonctionnalités
bas niveau :

* [`tp0`](https://github.com/agantet/secos-ng/tree/main/tp0) : Démarrage
* [`tp1`](https://github.com/agantet/secos-ng/tree/main/tp1) : Segmentation
* [`tp2`](https://github.com/agantet/secos-ng/tree/main/tp2) : Interruptions et exceptions
* [`tp3`](https://github.com/agantet/secos-ng/tree/main/tp3) : Niveau de privilèges
* [`tp4`](https://github.com/agantet/secos-ng/tree/main/tp4) : Pagination
* [`tp5`](https://github.com/agantet/secos-ng/tree/main/tp5) : Appels systèmes
* [`tp_exam`](./tp_exam/README.md) : OS complet comportant 2 applications

Dans chacun des répertoires, le fichier `README.md` contient l'énoncé, et le
fichier `tp.c` est celui dans lequel les développements sont attendus. Les TP
sont à résoudre dans l'ordre.

A chaque étape, l'accent est mis sur le bon usage des fonctionnalités offertes
par la plateforme matérielle x86 pour garantir certaines propriétés,
courantes, de sécurité (ségrégation mémoire entre applications ou entre le
noyau et le monde utilisateur, mise en place de mémoire partagée, zones
non-exécutables, etc.).

**Note : une question est marquée d'une `*` indique que le code rédigé pour
  y répondre peut à nouveau servir dans la suite des TP, voire pour le TP
  exam.**

## Ressources

[Commencer à développer ->](https://github.com/agantet/secos-ng/tree/main/tp0)

[Découvrir la chaîne d'outillage ->](./Tooling)

[Découvrir l'API ->](./API)

[Retour ->](./Home)