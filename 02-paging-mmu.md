# Projet 02 — Pagination + MMU ARMv7

## Contexte

La pagination c'est le mécanisme qui permet à chaque processus de croire qu'il possède
toute la mémoire, alors qu'il n'en a qu'une fraction. La MMU (Memory Management Unit)
traduit chaque adresse virtuelle en adresse physique à chaque accès mémoire — en hardware,
transparent pour le code. Sans MMU, un processus bugué peut corrompre le noyau.

**Cible** : STM32F411 — ARMv7-M (Cortex-M4, MPU mais pas MMU complète)  
**Alternative x86** : possible en QEMU pour avoir une vraie MMU x86_64  
**Rôle** : Isolation mémoire entre processus et noyau

---

## Objectifs du projet

1. Comprendre et configurer la **MPU ARMv7-M** (8 régions)
2. Implémenter un **gestionnaire de pages** : allocation/libération de frames 4Ko
3. Implémenter un **page table walker** simplifié
4. Configurer les **permissions par région** : RO, RW, XN (no-execute)
5. Déclencher un **MemManage fault** sur accès illégal et le gérer proprement

---

## Spécifications techniques

### Régions MPU ARMv7-M

```rust
pub struct MpuRegion {
    pub base_addr:   u32,       // aligné sur la taille
    pub size:        MpuSize,   // 32B minimum, puissance de 2
    pub permissions: MpuPerms,  // RO / RW / XN
    pub enabled:     bool,
}

pub enum MpuSize {
    Size4K  = 0b01011,
    Size8K  = 0b01100,
    Size32K = 0b01110,
    Size64K = 0b01111,
    // ...
}

pub enum MpuPerms {
    KernelRwUserNone = 0b001,
    KernelRwUserRo   = 0b010,
    KernelRwUserRw   = 0b011,
    ReadOnly         = 0b110,
}
```

### Gestionnaire de frames

```rust
pub struct FrameAllocator {
    bitmap: [u64; 32],   // 32×64 = 2048 frames × 4Ko = 8 Mo adressable
}

impl FrameAllocator {
    pub fn alloc_frame(&mut self) -> Option<PhysAddr>;
    pub fn free_frame(&mut self, addr: PhysAddr);
    pub fn used_frames(&self) -> usize;
}
```

### Handler MemManage fault

```rust
#[exception]
unsafe fn MemoryManagement() {
    let mmfar = read_volatile(0xE000ED34 as *const u32); // adresse fautive
    panic!("MemManage fault @ {:#010x}", mmfar);
}
```

---

## Livrables attendus

- [ ] `src/mmu/mpu.rs` : configuration MPU + 8 régions
- [ ] `src/mmu/frame_alloc.rs` : bitmap allocateur de frames
- [ ] `src/mmu/mod.rs` : interface publique
- [ ] Test : accès à une région protégée → MemManage fault capturé
- [ ] Test : 3 régions concurrentes sans collision

---

## Critères de qualité

- Registres MPU documentés avec référence au ARM TRM (Technical Reference Manual)
- Fault handler affiche adresse fautive via `defmt`
- Aucune région kernel accessible en écriture depuis userspace
- Tests de régression sur les permissions (RO ne devient jamais RW silencieusement)
