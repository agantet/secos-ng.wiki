Bienvenue sur le wiki de secos-ng !

## Introduction

Ce wiki a pour objectif de détailler :
* La philosophie et l'[architecture du projet](Architecture.md) secos-ng
* [Les fonctionnalités noyau déjà fournies (API kernel)](./API.md)
* La [chaîne d'outillage](./Tooling.md) permettant de compiler une version de noyau pour chaque TP, de faire s'exécuter ce noyau dans un émulateur (QEMU) et de profiter de moyen de debogages que cet émulateur fournit (monitor, serveur GDB)
* Quelques ressources utiles sur des questions plus génériques, externes au projet, tel que les options de compilation, l'usage de QEMU, etc.


## Pré-requis techniques

Le squelette de code de SECOS est écrit en C, assembleur x86, et comporte
quelques utilisations d'assembleur "inline". Il est donc **recommandé de
savoir lire et programmer en C et assembleur x86.** Compiler un programme
avec GCC et savoir configurer des Makefiles également.

Pour plus de documentation sur l'assembleur en ligne GCC :

 - https://www.ibiblio.org/gferg/ldp/GCC-Inline-Assembly-HOWTO.html
 - https://locklessinc.com/articles/gcc_asm/
 - https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html

Il peut également être utile de savoir utiliser les outils suivants :
`objdump`, `readelf`.

## Dépendences et installation

L'environnement de déploiement s'appuyant sur QEMU, il est nécessaire
d'installer les paquets suivants :

```bash
bash$ sudo apt-get install qemu-system-x86 qemu-kvm gcc-multilib make git
bash$ git clone https://github.com/agantet/secos-ng
```