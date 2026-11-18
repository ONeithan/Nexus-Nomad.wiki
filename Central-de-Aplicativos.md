# 📦 Central de Aplicativos, Catálogo & Guias

A **Central de Aplicativos** (*Supply Depot*) do **Nexus N.O.M.A.D.** é o centro de gerenciamento de contêineres Docker do sistema, projetado para permitir a implantação e controle de mais de **100 módulos e aplicações offline** em apenas um clique.

![Central de Aplicativos - Módulos Instalados](images/central-de-aplicativos/central-de-aplicativos-instalados.png)

---

## 🧭 Visão Geral & Funcionalidades da Central

A barra de controle superior oferece ferramentas robustas para administração do parque de contêineres:

* **Campo de Busca Rápida:** Filtra instantaneamente qualquer aplicação por nome, palavra-chave, finalidade ou porta TCP.
* **Filtros Operacionais por Categoria:** Navegação entre abas temáticas:
  * *Todos*, *Instalados*, *Servidor Portainer*, *IA & Cérebro*, *Casa & Família*, *Finanças*, *Produtividade*, *Mídia & Som*, *Segurança*, *Rede & Rádio*, *Oficina & Engenharia*, *Utilitários*, *Educação* e *Personalizados*.
* **Instalação em Massa (Lote):** Permite marcar múltiplos checkboxes nos cards de aplicativos desejados e realizar a instalação sequencial de todos de uma só vez.
* **Destino de Instalação Inteligente:** Modal de confirmação que memoriza automaticamente sua última escolha (`Instalação Local` no próprio N.O.M.A.D. ou `Servidor Portainer` remoto), sem opções confusas.

![Catálogo de Módulos Disponíveis para Instalar](images/central-de-aplicativos/catalogo-disponiveis-instalar.png)

---

## 📖 Catálogo & Guia Operacional N.O.M.A.D. (113 Aplicações)

Diferente de instaladores de software genéricos, o N.O.M.A.D. inclui um **Guia Técnico e Operacional Completo** escrito em português para cada uma das 113 ferramentas integradas.

### 1. Modal Interativo de Consulta
Acessível pelo botão **Catálogo & Guias** ou pelo ícone de livro em qualquer card de aplicativo:

![Modal do Catálogo e Guia Operacional](images/central-de-aplicativos/catalogo-guia-operacional-modal.png)

Cada guia detalha:
1. **Para que serve este aplicativo:** Explicação clara do propósito da ferramenta e por que ela é indispensável em um cenário off-grid.
2. **Principais recursos e o que ele faz:** Lista dos recursos mais importantes disponíveis localmente.
3. **Como a aplicação funciona por dentro:** Arquitetura do software, linguagens utilizadas, banco de dados interno e protocolos de rede.
4. **Exemplo prático da vida real:** Cenários de uso cotidiano ou de emergência em que a ferramenta resolve problemas reais.

### 2. Visualização Dedicada em Tela Inteira (`/catalog`)
Você também pode abrir o guia operacional como uma página inteira para leitura e consulta técnica aprofundada:

![Página Completa do Catálogo de Guias](images/central-de-aplicativos/catalogo-guia-operacional-pagina.png)

A tela completa conta com acesso ao **Manual Completo Offline** e suporte permanente ao botão flutuante do assistente de inteligência artificial.

![Catálogo com Assistente de IA](images/central-de-aplicativos/catalogo-guia-operacional-assistente.png)

---

## 🛠️ Principais Aplicações Homologadas & Traduzidas

### 1. Ferramentas de TI (IT-Tools) — 100% PT-BR Nativo
* **Porta:** `:8430` (Acessível via proxy nativo em `/apps-pt/it-tools/`)
* **Autenticação:** Aberto / Sem senha.
* **Tradução:** Totalmente traduzido para Português de forma fixa e transparente. Categorias, formulários, geradores de hash, decodificadores e calculadoras de sub-rede abrem diretamente em português nativo.

### 2. Ferramentas de Dados (CyberChef) — 100% PT-BR Nativo
* **Porta:** `:8100` (Acessível via proxy nativo em `/apps-pt/cyberchef/`)
* **Autenticação:** Aberto / Sem senha.
* **O que é:** O famoso canivete suíço de operações com dados, decodificação Base64, Hex, análise forense e criptografia, com interface 100% em português e botão principal `PROCESSAR!`.

### 3. Leitor & Biblioteca de E-books (Calibre-Web)
* **Porta:** `:8083`
* **Credenciais de fábrica:** Usuário `admin` / Senha `admin123`
* **Configuração da pasta de livros:** Na primeira inicialização, aponte o local do banco de dados para `/books` e salve para vincular aos e-books do N.O.M.A.D.

### 4. Manipulação Completa de PDFs (Stirling PDF)
* **Porta:** `:8087`
* **Autenticação:** Aberto localmente.
* **Processamento de Arquivos:** Permite arrastar arquivos do PC ou celular direto no navegador, ou acessar pastas compartilhadas montadas em `/customFiles/`.

### 5. Gerenciador de Arquivos Web (FileBrowser)
* **Porta:** `:8410`
* **Credenciais de fábrica:** Usuário `admin` / Senha `nomad` (configurado e validado automaticamente na inicialização).

### 6. Monitor de Logs Docker (Dozzle)
* **Porta:** `:9999`
* **Autenticação:** Integrado ao N.O.M.A.D., exibe streams de logs e consumo de CPU/RAM de todos os contêineres do host em tempo real.
