# 📦 Central de Aplicativos (Supply Depot) & Instalação em Massa

> **ECOSSISTEMA DE MAIS DE 100 APLICAÇÕES DOCKER, FILTROS TEMÁTICOS E INSTALAÇÃO SEQUENCIAL EM MASSA**

---

## 🧭 Visão Geral da Central de Aplicativos (`/supply-depot`)

A **Central de Aplicativos** (*Supply Depot*) é o orquestrador de contêineres do **Nexus N.O.M.A.D.**, permitindo implantar, monitorar e gerenciar um parque de softwares de missão crítica em apenas um clique:

![Central de Aplicativos - Módulos Instalados](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/central-de-aplicativos-instalados.png)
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

![Catálogo de Módulos Disponíveis para Instalar](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/catalogo-disponiveis-instalar.png)
*Figura 2: Catálogo de módulos disponíveis com checkboxes de seleção múltipla e botão "Instalar em Massa".*

### Como Fazer a Instalação em Lote:
1. Navegue pelo catálogo e marque a caixa de seleção no canto superior de cada aplicativo desejado.
2. Observe o contador no botão superior: **⚡ Instalação em Massa (X selecionados)**.
3. Ao clicar no botão, o sistema abre o modal de confirmação:
   * **Destino Padronizado:** O N.O.M.A.D. sempre marca por padrão a `Instalação Local`. Caso você selecione `Servidor Portainer`, o sistema **lembra automaticamente sua última escolha** para as próximas instalações.
   * **Sequenciamento Automático:** O orquestrador baixa as imagens Docker em sequência para não sobrecarregar a largura de banda nem a memória RAM da máquina, provisionando os contêineres um a um.
