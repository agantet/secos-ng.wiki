## Aperçu

secos-ng fournit un ensemble de fonctions, types, constantes qui peuvent être
utiles pour simplifier et factoriser l'écriture des développements à
effectuer dans les fichiers `tp.c`. Ci-dessous une liste de ces services
fournis.

## API Interfaçage avec Grub

Types utiles :

* `info_t` (mbi_t pointer)

Fonction utiles :

* `mbi_check_boot_loader(mbi_t*)`
* `mbi_get_opt(mbi_t*, module_t*, char*, mbi_opt_hdl_t, void*)`

## API Types génériques

| Type     | Description |
|----------|-------------|
|  `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `sint8_t`, `sint16_t`, `sint32_t`, `sint64_t`, `ulong_t`,`size_t`| Redéfinition des types classiques usuels |
|`string`   | char*        |
| offset_t | unsigned long |
| `raw16_t`, `raw32_t`, `raw64_t` | Unions permettant de décomposer une valeur en 32, 16 and 8 bits | 
| `fptr_t`, `fptr16_t`, `fptr32_t`, `fptr64_t`, `loc_t`, `buffer_t`, `arg_t` | Autres types |


| Fonction     | Description |
|----------|-------------|
| `offsetof(type,field)`, `__regparm__(_n_)`, `__unused__`, `__aligned(addr,val)  `, `__align(addr,val)  `, `__align_next(addr,val)`, `int_aligned(addr)      `, `int_align(addr)      `, `int_align_next(addr)  `, `long_aligned(addr)   `, `long_align(addr)      `, `long_align_next(addr) `, `__range_inc(_v,_s,_e)`, `__range_exc(_v,_s,_e)`, `range(_v,_s,_e)`, `mem_range(_a,_s,_e)` | Fonctions utiles, cf code source pour le détail |

## API Démarrage

Fichiers source :

* [include/start.h](include/start.h)
* [core/start.c](core/start.c)

| Fonction     | Description |
|----------|-------------|
|`start(mbi_t*)`|Point d'entrée, ou main, du noyau, qui initialise le contrôleur d'interruption (PIC), l'UART, une gestion succinte des interruptions, appelle la fonction tp() puis boucle à l'infini (avec le message "halted") |
|`tp()` | Dépend de ce que les élèves écrivent pour chaque TP :) |


## API Manipulations de registres x86 (GPR + CR)

### Registres généraux (GPR, General Purpose Registres)

Fichier source :

* [include/gpr.h](include/gpr.h)


| Constantes    | Description |
|----------|-------------|
|  `EFLAGS_CF_BIT`, `EFLAGS_PF_BIT`, `EFLAGS_AF_BIT`, `EFLAGS_ZF_BIT`, `EFLAGS_SF_BIT`, `EFLAGS_TF_BIT`, `EFLAGS_IF_BIT`, `EFLAGS_DF_BIT`, `EFLAGS_OF_BIT`, `EFLAGS_VM_BIT`, `EFLAGS_VIF_BIT`, `EFLAGS_VIP_BIT` | Position des flags dans le registre EFLAGS |
|  `EFLAGS_CF`, `EFLAGS_PF`, `EFLAGS_AF`, `EFLAGS_ZF`, `EFLAGS_SF`, `EFLAGS_TF`, `EFLAGS_IF`, `EFLAGS_DF`, `EFLAGS_OF`, `EFLAGS_VM`, `EFLAGS_VIF`, `EFLAGS_VIP` | Valeurs masque des flags dans le registre EFLAGS |

| Type     | Description |
|----------|-------------|
|`eflags_reg_t` | Union entre un `raw32_t` et un ensemble de fields représentant chaque flag qui compose le registre EFLAGS |
|`gpr_t` | Union d'un tableau de 8 `raw32_t` et des General purpose registers dans l'ordre suivant : eax, ecx, edx, ebx, esp, ebp, esi, edi |
|`gpr_ctx_t` | Union d'un tableau de 8 `raw32_t` et des General purpose registers dans l'ordre suivi par pusha : edi, esi, ebp, esp, ebx, edx, ecx, eax |

| Fonction     | Description |
|----------|-------------|
|`save_eflags(flags)`| Sauvergarde la valeur du registre EFLAGS dans la variable (mémoire) `flags` (pushf) |
|`load_eflags(flags)`| Charge le registre EFLAGS avec la valeur passée en paramètre dans la variable `flags` (popf) |
|`clear_eflags()`| Charge le registre EFLAGS avec la valeur 0 |
|`get_eflags()`| Retourne la valeur du registre EFLAGS (appel à `save_eflags`) |
|`get_reg(_r_)`| Fonction générique retournant la valeur du registre `_r_` (`uint32_t`) |
|`set_reg(_r_,_v_)`| Fonction générique  chargeant le registre `_r_` avec la valeur `_v_` |
|`get_eip()`| Retourne la valeur du registre EIP, pointeur d'intruction (`uint32_t`) |
|`get_esp()`| Retourne la valeur du registre ESP, haut de la pile (`uint32_t`) |
|`get_ebp()`| Retourne la valeur du registre EBP, base de la pile (`uint32_t`) |
|`set_edi(val)`| Charge le registre EDI avec la valeur `val` |
|`set_esp(val)`| Charge le registre ESP avec la valeur `val` |
|`set_ebp(val)`| Charge le registre EBP avec la valeur `val` |
|`set_rsp(val)`| Charge le registre RSP avec la valeur `val` |
|`set_rbp(val)`| Charge le registre RBP avec la valeur `val` |


### Registres de contrôle (CR, Control Registres)

Fichier source :

* [include/cr.h](include/cr.h)


| Constante     | Description |
|----------|-------------|
|  `CR0_PE_BIT`, `CR0_MP_BIT`, `CR0_EM_BIT`, `CR0_TS_BIT`, `CR0_ET_BIT`, `CR0_NE_BIT`, `CR0_WP_BIT`, `CR0_AM_BIT`, `CR0_NW_BIT`, `CR0_CD_BIT`, `CR0_PG_BIT` | Position des champs dans le registre CR0 |
| `CR0_PE`, `CR0_MP`, `CR0_EM`, `CR0_TS`, `CR0_ET`, `CR0_NE`, `CR0_WP`, `CR0_AM`, `CR0_NW`, `CR0_CD`, `CR0_PG`,  | Valeurs masque des champs dans le registre CR0 |
| `CR4_VME_BIT`, `CR4_PVI_BIT`, `CR4_TSD_BIT`, `CR4_DE_BIT`, `CR4_PSE_BIT`, `CR4_PAE_BIT`, `CR4_MCE_BIT`, `CR4_PGE_BIT`, `CR4_PCE_BIT`, `CR4_OSFXSR_BIT`, `CR4_OSXMMEXCPT_BIT`, `CR4_VMXE_BIT`, `CR4_SMXE_BIT`, `CR4_PCIDE_BIT`, `CR4_OSXSAVE_BIT`, `CR4_SMEP_BIT` |Position des champs dans le registre CR4 |
| `CR4_VME`, `CR4_PVI`, `CR4_TSD`, `CR4_DE`, `CR4_PSE`, `CR4_PAE`, `CR4_MCE`, `CR4_PGE`, `CR4_PCE`, `CR4_OSFXSR`, `CR4_OSXMMEXCPT`, `CR4_VMXE`, `CR4_SMXE`, `CR4_PCIDE`, `CR4_OSXSAVE`, `CR4_SMEP`| Valeurs masque des champs dans le registre CR4 |


| Type     | Description |
|----------|-------------|
| `cr0_reg_t` | Union entre un `raw32_t` et un ensemble de sous-ensembles de bits représentant les champs du registre CR0 |
| `cr3_reg_t` | Union entre un `raw32_t` et un ensemble de sous-ensembles de bits représentant les champs du registre CR3 |
| `cr4_reg_t` | Union entre un `raw32_t` et un ensemble de sous-ensembles de bits représentant les champs du registre CR4 |


| Fonction     | Description |
|----------|-------------|
| `get_cr(n)` | Retourne la valeur du registre de contrôle `n` (`uint32_t`) |
| `set_cr(n,r)` | Charge le registre de contrôle `n ` avec la valeur `r ` |
| `get_cr0() ` | Retourne la valeur du registre de contrôle CR0 (`uint32_t`) |
| `get_cr2() ` | Retourne la valeur du registre de contrôle CR2 (`uint32_t`) |
| `get_cr3() ` | Retourne la valeur du registre de contrôle CR3 (`uint32_t`) |
| `get_cr4() ` | Retourne la valeur du registre de contrôle CR4 (`uint32_t`) |
| `set_cr0(x)` | Charge le registre de contrôle CR0 avec la valeur `x ` |
| `set_cr2(x)` | Charge le registre de contrôle CR2 avec la valeur `x ` |
| `set_cr3(x)` | Charge le registre de contrôle CR3 avec la valeur `x ` |
| `set_cr4(x)` | Charge le registre de contrôle CR4 avec la valeur `x ` |


## API Interruptions et Exceptions

Fichiers source :

* [include/asm.h](include/asm.h)
* [include/intr.h](include/intr.h)
* [core/idt.s](core/idt.s)
* [core/intr.c](core/intr.c)
* [core/excp.c](core/excp.c)

| Constante     | Description |
|----------|-------------|
|`IDT_NR_DESC`| Nombre d'entrées dans l'IDT |
|`IDT_ISR_ALGN`| Alignement de la routine d'interruption |
|`NR_EXCP`| Nombre maximal d'interruptions de types "exception" |
|`DE_EXCP`, `DB_EXCP`, `NMI_EXCP`, `BP_EXCP`, `OF_EXCP`, `BR_EXCP`, `UD_EXCP`, `NM_EXCP`, `MO_EXCP`, `MF_EXCP`, `MC_EXCP`, `XF_EXCP`| Numéro d'exceptions (avec empilement d'un code d'erreur par le CPU à l'occurence de l'exception) |
|`DF_EXCP`,`TS_EXCP`,`NP_EXCP`,`SS_EXCP`,`GP_EXCP`,`PF_EXCP`,`AC_EXCP`| Numéro d'exceptions (sans empilement d'un code d'erreur par le CPU à l'occurence de l'exception) |
| `BIOS_VIDEO_INTERRUPT`, `BIOS_DISK_INTERRUPT`, `BIOS_MISC_INTERRUPT`, `BIOS_KBD_INTERRUPT`, `BIOS_BOOT_INTERRUPT`, `BIOS_GET_SMAP`, `BIOS_SMAP_ID`, `BIOS_SMAP_ERROR`, `BIOS_GET_EXT_MEM_32`, `BIOS_GET_EXT_MEM`, `BIOS_DISABLE_A20`, `BIOS_ENABLE_A20`, `BIOS_STATUS_A20`, `BIOS_SUPPORT_A20`, `BIOS_GET_BIG_MEM`, `BIOS_OLD_GET_EXT_MEM` | Constantes relatives à la gestion du BIOS |

| Type     | Description |
|----------|-------------|
|`idt_reg_t`| Structure décrivant le format du registre système IDTR |
|`int_desc_t`| Union entre un `raw64_t` et une structure décrivant le format du descripteur d'interruption |
|`cpu_ctx_t`| Structure décrivant le format du contexte empilé par le CPU au moment de l'occurence d'une interruption (nr, err, eip, cs, eflags, esp, ss) |
|`int_ctx_t`| Structure décrivant le format d'un contexte d'interruption (contexte CPU + contexte GPR contruit par le noyau logiciellement)  |
|`excp_err_code_t`| Union entre un `raw32_t`, `sl_err_t` et `pf_err_t` | 
|`sl_err_t`| Union entre un `raw32_t` et une structure décrivant le format du code d'erreur sélecteur | 
|`pf_err_t`| Union entre un `raw32_t` et une structure décrivant le format du code d'erreur de type faute de page (#PF) | 


| Variable Globale | Description |
|----------|-------------|
| `static int_desc_t IDT[IDT_NR_DESC]` | Tableau de 256 descripteurs d'interruption, représentant l'IDT du noyau |
| `static char* exception_names[]` | Tableau de chaînes de caractère décrivant le nom de chaque exception, indexées par numéro d'exception |

| Fonction     | Description |
|----------|-------------|
|`force_interrupts_on()`| STI |
|`force_interrupts_off()`| CLI |
|`halt()`| CLI + HLT |
|`is_interrupts_enabled()`| Retourne non nul si le flag IF de EFLAGS est à 1, nul sinon |
|`disable_interrupts(flags)`| Sauvegarde la valeur du registre EFLAGS dans la variable `flags` avant d'exécuter STI |
|`enable_interrupts(flags)`| Sauvegarde la valeur du registre EFLAGS dans la variable `flags` avant d'exécuter CLI |
|`restore_interrupts(flags)`| Recharge le registre EFLAGS avec la valeur `flags` |
|`get_idtr(aLocation)`| Sauvegarde la valeur du registre IDTR dans la variable `aLocation` (mémoire) |
|`set_idtr(val)`| Charge le registre IDTR avec la valeur `val`|
|`build_int_desc(_dsc_, _cs_, _isr_) `| Construit un nouveau descripteur d'interruption avec le sélecteur CS et l'adresse du handler de la routine de traitement de l'interruption `_isr` et le stocke dans la variable `_dsc_` |
|`intr_init()`| Initialise une IDT par défaut avec des descripteurs pointants sur idt_trampoline[i] pour chaque exception |
|`idt_trampoline` | En fonction du type d'interruption (et d'exception), aligne la pile (avec un faux code d'erreur si besoin) avant d'appeler `idt_common` |
|`idt_common` | Sauvegarde les registres généraux (pusha) et appelle le handler d'interruption `intr_hdlr`|
|`intr_hdlr(int_ctx_t*)`| Affiche des informations de debug (contexte à l'arrivée de l'interruption) ; puis appelle `excp_hdlr` s'il s'agit d'une exception, ne fait rien sinon |
|`excp_hdlr(struct interrupt_context*)`| Affiche le nom de l'exception puis, si l'exception est de type PF ou GP, affiche des informations de debug supplémentaires de debug (provenant du code d'erreur) | 
|`is_contributory_exception(_e_)`| Retourne une valeur non nulle si le numéro d'exception est égal à GP, NP ou TS | 
|`is_triple_fault(_e_)`| Retourne une valeur non nulle si le numéro d'exception est égal à celui du triple fault | 



## API Segmentation

## API Pagination

## API affichage de logs (debug + string)

## Autre 

* gestion des I/O
* gestion du PIC
* gestion de l'UART



