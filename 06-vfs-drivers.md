# Projet 06 — VFS + Modèle de drivers

## Contexte

"Tout est fichier" — la philosophie Unix. Un capteur, un port série, une zone flash :
tous accessibles via `open/read/write/close`. Le VFS (Virtual FileSystem) est la couche
d'abstraction qui unifie tous ces accès derrière une interface commune. Les drivers
implémentent cette interface pour chaque périphérique concret.

**Cible** : STM32F411 — UART, SPI Flash (W25Q), GPIO  
**Environnement** : `#![no_std]`, base des projets 01–05  
**Rôle** : Abstraction matérielle unifiée

---

## Objectifs du projet

1. Définir le **trait `Device`** : `read`, `write`, `ioctl`, `poll`
2. Implémenter le **device registry** : table de 16 devices max
3. Implémenter un **driver UART** comme device `/dev/uart0`
4. Implémenter un **driver RAM disk** : fichiers en mémoire statique
5. Implémenter un **path resolver** minimal : `/dev/uart0` → device handle

---

## Spécifications techniques

### Trait Device

```rust
pub trait Device: Send {
    fn read(&mut self, buf: &mut [u8]) -> Result<usize, DeviceError>;
    fn write(&mut self, buf: &[u8])    -> Result<usize, DeviceError>;
    fn ioctl(&mut self, cmd: u32, arg: u32) -> Result<u32, DeviceError>;
    fn poll(&self) -> DeviceStatus;    // Ready / Busy / Error
}

pub enum DeviceError {
    NotReady, Timeout, OverRun, InvalidArg, PermissionDenied,
}

pub struct DeviceStatus {
    pub readable:  bool,
    pub writable:  bool,
    pub error:     bool,
}
```

### Registry

```rust
pub struct DeviceRegistry {
    entries: [Option<DeviceEntry>; MAX_DEVICES],
    count:   usize,
}

pub struct DeviceEntry {
    pub name:   [u8; 16],    // "/dev/uart0\0..."
    pub device: &'static mut dyn Device,
    pub flags:  DeviceFlags, // READ | WRITE | EXCLUSIVE
}

impl DeviceRegistry {
    pub fn register(&mut self, name: &[u8], dev: &'static mut dyn Device) -> bool;
    pub fn open(&mut self, name: &[u8]) -> Option<DeviceHandle>;
    pub fn get_mut(&mut self, handle: DeviceHandle) -> Option<&mut dyn Device>;
}
```

### Driver UART

```rust
pub struct UartDevice {
    uart: Uart2,         // HAL bas niveau
    rx_buf: [u8; 256],
    rx_head: usize,
    rx_tail: usize,
}

impl Device for UartDevice {
    fn read(&mut self, buf: &mut [u8])  -> Result<usize, DeviceError> { /* ... */ }
    fn write(&mut self, buf: &[u8])     -> Result<usize, DeviceError> { /* ... */ }
    fn ioctl(&mut self, cmd: u32, _: u32) -> Result<u32, DeviceError> {
        match cmd {
            IOCTL_SET_BAUD    => { /* reconfigure baud */ Ok(0) }
            IOCTL_FLUSH_RX    => { self.rx_head = self.rx_tail; Ok(0) }
            _ => Err(DeviceError::InvalidArg),
        }
    }
}
```

---

## Livrables attendus

- [ ] `src/vfs/device.rs` : trait Device + DeviceError + DeviceStatus
- [ ] `src/vfs/registry.rs` : DeviceRegistry + DeviceHandle
- [ ] `src/drivers/uart.rs` : UartDevice implémentant Device
- [ ] `src/drivers/ramdisk.rs` : 4Ko de "fichiers" en RAM statique
- [ ] Test : open("/dev/uart0") → write("hello\n") → vérifiable par logic analyzer
- [ ] Test : device inconnu → open retourne None (pas de panic)

---

## Critères de qualité

- Un driver ne peut pas accéder aux données d'un autre driver
- `ioctl` inconnu → `Err(InvalidArg)`, jamais UB
- Interruption UART alimente `rx_buf` sans perdre d'octet (ring buffer)
- Chaque driver a son propre module et ses propres tests
