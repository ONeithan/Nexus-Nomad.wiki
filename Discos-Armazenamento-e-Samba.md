# 🗄️ Discos, Armazenamento & Compartilhamento Samba

A persistência física e o gerenciamento de volumes de alta capacidade são pilares centrais da soberania de dados do **Nexus N.O.M.A.D.** A Central de Armazenamento provê diagnósticos em tempo real da saúde dos discos, taxas de ocupação e um servidor Samba (SMB) integrado para compartilhamento sem fio e por cabo na rede local.

---

## 🔍 1. Armazenamento Raio-X & Pool Global

O painel **Armazenamento Raio-X** decompõe visualmente a partição raiz e todos os discos secundários montados no sistema:

![Armazenamento Raio-X e Status Samba](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/armazenamento-raio-x-e-samba.png)

### Métricas em Tempo Real:
* **Capacidade Total vs. Usada:** Exibição gráfica com barras codificadas por cor (verde seguro, amarelo alerta em 80%, vermelho crítico em 90%+).
* **Pool Global:** Soma agregada de todo o armazenamento físico disponível no servidor N.O.M.A.D.
* **Sistema de Arquivos:** Suporte total e detecção automática de formatos Linux (ext4, trfs, xfs) e Windows (NTFS, exFAT).

---

## 🌐 2. Servidor de Arquivos Samba SMB (\\IP\nomad)

O N.O.M.A.D. roda um servidor Samba integrado que compartilha automaticamente a pasta raiz de dados /nomad para todos os dispositivos conectados na rede local (Wi-Fi tático ou cabo Ethernet):

### Como Acessar a Partição Nomad em Qualquer Dispositivo:
* **No Windows (Explorador de Arquivos):**
  Pressione as teclas Win + R, digite \\192.168.1.248\nomad (substitua pelo IP do seu N.O.M.A.D.) e pressione Enter.
* **No macOS (Finder):**
  Pressione Cmd + K, digite smb://192.168.1.248/nomad e clique em Conectar.
* **No Linux:**
  No gerenciador de arquivos (Nautilus, Dolphin), acesse smb://192.168.1.248/nomad.
* **No Android e iOS:**
  Utilize aplicativos como Cx File Explorer, Solid Explorer ou Arquivos do iOS para conectar-se via SMB.

### Estrutura de Pastas do Compartilhamento:
`	ext
/nomad/
├── media/          <- E-books Calibre, PDFs técnicos, vídeos de instrução
├── zim/            <- Arquivos .zim da Wikipédia e enciclopédias Kiwix
├── maps/           <- Mapas vetoriais Protomaps .pmtiles
├── downloads/      <- Fila de downloads em andamento e pacotes finalizados
├── backups/        <- Snapshots do banco MySQL e configurações do sistema
└── storage/        <- Documentos de inteligência e manuais de campo
`
