# 📦 Central de Aplicativos, Catálogo & Guias Operacionais

> **ECOSSISTEMA DE MAIS DE 100 APLICAÇÕES DOCKER, INSTALAÇÃO EM MASSA E MANUAIS TÉCNICOS EM PT-BR**

---

## 🧭 Visão Geral da Central de Aplicativos (`/supply-depot`)

A **Central de Aplicativos** (*Supply Depot*) é o orquestrador de contêineres do **Nexus N.O.M.A.D.**, permitindo implantar, monitorar e gerenciar um parque de softwares de missão crítica em apenas um clique:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/central-de-aplicativos-instalados.png
*Figura 1: Central de Aplicativos exibindo módulos instalados com portas TCP, status em tempo real e atalhos rápidos.*

### 🛠️ Recursos da Barra de Controle Superior:
* **Campo de Pesquisa Instantânea:** Digite qualquer termo, nome do aplicativo, função (ex: "e-book", "rádio", "médico", "backup") ou número de porta TCP (ex: "8083") para filtrar a lista na hora.
* **Filtros por Categorias Operacionais:**
  * 🗂️ *Todos* — Exibe a lista completa de mais de 100 ferramentas.
  * ✅ *Instalados* — Apenas contêineres atualmente ativos ou configurados no servidor.
  * 🌐 *Servidor Portainer* — Aplicações rodando no nó remoto do Portainer.
  * 🧠 *IA & Cérebro* — Motores de linguagem, interfaces de chat e bancos vetoriais.
  * 🏠 *Casa & Família* — Automação residencial, receitas e organização doméstica.
  * 💰 *Finanças* — Controle orçamentário e gestão financeira pessoal offline.
  * 📊 *Produtividade* — Editores de texto, planilhas, notas e gerenciadores de tarefas.
  * 🎵 *Mídia & Som* — Servidores de streaming de música, audiolivros e vídeos.
  * 🛡️ *Segurança* — Cofres de senhas, gerenciadores de chaves e utilitários forenses.
  * 📻 *Rede & Rádio* — Rádio definida por software (SDR), rastreamento de satélites e monitoramento de tráfego.
  * 🔧 *Oficina & Engenharia* — Modelagem 3D, manuais de oficina e cálculo estrutural.
  * ⚡ *Utilitários* — Utilitários de TI, manipuladores de arquivos e conversores.
  * 🎓 *Educação* — Plataformas de aprendizado interativo e enciclopédias escolares.

---

## ⚡ Instalação em Massa (Lote) & Destino Inteligente

Instalar dezenas de ferramentas individualmente é inviável em cenários de emergência. Por isso, o N.O.M.A.D. oferece a **Instalação em Massa**:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/catalogo-disponiveis-instalar.png
*Figura 2: Catálogo de módulos disponíveis com checkboxes de seleção múltipla e botão "Instalar em Massa".*

### Como Fazer a Instalação em Lote:
1. Navegue pelo catálogo e marque a caixa de seleção no canto superior de cada aplicativo desejado.
2. Observe o contador no botão superior: **⚡ Instalação em Massa (X selecionados)**.
3. Ao clicar no botão, o sistema abre o modal de confirmação:
   * **Destino Padronizado:** O N.O.M.A.D. sempre marca por padrão a `Instalação Local`. Caso você selecione `Servidor Portainer`, o sistema **lembra automaticamente sua última escolha** para as próximas instalações.
   * **Sequenciamento Automático:** O orquestrador baixa as imagens Docker em sequência para não sobrecarregar a largura de banda nem a memória RAM da máquina, provisionando os contêineres um a um.

---

## 📖 Catálogo Operacional & Guias N.O.M.A.D. (113 Ferramentas)

Ao contrário de gerenciadores genéricos de Docker, o N.O.M.A.D. inclui uma ficha técnica operacional completa em português para cada uma das **113 ferramentas** homologadas.

### 1. Modal Interativo de Consulta Rápida
Acessível pelo botão **Catálogo & Guias** ou pelo ícone de livro em qualquer card:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/catalogo-guia-operacional-modal.png
*Figura 3: Modal detalhado da ficha técnica operacional da ferramenta com funcionamento interno e casos de uso.*

Cada guia é estruturado em 4 seções padronizadas:
1. **Para que serve este aplicativo:** Explicação concisa da finalidade da ferramenta e sua relevância em um cenário de sobrevivência ou homelab.
2. **Principais recursos e o que ele faz:** Lista detalhada das funcionalidades ativas localmente.
3. **Como a aplicação funciona por dentro:** Arquitetura do software, banco de dados utilizado (SQLite, PostgreSQL, MySQL), linguagem de backend e portas de rede.
4. **Exemplo prático da vida real:** Cenários realistas de uso off-grid (ex: "como recuperar arquivos apagados", "como compartilhar a biblioteca de e-books com 5 pessoas via Wi-Fi").

---

### 2. Manual Completo em Página Inteira (`/catalog`)

O operador pode abrir a visualização completa de leitura na rota `/catalog`:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/catalogo-guia-operacional-pagina.png
*Figura 4: Página do Catálogo e Guias em tela cheia para leitura e estudo aprofundado.*

A tela conta com busca global, paginação rápida e acesso permanente ao botão flutuante de chat com a Inteligência Artificial:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/catalogo-guia-operacional-assistente.png
*Figura 5: Consulta ao Catálogo com suporte do assistente de inteligência artificial.*

---

## 🔑 Tabela Mestra de Aplicações, Portas & Credenciais

| Aplicação | Porta TCP | Rota / Proxy Nativo | Credenciais de Fábrica | Finalidade Principal |
| :--- | :---: | :--- | :--- | :--- |
| **Centro de Comando NOMAD** | `:8080` | `/home` | Criado no 1º acesso | Posto de comando e orquestrador principal |
| **Ferramentas de TI (IT-Tools)** | `:8430` | `/apps-pt/it-tools/` | Aberto / Sem senha | 100% PT-BR: geradores de hash, decodificadores e calculadoras IP |
| **Ferramentas de Dados (CyberChef)** | `:8100` | `/apps-pt/cyberchef/` | Aberto / Sem senha | 100% PT-BR: canivete suíço forense e decodificação Base64/Hex |
| **Leitor de Logs Docker (Dozzle)** | `:9999` | Integrado ao NOMAD | Sessão do NOMAD | Monitoramento de logs e CPU/RAM de contêineres |
| **Open WebUI (Chat de IA)** | `:8500` | `/chat` (seletor) | Cadastro no 1º uso | Interface estilo ChatGPT conectada ao Ollama |
| **Biblioteca Kiwix (ZIM)** | `:8090` | `/` | Aberto / Sem senha | Leitor de enciclopédias e Wikipédia offline |
| **Gerenciador de Arquivos (FileBrowser)**| `:8410`| `/` | `admin` / `nomad` | Upload e download de arquivos via navegador |
| **Biblioteca de E-books (Calibre-Web)** | `:8083`| `/` | `admin` / `admin123` | Leitor digital (apontar banco para pasta `/books`) |
| **Manipulador de PDFs (Stirling PDF)** | `:8087`| `/` | Aberto localmente | Mesclagem, corte, compressão e OCR em PDFs |
| **Educação Offline (Kolibri)** | `:8085` | `/` | Criado no 1º acesso | Videoaulas Khan Academy e laboratórios PhET |
| **Servidor de Mídia (Jellyfin)** | `:8490` | `/` | Criado no 1º acesso | Streaming de vídeos, aulas e filmes na LAN |
| **Servidor de Música (Navidrome)** | `:8470` | `/` | Criado no 1º acesso | Streaming de músicas e audiolivros |
| **Mapas Vetoriais (Protomaps)** | Integrado| `/settings/maps` | Aberto / Sem senha | Cartografia vetorial mundial sem internet |
| **Rede Samba (SMB)** | Porta SMB| `\\IP\nomad` | Configurado em Discos | Compartilhamento nativo de arquivos para Windows/Linux/Mac |

---

## 🇧🇷 Tradução Nativa e Transparente de Ferramentas Essenciais

O N.O.M.A.D. introduziu uma camada de proxy transparente em seu servidor web interno para entregar ferramentas que originalmente existiam apenas em inglês traduzidas de ponta a ponta:

1. **IT-Tools (`/apps-pt/it-tools/`):** Todos os utilitários de criptografia, geradores de senhas seguras, conversores de unidades, calculadoras de máscara de sub-rede e decodificadores JWT foram adaptados com nomes e explicações em português do Brasil.
2. **CyberChef (`/apps-pt/cyberchef/`):** As mais de 300 receitas e operações de criptoanálise, manipulação de strings, compressão e descompressão de arquivos, hashes SHA-256/MD5 e decodificadores contam com interface em português e botão tático `PROCESSAR!`.
