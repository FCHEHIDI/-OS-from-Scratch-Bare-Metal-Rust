# Projet 05 — Syscalls + IPC

## Contexte

Les processus ne doivent pas accéder directement au hardware ou à la mémoire noyau.
Ils passent par des **syscalls** (appels système) — une trappe contrôlée vers le noyau.
L'IPC (Inter-Process Communication) permet aux processus de se parler sans partager
de mémoire : pipes pour les flux de données, messages pour les échanges discrets.

**Cible** : STM32F411 — SVC (SuperVisor Call) instruction ARM  
**Environnement** : `#![no_std]`, base des projets 01–04  
**Rôle** : Interface entre userspace et noyau

---

## Objectifs du projet

1. Implémenter la **table de syscalls** via `SVC` (instruction `svc #N`)
2. Implémenter `sys_sleep`, `sys_exit`, `sys_getpid`
3. Implémenter un **pipe** : buffer circulaire entre 2 processus
4. Implémenter une **boîte aux lettres** (mailbox) : messages typés
5. Valider avec un producteur/consommateur via pipe

---

## Spécifications techniques

### Mécanisme SVC

```rust
// Côté userspace — déclenche une exception SVC
#[inline(always)]
pub fn syscall(number: u32, arg0: u32, arg1: u32) -> u32 {
    let result;
    unsafe {
        core::arch::asm!(
            "svc #0",
            in("r7")  number,
            in("r0")  arg0,
            in("r1")  arg1,
            lateout("r0") result,
        );
    }
    result
}

// Côté noyau — handler SVC
#[exception]
unsafe fn SVCall() {
    let frame = get_exception_frame();
    let number = frame.r7;
    let result = SYSCALL_TABLE.dispatch(number, frame.r0, frame.r1);
    frame.r0 = result;
}
```

### Table de syscalls

```rust
pub enum Syscall {
    Exit     = 0,
    Sleep    = 1,
    GetPid   = 2,
    PipeSend = 3,
    PipeRecv = 4,
    MsgSend  = 5,
    MsgRecv  = 6,
}
```

### Pipe

```rust
pub struct Pipe {
    buf:   [u8; 256],
    read:  usize,
    write: usize,
    len:   usize,
}

impl Pipe {
    pub fn write(&mut self, data: &[u8]) -> usize;       // retourne octets écrits
    pub fn read(&mut self, buf: &mut [u8]) -> usize;     // retourne octets lus
    pub fn is_empty(&self) -> bool;
    pub fn is_full(&self) -> bool;
}
```

### Mailbox

```rust
#[derive(Clone, Copy)]
pub struct Message {
    pub from:    u8,
    pub kind:    MessageKind,
    pub payload: [u8; 12],
}

pub enum MessageKind {
    Data, Signal, Error,
}

pub struct Mailbox {
    queue: [Option<Message>; 8],
    head:  usize,
    tail:  usize,
}
```

---

## Livrables attendus

- [ ] `src/syscall/table.rs` : dispatch + validation des numéros
- [ ] `src/syscall/handlers.rs` : implémentation exit/sleep/getpid
- [ ] `src/ipc/pipe.rs` : buffer circulaire + tests
- [ ] `src/ipc/mailbox.rs` : file de messages + tests
- [ ] Test : producteur envoie 100 octets via pipe, consommateur reçoit exactement 100
- [ ] Test : syscall invalide → SIGILL (pas de crash noyau)

---

## Critères de qualité

- Validation de chaque argument syscall avant l'entrée en mode noyau
- Un processus ne peut lire que dans ses propres pipes/mailboxes
- Pipe plein → write bloque le producteur (via scheduler)
- SVC handler ne fait pas de travail lourd (délègue au scheduler)
