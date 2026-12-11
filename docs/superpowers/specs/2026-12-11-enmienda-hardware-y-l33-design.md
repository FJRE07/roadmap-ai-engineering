# Enmienda al roadmap: hardware real y lección L33 (clúster) — Diseño

- **Fecha:** 2026-12-11
- **Estado:** en revisión del dueño
- **Enmienda a:** `docs/superpowers/specs/2026-10-11-roadmap-ai-engineering-design.md` (spec del roadmap)
- **Tamaño:** cambio pequeño (solo documentos); diseño corto

---

## 1. Para qué

El dueño quiere **aprender a construir y operar un datacenter**: clúster, quórum, almacenamiento
compartido, migración en vivo y alta disponibilidad. El roadmap es donde vive su aprendizaje, así que
el tema entra ahí como lección, con su laboratorio y su reel, y no como un proyecto suelto.

De paso, el spec del roadmap describe un homelab que ya no existe (servidor de 32 GB, GPU en la
torre con Ollama). Las lecciones hablan de roles y no de equipos (§3.3), pero el inventario y la
tabla de hardware tienen que decir la verdad.

**Metas**
- El spec del roadmap refleja el hardware y los roles reales.
- Existe la lección **L33 "Clúster, quórum y alta disponibilidad"** en la Fase 1, con objetivos,
  ejercicios, hito y fuentes.
- L16 deja de pedir lo que ya se resolvió de otra forma.

**No metas**
- Escribir el MDX de L33: `lecciones/` todavía no existe (SP1 no se ha ejecutado). La lección se
  escribe cuando su sub-proyecto llegue.
- Construir el laboratorio anidado o el clúster real: son las partes 2 y 3 (abajo), cada una con su
  diseño.
- SDN y Proxmox Datacenter Manager.

**Anti-metas** (lo que haría fallar esto aunque "funcione")
- Que practicar el clúster ponga en riesgo Immich, soccer o la VM `gpu`. Por eso los ejercicios
  destructivos van **solo** en el laboratorio anidado.
- Reescribir la historia del spec. El spec original no se edita: se le agrega una sección de
  enmienda fechada.

---

## 2. Enfoques considerados

| Enfoque | Qué da | Por qué no / por qué sí |
|---|---|---|
| A. Laboratorio anidado (3 Proxmox virtuales en el `nodo`) y después clúster real | Practicar todo, incluido romper, sin riesgo; el hito es hierro real | **Elegido** (dueño, 2026-12-09) |
| B. Clúster real directo con el `nodo` y el mini PC | Hierro real desde el día uno | Cada experimento arriesga producción |
| C. Solo Proxmox Datacenter Manager | Un panel para los dos equipos | Enseña poco de clúster; queda para después |

**Papel de la laptop** (dueño, 2026-12-10): **tercer voto (QDevice)**, con su Debian, siempre
prendida. Se descartó reinstalarla como tercer nodo de Proxmox: es un i5 de 7.ª generación con 16 GB,
no sostiene Ceph ni HA serios, y un nodo débil complica actualizaciones y respaldos.

---

## 3. Qué cambia en el spec del roadmap

Se agrega al final del spec una sección **"Enmiendas"** con una entrada "2026-12-11: hardware real y
L33". Contenido:

### 3.1 Hardware (reemplaza la tabla "Hardware disponible" de §0)

| Equipo | Rol en el roadmap |
|---|---|
| `nodo`: Ryzen 7 5700X, 64 GB, RTX 3060 Ti 8 GB, NVMe de 1 TB y 2 × 4 TB en espejo ZFS, Proxmox VE 9.3 | `servidor-24x7` y `gpu`: VMs de proyectos, fotos, almacenamiento frío y la API del LLM |
| Mini PC ThinkCentre M75q Gen 5 (Ryzen 7 PRO 8700GE, 32 GB, NVMe 512 GB, HDD 1 TB), Proxmox VE 9.2 | `respaldos` y servicios ligeros; más adelante, el vigía |
| Laptop i5 de 7.ª generación, 16 GB, Debian | `tercer-voto` (QDevice del clúster) |
| Torre con RTX 4060 Ti | Fuera del homelab |

### 3.2 Compras (§3.2)

- "RAM a 64 GB" queda **superada**: el `nodo` ya tiene 64 GB.
- La fila de la RTX 3050 en la torre queda **superada**: la GPU vive en el `nodo`.
- No se agrega ninguna compra para L33.

### 3.3 L16 (Fase 4)

Antes: "Cómo funciona un LLM, y Ollama en tu torre con Wake-on-LAN".
Después: **"Cómo funciona un LLM, y tu API local (llama-swap en la VM `gpu`)"**. El laboratorio
estudia lo que ya está construido (modelos, perfiles, claves y el reparto de la GPU con `gpu-lease`)
en lugar de instalar Ollama.

### 3.4 Lección nueva: L33 "Clúster, quórum y alta disponibilidad"

- **Fase:** 1 · Homelab. **Orden:** 5.5 (después de L05, antes de cerrar la fase). El id es el
  siguiente libre (§1.7); no se renumera nada.
- **Prerrequisitos:** L01, L02 y L04.
- **Duración:** 30 min de lectura y 3 h de laboratorio. Si se pasa de 3 h, se divide en dos lecciones
  (regla de §2.2).
- **Objetivos** (verificables):
  1. Explicar qué es el quórum y predecir qué pasa al perder 1 o 2 votos en un clúster de 3.
  2. Armar un clúster de Proxmox y migrar una VM en vivo entre nodos.
  3. Configurar HA sobre almacenamiento compartido (Ceph) y verla recuperarse de un nodo caído.
  4. Explicar por qué un clúster de 2 nodos necesita un QDevice.
- **Laboratorio** (todo en el laboratorio anidado, que se puede romper):
  1. Crear el clúster de 3 nodos (corosync, `pvecm create` y `pvecm add`).
  2. Quórum: apagar un nodo, luego dos; ver qué se bloquea (`/etc/pve` en solo lectura) y por qué.
  3. Ceph: un disco por nodo, monitores, OSDs y un pool.
  4. Migración en vivo de una VM con disco en Ceph.
  5. HA: desconectar un nodo a la fuerza y ver la VM arrancar en otro (fencing y watchdog).
  6. Dos nodos más QDevice: el caso del homelab real.
- **Comprobación del laboratorio:** `pvecm status` con `Quorate: Yes` y 3 votos esperados; la salida
  esperada exacta se captura al construir el laboratorio, con su `entorno` (§2.1).
- **Hito:** el clúster real (`nodo` y mini PC, con la laptop como QDevice) con `pvecm status` en
  `Quorate: Yes`. Es la parte 3 y lleva su propio diseño en el repo `homelab`.
- **Reel:** tema "Quórum"; analogía: **un comité que solo decide si está presente la mayoría**. Con
  dos miembros, si uno falta nadie decide; por eso se invita a un tercero que solo vota.
- **Fuentes** (entran al catálogo al escribir la lección; se verifican entonces):
  - Proxmox VE, *Cluster Manager* — https://pve.proxmox.com/wiki/Cluster_Manager
  - Proxmox VE, *High Availability* — https://pve.proxmox.com/wiki/High_Availability
  - Proxmox VE, *Deploy Hyper-Converged Ceph Cluster* — https://pve.proxmox.com/wiki/Deploy_Hyper-Converged_Ceph_Cluster
  - Proxmox VE, *Nested Virtualization* — https://pve.proxmox.com/wiki/Nested_Virtualization
  - Ya en el spec del homelab v2: [F-pve-cluster] y [F-qdevice].

### 3.5 Inventario (§3.3)

`infra/inventario.yaml`, cuando exista, usa los roles de §3.1: `servidor-24x7` (el `nodo`), `gpu`
(VM `gpu` del `nodo`), `respaldos` (el mini PC) y `tercer-voto` (la laptop).

### 3.6 Para después (no entra en L33)

- **SDN** (zonas y VNets de Proxmox: una red virtual por proyecto, que existe en todos los nodos del
  clúster). Candidata a **L34**, después del clúster real, practicada primero en el laboratorio
  anidado. Se anota en `bitacora/ideas.md` cuando `bitacora/` exista.
- **Proxmox Datacenter Manager.**

---

## 4. Las tres partes y su orden

1. **Esta enmienda** (repo `roadmap-ai-engineering`, un PR de `docs/`).
2. **Laboratorio anidado** (repo `homelab`): diseño propio. Puntos ya hablados: 3 VMs de Proxmox en
   el `nodo`, red aislada con salida por NAT, se prende solo para estudiar, reconstruible por script.
   Ojo: la serie de IDs .160–.169 choca con el DHCP de la casa (.160–.250); el diseño elige otra.
3. **Clúster real** (repo `homelab`): diseño propio y enmienda al spec v3 del homelab, que hoy dice
   "sin clúster". Puntos ya conocidos: igualar versiones (9.3.1 y 9.2.21); vaciar el mini PC para
   unirlo (respaldar y restaurar sus 5 VMs y contenedores); almacenamientos y `cluster.fw` pasan a
   ser comunes; revisar la independencia del vigía.

---

## 5. Qué queda al ejecutor

- La redacción exacta de la sección "Enmiendas" del spec, siguiendo §3 de este documento.
- Si el PR #2 (spec del homelab v2) sigue abierto, esta enmienda no depende de él.
