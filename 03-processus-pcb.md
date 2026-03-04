# Projet 03 — Modèle de processus + PCB

## Contexte

Un processus c'est l'unité d'isolation d'un OS. Chaque processus a son propre espace mémoire,
ses propres registres, son propre état. Le PCB (Process Control Block) c'est la "carte d'identité"
d'un processus — ce que le noyau mémorise pour pouvoir interrompre et reprendre un processus
à tout moment, comme si rien ne s'était passé.

**Cible** : STM32F411 — Cortex-M4  
**Environnement** : `#![no_std]`, RTIC v2 comme base d'interruptions  
**Rôle** : Fondation sur laquelle le scheduler s'appuie

---

## Objectifs du projet

1. Définir la structure **PCB** complète : registres, pile, état, priorité
2. Implémenter la **sauvegarde/restauration de contexte** (context switch)
3. Implémenter une **table de processus** statique (max 8 processus)
4. Implémenter les **états de processus** : Ready, Running, Blocked, Zombie
5. Valider le context switch avec deux tâches alternantes

---

## Spécifications techniques

### Process Control Block

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
pub enum ProcessState {
    Ready,
    Running,
    Blocked { reason: BlockReason },
    Zombie  { exit_code: i32 },
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum BlockReason {
    Sleep(u32),       // tick de réveil
    WaitingIpc,       // attend un message
    WaitingChild,     // attend fin d'un fils
}

#[repr(C)]
pub struct ProcessContext {
    // Registres sauvegardés par software (Cortex-M4)
    pub r4:  u32, pub r5:  u32, pub r6:  u32, pub r7:  u32,
    pub r8:  u32, pub r9:  u32, pub r10: u32, pub r11: u32,
    pub lr:  u32, // EXC_RETURN
}

pub struct Pcb {
    pub pid:       u8,
    pub state:     ProcessState,
    pub priority:  u8,              // 0 = haute priorité
    pub context:   ProcessContext,
    pub stack_ptr: *mut u32,        // SP sauvegardé
    pub stack:     [u32; 512],      // pile dédiée 2Ko
    pub name:      [u8; 16],        // debug
}
```

### Table de processus

```rust
pub struct ProcessTable {
    processes:   [Option<Pcb>; MAX_PROCESSES],
    current_pid: Option<u8>,
    count:       usize,
}

impl ProcessTable {
    pub fn spawn(&mut self, entry: fn(), priority: u8, name: &[u8]) -> Option<u8>;
    pub fn get_current(&self) -> Option<&Pcb>;
    pub fn get_mut(&mut self, pid: u8) -> Option<&mut Pcb>;
    pub fn kill(&mut self, pid: u8);
}
```

### Context switch (assembly inline)

```rust
/// Sauvegarde r4-r11 + LR sur la pile du processus sortant
/// Restaure r4-r11 + LR depuis la pile du processus entrant
#[naked]
unsafe extern "C" fn context_switch(old_sp: *mut *mut u32, new_sp: *mut u32) {
    core::arch::naked_asm!(
        "push {{r4-r11, lr}}",
        "str  sp, [r0]",
        "mov  sp, r1",
        "pop  {{r4-r11, lr}}",
        "bx   lr",
    );
}
```

---

## Livrables attendus

- [ ] `src/process/pcb.rs` : PCB + états + transitions
- [ ] `src/process/table.rs` : table statique MAX_PROCESSES
- [ ] `src/process/context.rs` : context switch assembleur documented
- [ ] Test : spawn 2 processus, context switch manuel, vérifier registres restaurés
- [ ] Test : transition d'états (Ready → Running → Blocked → Ready)

---

## Critères de qualité

- Context switch documenté registre par registre (référence Cortex-M4 TRM)
- Débordement de pile détecté (stack canary ou MPU guard page)
- Aucune donnée d'un processus accessible depuis un autre (validé par test)
- `defmt` trace chaque spawn/kill/switch pour debugging
