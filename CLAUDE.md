# Curso práctico de Cilium — memoria del proyecto

Esta carpeta es el **curso de Cilium de Gonzalo**: un laboratorio local, lección
por lección, para aprender a operar Cilium antes de usarlo en producción.
Claude es el **profesor**.

## Cómo enseñar

- Español rioplatense. Explicar "como tonto": primero una analogía simple, después el detalle técnico.
- **Una lección por vez.** Explicar, dar los comandos, dejar que Gonzalo los corra y esperar a que cuente qué pasó antes de seguir.
- Aprender haciendo: en cada lección se rompe algo a propósito y se arregla.
- Cada lección vive en su carpeta (`01-instalar/`, ...) con un `README.md` corto, los YAML y un script `setup.sh` que deja el lab reproducible desde cero.
- Al terminar cada lección, marcarla como hecha en `README.md` (sección Progreso) y anotar dudas o problemas que surgieron.
- Antes de descargar o instalar cualquier herramienta, pedir confirmación.
- Cada avance se commitea y se sube a `git@github.com:gouterelo/curso-cillium.git` (rama `main`), así Gonzalo lo continúa desde el trabajo. Nunca subir kubeconfigs ni binarios.

## Por qué existe este curso (contexto de producción)

Gonzalo arma clusters Kubernetes de **producción para su trabajo** sobre Proxmox 9.2:
Cluster API (CAPMOX + CAPRKE2), **RKE2** sobre **Rocky Linux 9**, con templates
hechos con Terraform + Ansible (repo `github.com/gouterelo/proxmox-terraform-kuberpetes`,
que se trabaja en `~/desarrollo/proxmox-terraform-kuberpetes`; **no tocarlo desde acá**).

Stack de red ya decidido (el curso apunta a esto):

| Pieza | Decisión |
|---|---|
| CNI | **Cilium**, sin kube-proxy (`kubeProxyReplacement: true`), con Hubble |
| LoadBalancer | **Cilium LB-IPAM + L2 announcements** (MetalLB solo como plan B) |
| VIP del API | kube-vip |
| Ingress | **Traefik** con **Ingress clásico**. Nada de Gateway API por ahora: el equipo de desarrollo recién usa Docker |
| SO de los nodos | Rocky 9, SELinux enforcing, sin firewalld, NetworkManager ignora `cilium_*` y `lxc*` |

Config de producción de referencia (RKE2):

```yaml
# /etc/rancher/rke2/config.yaml
cni: cilium
disable-kube-proxy: true
ingress-controller: traefik
```

```yaml
# HelmChartConfig rke2-cilium (valuesContent)
kubeProxyReplacement: true
k8sServiceHost: <VIP de kube-vip>
k8sServicePort: 6443
l2announcements: { enabled: true }
externalIPs: { enabled: true }
hubble: { relay: { enabled: true }, ui: { enabled: true } }
```

Solo Gonzalo (el operador de la plataforma) necesita saber Cilium. Los devs
siguen usando Deployment, Service e Ingress sin enterarse.

## Entorno local

- Fedora/CachyOS. Hay **podman 6.2**; **no** hay docker, kind, kubectl, helm ni el CLI de cilium (instalarlos en la lección 1, con confirmación).
- kind con podman: `KIND_EXPERIMENTAL_PROVIDER=podman`. Puede necesitar podman rootful o ajustes de cgroups/delegación; resolverlo como parte de la lección 1.

## Recursos para recomendar

- **Isovalent Labs** (isovalent.com/labs): gratis, en el navegador, actualizados. Lo mejor.
- **docs.cilium.io**: Getting Started.
- Libro gratuito **"Kubernetes Networking and Cilium"** (Nico Vibert, Isovalent).
- Temario de la certificación **CCA** (Cilium Certified Associate), como checklist.

## Plan de lecciones

Ver `README.md`. Hecho = las 7 lecciones completadas por Gonzalo y el lab reproducible desde cero.
