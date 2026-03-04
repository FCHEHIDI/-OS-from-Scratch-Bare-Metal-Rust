# Projet 08 — Sécurité + Capability Model

## Contexte

Un OS sans modèle de sécurité c'est un château sans portes. Le **capability model**
est le modèle le plus solide théoriquement : au lieu de vérifier "qui tu es" (identité),
on vérifie "ce que tu possèdes" (un token non-forgeable). Utilisé par seL4 (le seul OS
formellement prouvé), Google Fuchsia, et de plus en plus dans les systèmes médicaux et automobiles.

Ce projet est le sommet du parcours. Il intègre tout ce qui précède sous une
politique de sécurité formalisée.

**Cible** : STM32F411 + tout le noyau des projets 01–07  
**Rôle** : Isolation complète, base certifiable IEC 62443 / DO-178C

---

## Objectifs du projet

1. Implémenter le **capability table** par processus
2. Implémenter le **capability transfer** : donner/déléguer une capability
3. Auditer tous les syscalls avec vérification de capability préalable
4. Implémenter **sandboxing** processus : un processus ne peut que ce que ses capabilities autorisent
5. Écrire les **preuves d'invariants** en commentaires formels (style TLA+ simplifié)
6. Valider avec un test d'attaque : processus sans capability tente accès → rejeté

---

## Spécifications techniques

### Capability

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct Capability {
    pub kind:    CapKind,
    pub object:  u32,       // ID de l'objet (PID, device handle, pipe ID...)
    pub rights:  CapRights, // READ | WRITE | EXEC | TRANSFER
}

bitflags! {
    pub struct CapRights: u8 {
        const READ     = 0b0001;
        const WRITE    = 0b0010;
        const EXEC     = 0b0100;
        const TRANSFER = 0b1000;
    }
}

pub enum CapKind {
    Memory(PhysAddr, usize),  // région mémoire
    Device(DeviceHandle),     // accès à un driver
    Process(u8),              // contrôle d'un processus
    IpcEndpoint(u8),          // endpoint de communication
}
```

### Capability Table

```rust
pub struct CapTable {
    caps: [Option<Capability>; MAX_CAPS_PER_PROCESS],
    count: usize,
}

impl CapTable {
    pub fn has(&self, kind: CapKind, rights: CapRights) -> bool;
    pub fn grant(&mut self, cap: Capability) -> bool;
    pub fn revoke(&mut self, kind: CapKind);
    /// Déléguer une capability à un autre processus (si TRANSFER autorisé)
    pub fn transfer(&mut self, cap: Capability, to: &mut CapTable) -> bool;
}
```

### Vérification syscall

```rust
// Chaque syscall commence par cette vérification
macro_rules! require_cap {
    ($table:expr, $kind:expr, $rights:expr) => {
        if !$table.has($kind, $rights) {
            return Err(SyscallError::PermissionDenied);
        }
    };
}

// Exemple : sys_write vérifie la capability Write sur le device
fn sys_write(pid: u8, handle: DeviceHandle, buf: &[u8]) -> Result<usize, SyscallError> {
    require_cap!(
        PROCESS_TABLE.get(pid).cap_table,
        CapKind::Device(handle),
        CapRights::WRITE
    );
    // ... écriture effective
}
```

### Invariants formels

```
// INVARIANT I1 : Un processus ne peut pas forger une capability
// INVARIANT I2 : TRANSFER ne peut déléguer que des droits qu'on possède (atténuation)
// INVARIANT I3 : Révocation d'une capability est immédiate et transitive
// INVARIANT I4 : Le noyau ne possède pas de capability — il est au-dessus du modèle
```

---

## Livrables attendus

- [ ] `src/security/capability.rs` : types + CapRights + CapKind
- [ ] `src/security/cap_table.rs` : table par processus + grant/revoke/transfer
- [ ] `src/security/audit.rs` : log de chaque tentative d'accès refusée
- [ ] Audit de tous les syscalls (macro `require_cap!` en place)
- [ ] Test d'attaque : processus sans WRITE tente sys_write → `PermissionDenied`
- [ ] Test transfer : délégation avec atténuation des droits validée
- [ ] Document `SECURITY.md` : liste des invariants et leur vérification

---

## Critères de qualité

- Zéro accès sans vérification de capability (audit statique par grep)
- Capability non-copiable sans `TRANSFER` (enforced par le type system Rust)
- Log d'audit persisté en flash (traçabilité IEC 62304)
- Test de régression : chaque invariant a son test dédié
- `SECURITY.md` référençable dans un dossier de certification
