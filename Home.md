# 🛰️ Nexus N.O.M.A.D. OS — Wiki Oficial

Bem-vindo à documentação oficial do **Nexus N.O.M.A.D.** (*Network Operations, Mapping & Autonomous Defense*), uma plataforma operacional tática web e suíte de sobrevivência projetada para operar **100% offline (off-grid)** sob qualquer contingência, desastre natural ou colapso de infraestrutura de conectividade.

![Centro de Comando Nexus N.O.M.A.D.](images/centro-de-comando/centro-de-comando-telemetria.png)

---

## 🎯 Pilares da Doutrina N.O.M.A.D.

1. **Autonomia Radical (100% Off-Grid):** Nenhuma função essencial depende de nuvem, telemetria externa ou validações online.
2. **Doutrina Tática Militar (MIL-STD-810H):** Interface inspirada em postos de comando de campo rugerizados, paleta Olive Drab & Coyote Tan, scanlines CRT suaves e monitoramento de telemetria em tempo real.
3. **Acervos Civilizatórios Preservados:** Wikipédia em português, manuais médicos de emergência, guias de sobrevivência e agricultura em arquivos `.zim` de alta densidade lidos localmente pelo Kiwix.
4. **Navegação & Cartografia Offline:** Mapas vetoriais mundiais e regionais completos (PMTiles / Protomaps) servidos diretamente do seu hardware.
5. **Inteligência Artificial Tática Local:** Suporte a modelos de inferência offline com Ollama e Open WebUI, com capacidade de RAG (*Retrieval-Augmented Generation*) sobre acervos técnicos e documentos.
6. **Ferramental 100% em Português (PT-BR):** Camada de tradução transparente e nativa para utilitários de TI e análise criptográfica/forense (IT-Tools e CyberChef).

---

## 🖥️ O Centro de Comando (`/home`)

O Centro de Comando é o painel tático unificado do operador, estruturado em três camadas principais:

### 1. Telemetria de Hardware & Discos ao Vivo
O painel monitora em ciclos curtos o consumo de CPU (porcentagem de carga, clock e temperatura), memória RAM física e cache do Linux, além da consolidação de todos os discos rígidos conectados em um **Pool Global**.

![Telemetria e Discos Físicos](images/centro-de-comando/centro-de-comando-telemetria.png)

* **Pool Global:** Exibe o espaço total somado entre o armazenamento interno (NVMe) e discos secundários ou externos (`/mnt/nomad_storage`).
* **Telemetria de Processador e Memória:** Acompanhamento instantâneo de recursos com gráficos em anel e alertas de sobrecarga.
* **Log de Eventos & Fila de Downloads:** Indicador ao vivo de serviços ativos, status da IA e fila de transferências.

### 2. Centrais de Operação & Navegação
Cards táticos de acesso direto aos grandes subsistemas do N.O.M.A.D.:

![Centrais de Operação e Navegação](images/centro-de-comando/centrais-operacao-navegacao.png)

* ⚡ **Configuração Inicial:** Assistente passo a passo para primeiro provisionamento de pacotes e Wikipédia.
* 📦 **Central de Aplicativos:** Instalação e gestão de 113 contêineres Docker em 1 clique.
* 📖 **Catálogo & Guias (113 guias PT-BR):** Manuais offline, arquitetura interna e exemplos práticos de cada aplicação.
* 💾 **Discos & Samba SMB:** Mapeamento de pastas para HDs secundários e compartilhamento na rede local.
* 🗺️ **Mapas Offline:** Cartografia vetorial sem necessidade de conexão com a internet.
* 🤖 **Assistente de IA Local:** Alternância entre chat nativo e Open WebUI com aceleração de hardware.
* 📥 **Downloads & Fila:** Monitor de downloads de arquivos ZIM, mapas e modelos de IA.
* ⚙️ **Configurações Gerais:** Gerenciamento de operadores, temas, Portainer e atualizações do sistema.

### 3. Módulos Fixados & Atalhos de Rede LAN
Permite fixar com uma estrela qualquer aplicação ou serviço da rede doméstica para acesso rápido em um clique:

![Módulos Fixados e Atalhos de Rede](images/centro-de-comando/modulos-fixados-e-atalhos.png)

* **Busca Integrada no Kiwix:** Campo de pesquisa instantânea direta no card da Biblioteca Offline.
* **Atalhos Personalizados de Rede:** Botão **"+ Adicionar Atalho de Rede"** para integrar roteadores, switches, câmeras IP ou outros servidores domésticos ao painel.
* **Rodapé Tático:** Informação de versão (`1.0.30-nexus`), atalho de diagnóstico e seletor rápido de temas (Militar Tático, Noturno e Modo Claro).

---

## 📚 Índice da Documentação Oficial

Navegue pelos guias detalhados da Wiki:

- [[Instalacao-e-Primeiros-Passos|🚀 Instalação, Boot Militar & Primeiro Acesso]]
- [[Seguranca-e-Autenticacao|🛡️ Segurança, Perfis & Níveis de Operador]]
- [[Central-de-Aplicativos|📦 Central de Aplicativos, Catálogo & Guias]]
- [[Conteudo-Offline-ZIM-Mapas-e-Educacao|📚 Conteúdo Offline: ZIM, Wikipédia, Kolibri & Mapas]]
- [[Discos-Armazenamento-e-Samba|💾 Discos, Armazenamento, Mapeamento em Lote & Downloads]]
- [[Inteligencia-Artificial-e-Chat|🤖 Inteligência Artificial, Open WebUI & Assistente Nativo]]
- [[Configuracoes-do-Sistema-e-Temas|⚙️ Configurações do Sistema, Atualizações & Temas Táticos]]

---

> [!NOTE]
> **Licença Não-Comercial:** Este projeto é open-source e distribuído livremente para fins de sobrevivência, estudo e uso pessoal/comunitário. É proibida a venda comercial de distribuições derivadas desta versão.
