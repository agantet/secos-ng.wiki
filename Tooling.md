## Dépendences et installation

L'environnement de déploiement s'appuyant sur QEMU, il est nécessaire
d'installer les paquets suivants :

```bash
bash$ sudo apt-get install qemu-system-x86 qemu-kvm gcc-multilib make git
bash$ git clone https://github.com/agantet/secos-ng
```


## Makefiles et répertoire "utils"

Au sein d'un répertoire TP, les Makefiles ont le format suivant :

```
include ../utils/config.mk
objects += tp.o
include ../utils/rules.mk
```

En particulier :

* `tp.o` est l'objet correspondant aux développements à réaliser dans `tp.c`,
  implémentant notamment la fonction `tp()`
* [`utils/config.mk`](https://github.com/agantet/secos-ng/blob/main/utils/config.mk) est un fichier décrivant un ensemble de paramètres de
  configuration relatifs au linkage, à l'assemblage, à la compilation et au
  lancement (avec ou sans debug) du noyau.
* [`utils/rules.mk`](https://github.com/agantet/secos-ng/blob/main/utils/rules.mk) est le fichier définissant l'ensemble des directives supportées : 

|Directive | Description |
|-|-|
|`make all` | Compile l'ensemble des fichiers source en un binaire (ELF-like) |
|`make clean` | Supprime les résultats intermédiaires et finaux générés par la compilation |
|`make qemu` | Démarre l'exécution d'une VM QEMU avec Grub comme bootloader, et secos-ng comme noyau |
|`make debug` | Démarre l'exécution de la VM QEMU avec serveur GDB en plus |

Les sections ci-après détaillent le principe de fonctionnement, la
configuration par défaut et l'utilisation de ces directives.


## Compilation : `make all` et `make clean`

### Principe

La directive `make all` se base sur les outils gcc, as et ld pour assembler,
linker et compiler, depuis du code source C/ASM, un binaire unique contenant
l'ensemble du code du système d'exploitation de secos-ng (noyau et
éventuelles applications) :

![secos-ng-compil](./img/secos-ng-compil.png)
Notamment, les objets et binaires suivants sont créés à la compilation :

```
kernel/entry.o 
kernel/start.o 
kernel/print.o 
kernel/uart.o   
kernel/pic.o    
kernel/intr.o   
kernel/idt.o 
kernel/excp.o   
kernel/stack.o
tpX/tp.o
tpX/kernel.elf
```

L'intérêt de ces outils est qu'ils possèdent les options adéquates pour
produire un ELF dont les sections sont "personnalisées" pour répondre au
binaire attendu : un binaire démarrable par un bootloader comme Grub. Les
sections ci-dessous résument les options utilisées par défaut, définies dans
[`utils/config.mk`](https://github.com/agantet/secos-ng/blob/main/utils/config.mk).


### Options de compilation

| Option par défaut | Signification |
|-|-|
|`-m32` | Force à produire un binaire pour l'architecture x86 32 bits |
| `-g` | Force à produire un binaire avec les symboles de debug |
| `-fno-pic`| Désactive la fonctionnalité de génération de "position-independent code", à proscrire pour secos-ng |
|`-Wall -W -Werror`| Définit le niveau de logs de warning |
|` -nostdlib -nostdinc -ffreestanding -fms-extensions -fno-stack-protector` | Force GCC à ne PAS utiliser les librairies standard linux (cela n'aurait aucun sens, on est en train de compiler un noyau avec des propres libs :) |
|`-pipe`| Force à utiliser des pipes plutôt que des fichiers temporaires lors de la compilation |
|`-mno-mmx -mno-sse -mno-sse2 -mno-sse3 -mno-ssse3 -mno-sse4.1 -mno-sse4.2 -mno-sse4 -mno-avx -mno-avx2 -mno-aes -mno-pclmul -mno-fsgsbase -mno-rdrnd -mno-f16c -mno-fma -mno-sse4a -mno-fma4 -mno-xop -mno-lwp -mno-3dnow -mno-popcnt -mno-abm -mno-bmi -mno-bmi2 -mno-lzcnt -mno-tbm`| Restreint l'ensemble d'instructions x86 32bits à celui sans extension |

### Options de linkage

| Option par défaut | Signification |
|-|-|
|`-melf_i386`| Définit le format de sortie (ELF, x86, 32 bits) |
|`--warn-common` | Définit le niveau de warnings (common) |
| `--no-check-sections` | Désactive le check des sections usuelles d'un ELF |
| `-n`| Désactive l'alignement des sections sur une page et le linkage vers des bibliothèques partagées |
|`--gc-sections -T $(LDSCRIPT)` | Specifie le script de linkage à utiliser ([`/util/linker.lds`](https://github.com/agantet/secos-ng/blob/main/utils/linker.lds) dans notre cas) |



### Exemple d'utilisation

Pour démarrer le noyau d'un TP en particulier, il suffit de recompiler le
noyau (`make`), puis de le lancer avec `make qemu`. Par exemple pour le `tp0` :

```bash
$ cd tp0
$ make clean all
    AS    ../kernel/core/entry.s
    CC    ../kernel/core/start.c
    CC    ../kernel/core/print.c
    CC    ../kernel/core/uart.c
    CC    ../kernel/core/pic.c
    CC    tp.c
    LD    kernel.elf
```

## Exécution (make qemu)

### Principe

La VM démarre sur une disquette "grub.floppy" qui contient le
bootloader grub. Celui-ci est configuré pour charger le fichier `kernel.elf`
depuis le disque dur "HDD0". Le fichier `kernel.elf` est notre noyau d'OS, il
se trouve dans le répertoire de TP courant.

QEMU va alors démarrer une VM équipée d'un processeur x86 32 bits et de 128MB
de RAM. Au lancement, le terminal courant va être utilisé par le mode monitor
de QEMU et va afficher des messages de logs. Pour quitter (et stopper la VM),
utiliser la séquence **\<ctrl-a\> \<x\>**.

Pour accéder au "monitor" de QEMU, utiliser la séquence **\<ctrl-a\>**
puis **\<c\>** puis **\<enter\>**. Cela va afficher :

```bash
QEMU 2.xx.yy monitor - type 'help' for more information
(qemu)
```

Par défaut, le port série de la VM est redirigé dans votre terminal(stdio). La
VM ne dispose pas d'affichage graphique. Pour rebasculer dans l'affichage des
logs envoyées sur le port série, tapez de nouveau la
séquence **\<ctrl-a\> \<c\> \<enter\>**. Le monitor est multiplexé avec le
port série sur stdio.

Pour quitter QEMU en mode monitor : **q**.  

### Options QEMU

| Option par défaut | Signification |
|-|-|
|`-boot a` | Démarrer sur un disque floppy |
|`-drive media=disk,format=raw,if=floppy,file=../utils/grub.floppy`|Définition du disque Floppy|
|`-nographic` | Désactive le support graphique (gestion de l'écran non supportée par secos-ng) |
|`-cpu host` | Définit le modèle de CPU (émulé par QEMU) à utiliser |
|`-drive media=disk,format=raw,if=ide,index=0,file=fat:rw:.`| Définition du disque dur |
|`-serial mon:stdio` | Redirige le port série sur un device de l'hôte (terminal, stdio) |
|`-d int,pcall,cpu_reset,unimp,guest_errors` | Active les logs (pour certains items) |

### Exemple d'utilisation

```bash
$ make qemu
hit <ctl+a> <h> <enter>, for Qemu help
vvfat . chs 1024,16,63

secos-a241db6-59e4545 (c) Airbus
kernel mem [0x302010 - 0x303820]
```

Pour accéder au "monitor" de QEMU, utiliser la séquence **\<ctrl-a\>**
puis **\<c\>** puis **\<enter\>**. Cela va afficher :

```bash
QEMU 2.xx.yy monitor - type 'help' for more information
(qemu)
```

Par défaut, le port série de la VM est redirigé dans votre terminal(stdio). La
VM ne dispose pas d'affichage graphique. Pour rebasculer dans l'affichage des
logs envoyées sur le port série, tapez de nouveau la
séquence **\<ctrl-a\> \<c\> \<enter\>**. Le monitor est multiplexé avec le
port série sur stdio.

Pour quitter QEMU en mode monitor : **q**.

## Exécution en mode debug (make debug)

### Principe

Si le monitor de QEMU est utile car permet d'inspecter et debugger la machine
virtuelle, les fonctionnalités sont cependant limitées. L'option '-s -S' de
QEMU permet de lancer, en plus de ce monitor, un serveur GDB, et ordonne à
QEMU de bloquer le CPU tant qu'un client GDB n'est pas connecté.

### Exemple de session GDB

```bash
$ gdb kernel.elf
GNU gdb (Ubuntu 8.0.1-0ubuntu1) 8.0.1
[...]
Reading symbols from kernel.elf...done.

(gdb) target remote :1234
Remote debugging using :1234
0x0000fff0 in ?? ()

(gdb) b tp
Breakpoint 1 at 0x304481: file tp.c, line 98.
(gdb) c
Continuing.

Breakpoint 1, tp () at tp.c:98
98	{
(gdb) x/i $pc
=> 0x304481 <tp>:	push   %ebp
```

Le noyau est toujours compilé avec les symboles de debug, mais il est
recommandé de mettre des breakpoints à des adresses d'instructions précises
surtout lors de l'utilisation de l'assembleur "in-line".

Désassembler le binaire "kernel.elf" pour retrouver les adresses des
instructions sur lequelles installer des breakpoints, soit depuis GDB
("disassemble") soit à l'aide votre désassembleur préféré. Par exemple :

```bash
(gdb) disassemble tp
Dump of assembler code for function tp:
=> 0x00304482 <+0>:	push   %ebp
   0x00304483 <+1>:	mov    %esp,%ebp
   0x00304485 <+3>:	call   0x3049cd <__x86.get_pc_thunk.ax>
   0x0030448a <+8>:	add    $0x892,%eax
   0x0030448f <+13>:	call   0x30414d <init_gdt>
   0x00304494 <+18>:	call   0x304447 <test_user>
   0x00304499 <+23>:	nop
   0x0030449a <+24>:	pop    %ebp
   0x0030449b <+25>:	ret
End of assembler dump.

(gdb) b *tp+25
```

Pour quitter GDB, éviter de taper "q", car cela terminerait la session GDB et
tuerait QEMU. Il est préférable de se détacher à l'aide de la
commande "detach" et ensuite de quitter gdb avec <ctrl-d>, afin de permettre
à QEMU de continuer son exécution et de décider ou non de l'arrêter par la
suite: <ctrl-a> <x>.

il est également possible de créer des petits scripts GDB lancés
automatiquement grâce à l'option '-x' sur la ligne de commande de GDB.

```bash
$ cat gdbrc
target remote :1234
display /i $pc
b tp
c

$ gdb -x gdbrc kernel.elf
[...]
0x0000fff0 in ?? ()
Breakpoint 1 at 0x304482: file tp.c, line 98.

Breakpoint 1, tp () at tp.c:98
98	{
1: x/i $pc
=> 0x304482 <tp>:	push   %ebp
(gdb)
```

GBB se connecte tout seul à QEMU, automatise l'affichage de l'instruction
courante à chaque évènement, installe un breakpoint sur la fonction "tp" et
dit à QEMU de continuer son exécution.

Dès qu'on atteint "tp", GDB nous affiche l'instruction courante et nous donne
la main.

Le contrôle du Monitor de QEMU est toujours possible malgré la connexion GDB.
Dans le terminal de QEMU, il est toujours possible de taper <ctrl-a> <c>
<enter>:

```bash
QEMU 2.10.1 monitor - type 'help' for more information
(qemu) info registers
EAX=00000023 EBX=00304dcc ECX=00304e80 EDX=00000022
ESI=0002bfc2 EDI=0002bfc3 EBP=00302008 ESP=00301fec
EIP=0030452c EFL=00000006 [-----P-] CPL=0 II=0 A20=1 SMM=0 HLT=0
ES =0010 00000000 ffffffff 00cf9300 DPL=0 DS   [-WA]
CS =0008 00000000 ffffffff 00cf9a00 DPL=0 CS32 [-R-]
SS =0010 00000000 ffffffff 00cf9300 DPL=0 DS   [-WA]
DS =0010 00000000 ffffffff 00cf9300 DPL=0 DS   [-WA]
FS =0010 00000000 ffffffff 00cf9300 DPL=0 DS   [-WA]
GS =0010 00000000 ffffffff 00cf9300 DPL=0 DS   [-WA]
LDT=0000 00000000 0000ffff 00008200 DPL=0 LDT
TR =0000 00000000 0000ffff 00008b00 DPL=0 TSS32-busy
GDT=     00008f8c 00000027
IDT=     00305280 000007ff
CR0=00000011 CR2=00000000 CR3=00000000 CR4=00000000
DR0=00000000 DR1=00000000 DR2=00000000 DR3=00000000
DR6=ffff0ff0 DR7=00000400
EFER=0000000000000000
FCW=037f FSW=0000 [ST=0] FTW=00 MXCSR=00001f80
FPR0=0000000000000000 0000 FPR1=0000000000000000 0000
FPR2=0000000000000000 0000 FPR3=0000000000000000 0000
FPR4=0000000000000000 0000 FPR5=0000000000000000 0000
FPR6=0000000000000000 0000 FPR7=0000000000000000 0000
XMM00=00000000000000000000000000000000 XMM01=00000000000000000000000000000000
XMM02=00000000000000000000000000000000 XMM03=00000000000000000000000000000000
XMM04=00000000000000000000000000000000 XMM05=00000000000000000000000000000000
XMM06=00000000000000000000000000000000 XMM07=00000000000000000000000000000000
```

On peut constater que la définition des registres systèmes est beaucoup plus détaillée avec le Monitor.