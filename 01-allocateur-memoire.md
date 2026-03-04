# Projet 01 — Allocateur mémoire bare-metal

## Contexte

Avant tout processus, avant tout scheduler, il faut répondre à une question fondamentale :
**où met-on les données ?** Un OS sans allocateur c'est un OS qui ne peut rien créer dynamiquement.
On implémente deux stratégies classiques en `no_std` : le bump allocator (ultra-simple, O(1))
et la free list (réutilisation de la mémoire libérée).

**Cible** : STM32F411 — 128 Ko SRAM  
**Environnement** : `#![no_std]` `#![no_main]`, pas de `alloc` externe  
**Rôle** : Fondation mémoire de tout le reste du noyau

---

## Objectifs du projet

1. Implémenter un **bump allocator** : linéaire, O(1) alloc, pas de free réel
2. Implémenter une **free list** : blocs chaînés, alloc/free O(n)
3. Implémenter un **alignement configurable** (4B, 8B, 16B)
4. Exposer une interface `Allocator` trait-compatible
5. Valider avec des tests unitaires sur des scénarios alloc/free/fragmentation

---

## Spécifications techniques

### Heap statique

```rust
// Zone mémoire dédiée au heap — placée par le linker script
#[link_section = ".heap"]
static mut HEAP: [u8; 32 * 1024] = [0u8; 32 * 1024]; // 32 Ko
```

### Structure principale

```rust
pub struct BumpAllocator {
    heap_start: usize,
    heap_end:   usize,
    next:       usize,   // prochain octet libre
    allocations: usize,  // compteur d'allocations actives
}

pub struct FreeListAllocator {
    heap_start: usize,
    heap_end:   usize,
    free_list:  *mut FreeBlock,
}

#[repr(C)]
struct FreeBlock {
    size: usize,
    next: *mut FreeBlock,
}
```

### Interface commune

```rust
pub trait KernelAllocator {
    /// Alloue `size` octets alignés sur `align` — None si OOM
    fn alloc(&mut self, size: usize, align: usize) -> Option<*mut u8>;
    /// Libère un bloc — no-op sur BumpAllocator
    unsafe fn dealloc(&mut self, ptr: *mut u8, size: usize);
    /// Mémoire disponible restante
    fn free_bytes(&self) -> usize;
}
```

### Alignement

```rust
/// Arrondi supérieur à l'alignement demandé
fn align_up(addr: usize, align: usize) -> usize {
    (addr + align - 1) & !(align - 1)
}
```

---

## Livrables attendus

- [ ] `src/allocator/bump.rs` : BumpAllocator + tests
- [ ] `src/allocator/free_list.rs` : FreeListAllocator + tests
- [ ] `src/allocator/mod.rs` : trait `KernelAllocator` + re-exports
- [ ] Tests : alloc simple, alloc alignée, OOM, double free (panic attendu)
- [ ] Mesure : nombre d'octets de fragmentation sur scénario de référence

---

## Critères de qualité

- Aucun `unsafe` non documenté — chaque bloc `unsafe` commente son invariant
- OOM retourne `None`, jamais de panic silencieux
- Tests sur scénarios de fragmentation connus
- Benchmark : temps d'allocation bump < 10 cycles horloge
