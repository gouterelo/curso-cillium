# Curso práctico de Cilium

Laboratorio local con **kind + Cilium**, configurado igual que en producción
(sin kube-proxy, con Hubble, LoadBalancer de Cilium y Traefik).

## Lecciones

| # | Carpeta | Qué hacés | Qué aprendés |
|---|---|---|---|
| 1 | [01-instalar](01-instalar/) | kind sin CNI, instalás Cilium | Qué hace un CNI; por qué los nodos quedan `NotReady` sin él; `cilium status` y `connectivity test` |
| 2 | [02-hubble](02-hubble/) | App de 2 capas, mirás el tráfico | `hubble observe` y la UI de Hubble |
| 3 | [03-network-policies](03-network-policies/) | Deny-all y abrir solo frontend→backend | Network policies; ver los `DROPPED` en Hubble |
| 4 | [04-loadbalancer](04-loadbalancer/) | `Service type: LoadBalancer` con pool de IPs | LB-IPAM + L2 announcements (reemplazo de MetalLB) |
| 5 | [05-ingress-traefik](05-ingress-traefik/) | Traefik detrás del LB | Cadena LB → Traefik → Service → Pod, con Ingress clásico |
| 6 | [06-romper-y-arreglar](06-romper-y-arreglar/) | Te rompo cosas y las diagnosticás | Troubleshooting real |
| 7 | [07-rke2-produccion](07-rke2-produccion/) | Comparar con la config de RKE2 | Qué cambia en producción (casi nada) |

## Progreso

- [ ] 1. Instalar
- [ ] 2. Hubble
- [ ] 3. Network policies
- [ ] 4. LoadBalancer
- [ ] 5. Ingress con Traefik
- [ ] 6. Romper y arreglar
- [ ] 7. RKE2 / producción

## Notas y dudas

_(se completan a medida que avanza el curso)_

- **2026-12-12 — En pausa antes de la lección 1.** PC: Fedora 45, podman 6.2.1 rootless, cgroups v2 delegado, SELinux permissive, firewalld apagado. Plan: podman **rootful** (`sudo KIND_EXPERIMENTAL_PROVIDER=podman kind ...`) porque Cilium necesita cargar eBPF y en rootless no puede; subir `fs.inotify.max_user_instances` a 512. Falta el OK de Gonzalo para bajar kind, kubectl, helm, cilium y hubble a `~/.local/bin` (binarios oficiales con sha256, o dnf donde se pueda). No se instaló nada todavía.
