# Partie 4D — Site Principal (AS 65013 / Groupe R5)

## Architecture
- **Pare-feu (`fw`)** : `eth0` (`120.0.208.66/30` WAN/SNAT), `eth1` (`120.0.212.14/28` DMZ), `eth2` (`10.13.0.1/30` transit).
- **Switch L3 (`sw_l3`)** : `eth0` (`10.13.0.2/30` vers `fw`), interfaces L3 dédiées sans tagging 802.1Q :
  - `eth1` : `10.13.20.254/24` (VLAN 20 — Employés)
  - `eth2` : `10.13.40.254/24` (VLAN 40 — Serveurs internes)
  - `eth3` : `10.13.50.254/24` (VLAN 50 — Invités)
- **Choix technique WSL2/Kathará** : abandon du tagging 802.1Q sur les conteneurs (`RTNETLINK: Operation not permitted`) au profit d'interfaces L3 dédiées.

## Sécurité & Routage
- **SNAT** sur `fw` (`POSTROUTING`, `eth0`, `10.13.0.0/16` → `120.0.208.66`).
- **Isolation VLAN 50** : règles `DROP` `10.13.50.0/24` vers `10.13.10.0/24` et `10.13.40.0/24` appliquées en tête de chaîne `FORWARD` sur `sw_l3` (le routage inter-VLAN étant local à `sw_l3`), et maintenues en cohérence sur `fw`.

## Validation
- `pc_emp` → `10.13.20.254` : OK (0 % perte)
- `pc_emp` → `10.13.0.1` : OK (0 % perte)
- `sw_l3` → `10.13.0.1` : OK (0 % perte)
- `pc_inv` → `10.13.40.10` : BLOQUÉ (100 % perte, compteurs `FORWARD` incrémentés sur `sw_l3`)
