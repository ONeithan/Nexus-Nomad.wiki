# 🌐 Servidores Remotos, Portainer & TrueNAS

Em infraestruturas homelab mais robustas, o operador pode gerenciar múltiplos nós de computação distribuída diretamente pelo **Nexus N.O.M.A.D.**

---

## 🐳 1. Conexão com Portainer Edge e Nós Remotos
* **Deploy Remoto de Apps:** Permite que contêineres selecionados na Central de Aplicativos sejam orquestrados em outros servidores físicos da rede.
* **Monitoramento Centralizado:** Visualização de uso de CPU e memória de todos os nós em uma única tela.

---

## 💾 2. Montagem de Volumes NFS / TrueNAS
* Armazenamento massivo de dezenas de terabytes montado diretamente nas pastas `/nomad/media` e `/nomad/zim` através de montagens NFS v4 sem latência perceptível.
* Suporte a pools ZFS com snapshots automáticos de integridade.
