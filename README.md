# OS from Scratch — Bare-Metal Rust
![-OS-from-Scratch-Bare-Metal-Rust](sagessedetessels.png)

Collection de projets pour construire un système d'exploitation minimaliste en Rust `no_std`,
progressivement, depuis la gestion mémoire jusqu'à un noyau multi-processus sécurisé.

Chaque fichier `.md` est un brief de projet autonome : contexte, objectifs, spécifications
techniques, livrables attendus et critères de qualité.

Conçu pour s'appuyer sur [Rust-Bare-Metal-Suite](https://github.com/FCHEHIDI/Rust-Bare-Metal-Suite).

---

## Prérequis

Avoir complété ou compris :
- `02-bootloader-minimal` — reset handler, linker script, mémoire
- `03-rtic-scheduler` — interruptions, contexte, priorités
- `04-protocole-custom` — `no_std`, buffers statiques, Rust ownership

---

## Structure

| Fichier | Sujet | Niveau | Dépendances |
|---------|-------|--------|-------------|
| [01-allocateur-memoire.md](01-allocateur-memoire.md) | Allocateur mémoire bump + free list | Fondation | — |
| [02-paging-mmu.md](02-paging-mmu.md) | Pagination + MMU ARMv7 | Fondation | 01 |
| [03-processus-pcb.md](03-processus-pcb.md) | Modèle de processus + PCB | Intermédiaire | 01, 02 |
| [04-scheduler-preemptif.md](04-scheduler-preemptif.md) | Scheduler préemptif round-robin + priorités | Intermédiaire | 03 |
| [05-ipc-syscall.md](05-ipc-syscall.md) | Syscalls + IPC (pipes, messages) | Intermédiaire | 03, 04 |
| [06-vfs-drivers.md](06-vfs-drivers.md) | VFS + modèle de drivers | Avancé | 04, 05 |
| [07-reseau-minimal.md](07-reseau-minimal.md) | Stack réseau TCP/IP minimale | Avancé | 05, 06 |
| [08-securite-capabilities.md](08-securite-capabilities.md) | Isolation processus + capability model | Expert | 01–07 |

---

## Stack commune

```toml
# Cargo.toml
[profile.release]
opt-level = "s"
lto = true
panic = "abort"
```

```
rustup target add thumbv7em-none-eabihf
cargo install probe-rs-tools
cargo install flip-link
```

Toolchain : `nightly` requis pour inline assembly et features unstable  
Debugging : `probe-rs` + `defmt` + `defmt-rtt`  
Cible : STM32F411 (512K Flash, 128K RAM) — extensible x86_64 bare-metal

---

## Philosophie de développement

Chaque projet :
1. Tient dans un seul `git commit` atomique par livrable
2. Valide avec des tests unitaires sur trames / structures statiques
3. Ne dépend jamais d'un OS hôte (pas de `std`, pas de `libc`)
4. Documente chaque invariant de sécurité mémoire

---

Généré le 04/03/2026 — FCHEHIDI × GitHub Copilot
