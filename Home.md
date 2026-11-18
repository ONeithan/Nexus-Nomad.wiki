# 🛰️ Nexus N.O.M.A.D. OS — Manual Geral & Posto de Comando

> **SISTEMA OPERACIONAL TÁTICO MILITAR DE CAMPO, ARCA CIVILIZATÓRIA & DEFESA AUTÔNOMA 100% OFF-GRID**  
> *Doutrina de Soberania de Dados sob a norma MIL-STD-810H*

---

## 🎯 Apresentação & Filosofia Operacional

O **Nexus N.O.M.A.D.** (*Network Operations, Mapping & Autonomous Defense*) é uma suíte operacional tática projetada para transformar qualquer hardware — desde um mini-PC portátil de campo até um servidor homelab robusto — em uma **Arca Completa de Sobrevivência e Conhecimento Humano**.

O sistema foi concebido para operar sob condições extremas de isolamento, garantindo que **100% dos seus serviços, inteligência artificial, acervos enciclopédicos, mapas vetoriais mundiais e ferramentas técnicas funcionem perfeitamente sem qualquer dependência da internet ou servidores em nuvem**.

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/centro-de-comando-telemetria.png
*Figura 1: Centro de Comando Tático do Nexus N.O.M.A.D. exibindo telemetria em tempo real e Pool Global de armazenamento.*

---

## 🛡️ Os 6 Pilares da Doutrina N.O.M.A.D.

```mermaid
flowchart TD
    A["🛰️ Nexus N.O.M.A.D."] --> B["1. Autonomia Radical (100% Off-Grid)"]
    A --> C["2. Doutrina Militar Tática (MIL-STD-810H)"]
    A --> D["3. Preservação Civilizatória (ZIMs / Kiwix)"]
    A --> E["4. Cartografia Vetorial Offline (Protomaps)"]
    A --> F["5. IA Tática Desacoplada (Ollama / WebUI)"]
    A --> G["6. Ferramental 100% PT-BR Nativo"]
```

1. **Autonomia Radical (100% Off-Grid):** Nenhuma biblioteca externa, fonte de texto, script ou contêiner depende de chamadas à nuvem para inicializar ou funcionar.
2. **Doutrina Militar Tática (MIL-STD-810H):** Interface rugerizada em paleta Olive Drab e Coyote Tan, com scanlines CRT opcionais, monitoramento de ciclos curtos de telemetria e botões de ação imediata.
3. **Preservação Civilizatória:** Integração profunda com arquivos `.zim` de alta densidade via Kiwix, disponibilizando a Wikipédia completa em português, guias de sobrevivência militar, manuais médicos de pronto-socorro e acervos de engenharia.
4. **Navegação & Cartografia Offline:** Mapas vetoriais mundiais no padrão PMTiles/Protomaps, permitindo zoom profundo e cálculo visual de rotas sem rastreamento de satélite ou dependência do Google Maps.
5. **Inteligência Artificial Local e Híbrida:** Chat nativo com RAG vetorial Qdrant para consulta em documentos offline, integrado à interface avançada Open WebUI e suporte nativo a aceleração externa com GPUs gamer (como NVIDIA RTX) pela rede local.
6. **Ferramental 100% em Português do Brasil:** Ferramentas essenciais como IT-Tools e CyberChef contam com tradução nativa e transparente no painel.

---

## 🖥️ Arquitetura Detalhada do Centro de Comando (`/home`)

O Centro de Comando é o posto unificado de controle do operador, estruturado estrategicamente em quatro módulos visuais:

### 1. Telemetria de Hardware & Pool Global de Discos

O topo do painel monitora os recursos da máquina física com atualização contínua:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/centro-de-comando-telemetria.png
*Figura 2: Análise de hardware — CPU, Memória RAM física real e Pool Global consolidado.*

* **Monitor de Processamento (CPU):** Gráfico circular em anel exibindo a porcentagem de carga instantânea de todos os núcleos, frequência de clock atual e sensor de temperatura térmica do processador.
* **Memória RAM Física:** O N.O.M.A.D. separa inteligentemente a memória RAM real consumida pelos contêineres do cache de buffer de disco do kernel Linux, evitando relatórios falsos de esgotamento de memória.
* **Pool Global de Armazenamento:** Consolida automaticamente o espaço em disco do SSD primário (onde o sistema roda) e de todas as unidades secundárias (HDs SATA, discos USB ou partições `/mnt/nomad_storage`), exibindo o total livre e a porcentagem usada.
* **Fila de Downloads & Serviços Ativos:** Indicador em tempo real da quantidade de contêineres em execução, status do motor de IA e contagem de downloads de arquivos ZIM ou mapas em andamento.

---

### 2. Centrais de Operação & Navegação Tática

O bloco central reúne 8 cards operacionais com acesso instantâneo aos subsistemas vitais:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/centrais-operacao-navegacao.png
*Figura 3: Cards das centrais operacionais com status em tempo real e atalhos de configuração.*

| Central Operacional | Rota | Descrição e Ações do Operador |
| :--- | :--- | :--- |
| ⚡ **Configuração Inicial** | `/setup/easy` | Assistente rápido para provisionar Wikipédia, Kolibri e pacotes médicos com 1 clique. |
| 📦 **Central de Aplicativos** | `/supply-depot` | Instalação, monitoramento e remoção de mais de 100 aplicações Docker em lote. |
| 📖 **Catálogo & Guias** | `/catalog` | 113 manuais operacionais offline com arquitetura interna e casos práticos de uso. |
| 💾 **Discos & Samba SMB** | `/settings/storage` | Raio-X de discos, compartilhamento na rede Windows (`\\IP\nomad`) e botão "Mapear TUDO para este HD". |
| 🗺️ **Mapas Offline** | `/settings/maps` | Download de mapas mundiais ou regionais (Brasil / América do Sul) e visualização cartográfica. |
| 🤖 **Assistente de IA Local** | `/chat` | Chat inteligente com alternância entre Assistente Nativo com RAG e Open WebUI. |
| 📥 **Downloads & Fila** | `/settings/downloads` | Fila ativa de transferências com indicador de velocidade e limpeza de arquivos `.tmp`. |
| ⚙️ **Configurações Gerais** | `/settings/system` | Gerenciamento de operadores, atualização não-destrutiva em 3 passos e seleção de temas. |

---

### 3. Módulos Fixados & Atalhos de Rede LAN

Abaixo das centrais operacionais, o operador pode personalizar sua estação de trabalho fixando seus aplicativos favoritos ou serviços de rede de terceiros:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/modulos-fixados-e-atalhos.png
*Figura 4: Aplicações favoritas fixadas e botão para inclusão de novos atalhos de rede doméstica.*

* **Estrela de Favoritos:** Ao marcar a estrela em qualquer card da Central de Aplicativos, o módulo é fixado no topo do Centro de Comando para inicialização instantânea.
* **Pesquisa Direta no Acervo Kiwix:** O card da Biblioteca Offline inclui uma barra de busca rápida que permite pesquisar artigos da Wikipédia e manuais ZIM diretamente da tela inicial.
* **Atalhos Personalizados de Rede (`+ Adicionar Atalho`):** Permite cadastrar qualquer dispositivo da sua rede local (como painel do roteador, câmeras de segurança IP, switches gerenciáveis ou impressoras de rede), definindo nome, porta TCP, cor do ícone e URL de acesso.

---

### 4. Rodapé Tático & Personalização Visual

* **Identificação de Versão:** Exibe a versão militar ativa (`1.0.31-nexus`), garantindo que o operador saiba exatamente qual compilação de contêiner está em execução.
* **Diagnóstico de Conectividade:** Indicador de status WAN/LAN (modo rede local estrita ou silêncio de rádio).
* **Seletor de Temas Táticos:** Alternância instantânea entre:
  * 🪖 **Militar Tático MIL-STD-810H:** Tons de verde oliva e bronze desértico com scanlines suaves.
  * 🌙 **Modo Noturno (High-Contrast):** Fundo preto puro para economia máxima de bateria e emissão luminosa zero.
  * ☀️ **Modo Claro (High-Visibility):** Alto contraste para leitura sob sol intenso em operações de campo.

---

## 📚 Mapa Completo da Documentação Oficial

Explore todos os manuais técnicos do sistema através dos links abaixo:

1. [[Instalacao-e-Primeiros-Passos|🚀 1. Instalação, Boot Militar & Primeiro Acesso]]: Pré-requisitos, Docker Compose, sequência de boot e operador mestre.
2. [[Seguranca-e-Autenticacao|🛡️ 2. Segurança, Perfis & Níveis de Operador]]: Banco MySQL, senhas scrypt, Bloquear Terminal vs Deslogar e Níveis 01 a 05.
3. [[Central-de-Aplicativos|📦 3. Central de Aplicativos, Catálogo & Guias]]: Mais de 100 apps, instalação em lote, Guias Técnicos e ferramentas em PT-BR.
4. [[Conteudo-Offline-ZIM-Mapas-e-Educacao|📚 4. Conteúdo Offline: ZIM, Wikipédia, Kolibri & Mapas]]: Acervos Kiwix, Wikipédia completa, canais Kolibri e Protomaps.
5. [[Discos-Armazenamento-e-Samba|💾 5. Discos, Armazenamento, Mapeamento em Lote & Downloads]]: Raio-X de discos, Samba SMB, Mapear TUDO para HD e fila .tmp.
6. [[Inteligencia-Artificial-e-Chat|🤖 6. Inteligência Artificial, Open WebUI & Assistente Nativo]]: Status de IA, RAG vetorial Qdrant e aceleração por GPU RTX na LAN.
7. [[Configuracoes-do-Sistema-e-Temas|⚙️ 7. Configurações do Sistema, Atualizações & Temas Táticos]]: Atualização em 3 passos, diagnóstico WAN e personalização.
