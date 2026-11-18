# 💾 Discos, Armazenamento, Mapeamento em Lote & Downloads

Como o **Nexus N.O.M.A.D.** foi concebido para hospedar dezenas ou centenas de gigabytes de conteúdo offline (enciclopédias ZIM, mapas vetoriais de 130 GB, videoaulas e filmes), sua arquitetura de armazenamento é flexível e tolerante a múltiplos discos.

---

## 🩻 Raio-X de Uso de Disco & Compartilhamento Samba (`/settings/storage`)

A página de armazenamento oferece uma visão profunda e em tempo real da alocação de espaço no servidor:

![Raio-X de Armazenamento e Samba](images/armazenamento-e-downloads/armazenamento-raio-x-e-samba.png)

### Principais Indicadores:
* **Discos Disponíveis:** Lista partições internas (`/app/storage`) e secundárias (`/mnt/nomad_storage`), com cálculo de capacidade total, espaço livre e margem de segurança configurável.
* **Ocupação por Pasta:** Exibe a quantidade exata de arquivos e o peso de cada diretório operacional:
  * Mapas Vetoriais Offline (`/maps`)
  * Plataforma Educacional Kolibri (`/kolibri-gen2`)
  * Logs do Sistema (`/logs`)
  * Livros & E-books (`/books`)
  * Mídias & Filmes (`/media`)
* **Compartilhamento Samba (SMB):** Permite ativar o compartilhamento de rede local com autenticação simples. No Windows Explorer ou Mac, basta acessar `\\IP-DO-NOMAD\nomad` para transferir arquivos diretamente via Wi-Fi ou cabo de rede.

---

## ⚡ Central de Mapeamento de Discos de Download (Para TODOS os Módulos)

A Central de Mapeamento resolve o problema clássico de contêineres Docker lotarem o disco principal do sistema operacional:

![Central de Mapeamento de Discos de Download](images/armazenamento-e-downloads/central-mapeamento-discos-download.png)

### 1. Botão Mestre "⚡ Mapear TUDO para este HD"
Com um único clique no botão mestre, o N.O.M.A.D. move automaticamente todas as 7 categorias pesadas de download para o HD secundário e cria os links simbólicos necessários:

1. 📚 **Biblioteca ZIM (Kiwix / Wikipédia)** (`/storage/zim`)
2. 🗺️ **Mapas Vetoriais Offline** (`/storage/maps`)
3. 🎓 **Plataforma Kolibri** (`/storage/kolibri-gen2`)
4. 🤖 **Modelos de IA Local (Ollama)** (`/storage/ollama`)
5. 📖 **Livros Digitais (Calibre-Web)** (`/storage/books`)
6. 🎬 **Mídia & Vídeos (Jellyfin)** (`/storage/media`)
7. 📄 **Base de Conhecimento RAG / Uploads** (`/storage/kb_uploads`)

### 2. Mapeamento Granular por Módulo
Você também pode alternar cada pasta individualmente entre o armazenamento interno e o disco secundário. O N.O.M.A.D. faz a cópia física segura dos dados existentes, remove a pasta original e cria o link simbólico correspondente sem que nenhuma aplicação pare de funcionar.

---

## 📥 Gerenciador de Downloads & Arquivos Temporários (`/settings/downloads`)

Monitore em tempo real o tráfego de downloads em segundo plano:

![Gerenciador de Downloads e Fila](images/armazenamento-e-downloads/gerenciador-downloads-fila-tmp.png)

### Recursos do Gerenciador de Downloads:
* **Fila de Downloads em Curso:** Mostra a porcentagem concluída, velocidade atual, estimativa de término e o disco de destino onde o arquivo está sendo gravado.
* **Retomada Automática (Auto-Resume):** Se a conexão oscilar ou o servidor reiniciar, os downloads não são perdidos: o N.O.M.A.D. retoma a partir do último byte gravado.
* **Detecção de Arquivos Incompletos (`.tmp`):** Painel que inspeciona o disco em busca de arquivos parciais órfãos, com botão para limpar sobras de downloads interrompidos e liberar espaço.
* **Velocidade dos Servidores Kiwix/openZIM:** Os espelhos públicos mundiais de ZIM limitam a taxa por conexão (~300 a 600 KB/s) para atender milhões de pessoas. O N.O.M.A.D. suporta múltiplos downloads paralelos para maximizar a sua largura de banda.
