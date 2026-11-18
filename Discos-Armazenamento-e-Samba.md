# 💾 Discos, Armazenamento, Mapeamento em Lote & Downloads

> **ARQUITETURA DE ARMAZENAMENTO RESILIENTE, COMPARTILHAMENTO SAMBA SMB E VÍNCULO GLOBAL DE DISCOS**

---

## 🩻 Raio-X de Armazenamento & Samba SMB (`/settings/storage`)

A página de **Armazenamento & Samba** fornece ao operador uma visão clara e detalhada de onde cada byte do sistema está sendo gravado:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/armazenamento-raio-x-e-samba.png
*Figura 1: Raio-X de Armazenamento com partição raiz, discos montados e painel de controle do servidor Samba SMB.*

### 1. Painel de Controle do Servidor Samba (SMB)
O N.O.M.A.D. inclui um servidor **Samba SMB nativo** que permite acessar e gerenciar a pasta de dados do sistema através de qualquer outro computador ou celular conectado à sua rede local (Wi-Fi ou cabo Ethernet):

* **Como Acessar no Windows (Windows Explorer):**
  Pressione as teclas `Win + R` e digite:
  ```text
  \\IP-DO-NOMAD\nomad
  ```
  *(Exemplo: `\\192.168.1.248\nomad`)*
* **Como Acessar no Linux / macOS:**
  No gerenciador de arquivos (Nautilus, Dolphin ou Finder), conecte ao servidor:
  ```text
  smb://IP-DO-NOMAD/nomad
  ```
* **O Que Você Pode Fazer via Samba:**
  * Copiar e colar arquivos `.zim` baixados em outros PCs direto para a pasta `zim/`.
  * Adicionar e-books em formato `.epub` ou `.pdf` diretamente para o Calibre.
  * Fazer backup de documentos familiares ou fotos de campo diretamente no armazenamento seguro do N.O.M.A.D.

---

## ⚡ Central de Mapeamento de Discos (Para TODOS os Módulos)

Em servidores de sobrevivência e homelabs, é muito comum ter um SSD pequeno e rápido (ex: 120 GB a 250 GB) onde roda o sistema operacional Linux e o Docker, e um **HD mecânico secundário grande** (ex: 1 TB a 4 TB SATA/USB) para guardar dados pesados.

O N.O.M.A.D. resolve esse desafio com a **Central de Mapeamento de Discos de Download**:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/central-mapeamento-discos-download.png
*Figura 2: Central de Mapeamento de Discos exibindo o botão mestre "⚡ Mapear TUDO para este HD".*

### 🛠️ O Que o Botão "⚡ Mapear TUDO para este HD" Faz:
Ao clicar neste botão mestre, o N.O.M.A.D. executa uma operação automatizada e segura no sistema de arquivos do Linux:

1. **Criação da Estrutura no HD Secundário:** Cria as pastas `/mnt/nomad_storage/zim`, `/mnt/nomad_storage/maps`, `/mnt/nomad_storage/models` e `/mnt/nomad_storage/downloads`.
2. **Transferência Segura de Dados Existentes:** Move os arquivos já baixados do SSD primário para o HD secundário sem perda de dados.
3. **Criação de Links Simbólicos Táticos (`symlinks`):** Substitui as pastas locais por links simbólicos transparentes apontando para o HD secundário.
4. **Zero Regressão em Contêineres Docker:** Como os caminhos originais permanecem acessíveis via links simbólicos, o Kiwix, o Protomaps, o Ollama e os gerenciadores continuam funcionando perfeitamente sem necessidade de reconfigurar portas ou volumes nos contêineres!

> [!NOTE]
> **Inteligência de Mapeamento:** O sistema verifica se há de fato arquivos baixados antes de emitir alertas de transferência, garantindo uma operação limpa e sem mensagens desnecessárias.

---

## 📥 Gerenciador de Downloads & Fila Ativa (`/settings/downloads`)

A tela de downloads gerencia todas as transferências pesadas que entram no N.O.M.A.D. (pacotes ZIM da Wikipédia, mapas vetoriais e modelos de linguagem):

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/gerenciador-downloads-fila-tmp.png
*Figura 3: Fila de downloads ativos com medidor de velocidade, barra de progresso e detecção de arquivos temporários (.tmp).*

### 1. Monitoramento da Fila Ativa
* **Velocidade de Download em Tempo Real:** Mostra a taxa de transferência em megabytes por segundo (MB/s).
* **Estimativa de Término:** Calcula o tempo restante baseado na média móvel da conexão.
* **Download Sequencial:** Impede o travamento do disco rígido evitando múltiplos downloads pesados simultâneos.

### 2. Detecção & Limpeza Inteligente de Arquivos `.tmp`
Em conexões instáveis ou durante quedas de energia, downloads podem ser interrompidos, deixando arquivos parciais com extensão `.tmp` ocupando gigabytes de espaço no disco:

* **Varredura Automática:** O N.O.M.A.D. escaneia as pastas de downloads e identifica imediatamente qualquer arquivo temporário órfão.
* **Ações Disponíveis:**
  * **Retomar Transferência:** O sistema tenta continuar o download exatamente de onde ele parou sem recomeçar do zero.
  * **Limpar Arquivos Temporários:** Exclui os arquivos `.tmp` corrompidos com um clique, liberando o espaço em disco na hora.
