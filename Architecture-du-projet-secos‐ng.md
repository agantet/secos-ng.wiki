## Vue d'ensemble

TODO schéma


## Arborescence

Le code de SECOS est organisé de la façon suivante :

```bash
$ cd secos-ng ; ls
kernel  README  tp0  tp1  tp2  tp3  tp4  tp5  tp_exam  utils
```

`kernel` contient l'implémentation de quelques composants de base tels que : 

* `printf` / `debug` pour pouvoir afficher des messages sur le port série
* `memcpy`, `memset`, ...
* L'accès aux structures multiboot de Grub
* Les structures matérielles du mode protégé pour x86 : GDT/IDT/LDT,
  descripteurs, sélecteurs, tables de pages, PTE/PDE, TSS, registres de
  contrôle (CR), registres de flags, etc.

Note : `kernel/include` contient notamment des définitions de structures
utilisant des bitfields permettant d'accéder facilement aux champs des
structures matérielles sans avoir à faire de masques ou décallages, utiles
dès le `tp0`.

 Le noyau est simpliste. Il démarre en mode protégé en 32 bits grâce à Grub. A
 ce titre, il accède à la mémoire physique directement sans pagination. Le
 mode protégé a été partiellement initialisé par Grub, mais il faudra, au fil
 des TPs, le configurer petit à petit. Chaque répertoire `tpX` possède le
 squelette de code et l'environnement nécessaire pour créer un noyau incluant
 de plus en plus de fonctionnalités bas niveau :

* [`tp0`](../tp0/README.md) : Démarrage
* [`tp1`](./tp1/README.md) : Segmentation
* [`tp2`](./tp2/README.md) : Interruptions et exceptions
* [`tp3`](./tp3/README.md) : Niveau de privilèges
* [`tp4`](./tp4/README.md) : Pagination
* [`tp5`](./tp5/README.md) : Appels systèmes
* [`tp_exam`](./tp_exam/README.md) : OS complet comportant 2 applications

## Contributions élèves

Dans chacun des répertoires, le fichier `README.md` contient l'énoncé, et le
fichier `tp.c` est celui dans lequel les développements sont attendus. Note :
Il n'est pas nécessaire de modifier l'environnement de compilation ni les
autres fichiers du noyau.

**Note : si une question est marquée d'une `*`, c'est que le code rédigé pour
  y répondre peut à nouveau servir dans la suite des TP, voire pour le TP
  exam.**