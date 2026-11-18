# ⚙️ Configurações do Sistema, Atualizações & Temas Táticos

> **ADMINISTRAÇÃO DO SISTEMA, ATUALIZAÇÕES NÃO-DESTRUTIVAS EM 3 ETAPAS, DIAGNÓSTICOS E TEMAS MIL-STD-810H**

---

## 🔄 Atualização Segura do Sistema (`/settings/system`)

O processo de atualização do **Nexus N.O.M.A.D.** foi arquitetado para ser **100% não-destrutivo**:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/atualizacao-do-sistema.png
*Figura 1: Tela de Atualização do Sistema exibindo versão ativa e pipeline automatizado em 3 etapas.*

### 🛡️ O Que Acontece Durante uma Atualização?

```mermaid
sequenceDiagram
    participant O as Operador
    participant N as Nexus NOMAD (Admin)
    participant D as Docker Engine
    participant G as GHCR (GitHub Registry)

    O->>N: Clica em "Atualizar Sistema"
    N->>G: 1. Baixar Imagens Mais Recentes (Docker Pull)
    G-->>N: Imagens baixadas e verificadas com sucesso
    N->>D: 2. Recriar Contêineres Principais (Preservando Volumes e MySQL)
    D-->>N: Contêineres recriados com os mesmos binds de dados
    N->>O: 3. Recarregamento Automático da Página (Boot Concluído)
```

1. **Etapa 1: Baixar Imagens Mais Recentes:** O N.O.M.A.D. baixa as imagens Docker compiladas do registro oficial (`ghcr.io/oneithan/nexus-nomad`). Se o download falhar por oscilação de rede, o sistema cancela a operação antes de interromper qualquer contêiner ativo.
2. **Etapa 2: Recriar Contêineres com Segurança:** Para e recria com segurança os contêineres principais (`nomad_admin`, `nomad_mysql`, `nomad_redis`, `nomad_dozzle`), **mantendo intactos todos os volumes de armazenamento de dados, o banco de dados MySQL de operadores e os links simbólicos de HDs secundários**.
3. **Etapa 3: Recarregamento Automático:** Assim que os serviços estiverem saudáveis (*healthy*), a interface web recarrega automaticamente, pronta para uso com as novas correções.

---

## 🌐 Configurações Avançadas & Conectividade (`/settings/advanced`)

A página de configurações avançadas permite monitorar e ajustar o comportamento de rede e logs:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/configuracoes-avancadas-conectividade.png
*Figura 2: Configurações avançadas — conectividade com a internet, logs de diagnóstico e portas de telemetria.*

* **Diagnóstico de Conectividade com a Internet:** O N.O.M.A.D. realiza checagens contra endpoints ultrarrápidos e que respeitam privacidade (como o Cloudflare Trace e APIs neutras). Se você estiver em uma expedição sem conexão, o sistema entra em modo *Silêncio de Rádio*, desativando tentativas desnecessárias de conexão.
* **Informações de Depuração (*Debug Info*):** Gera um relatório técnico instantâneo contendo arquitetura de CPU, memória livre, tabela de montagem de discos (`fsSize`), status dos contêineres Docker e logs recentes do kernel do N.O.M.A.D.
* **Leitor de Logs do Dozzle na porta `:9999`:** Link direto para o painel do Dozzle, permitindo filtrar logs de qualquer contêiner específico (ex: `nomad_mysql`, `nomad_ollama`, `kiwix`).

---

## 🎨 Temas & Interface Militar Tática (`/settings/themes`)

O N.O.M.A.D. oferece controle visual fino para se adequar ao ambiente operacional:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/temas-e-interface-militar.png
*Figura 3: Seletor de temas visuais e personalização de scanlines CRT táticas.*

### 1. Paletas de Cores Disponíveis:
* 🪖 **Militar Tático (MIL-STD-810H):** A paleta padrão do sistema. Utiliza tons de Olive Drab (verde oliva escuro), Coyote Tan (bronze desértico) e detalhes em verde fosforescente, inspirada em terminais militares de posto de comando.
* 🌙 **Modo Noturno (High-Contrast Dark):** Fundo 100% preto com texto de alto contraste, ideal para operação noturna em veículos de expedição ou tendas, economizando bateria de telas AMOLED/OLED e minimizando a visibilidade externa.
* ☀️ **Modo Claro (High-Visibility Light):** Fundo claro com contraste otimizado para permitir a leitura clara da tela sob luz solar intensa em campo aberto.

### 2. Efeito de Scanlines CRT:
* O operador pode ligar ou desligar as linhas de varredura (*scanlines*) estilo monitor militar CRT. O efeito é puramente via CSS e GPU, com zero consumo de processamento da CPU.

---

## ⏱️ Benchmark de Hardware & Teste de Carga (`/settings/benchmark`)

O sistema inclui ferramentas nativas para testar a estabilidade do hardware em que o N.O.M.A.D. está operando:
* **Teste de Carga de CPU:** Medição de capacidade de cálculo multi-thread para avaliar se a máquina suporta transcodificação de vídeos ou inferência de IA.
* **Velocidade de Escrita e Leitura de Disco:** Testa a velocidade real de escrita em `/storage` para verificar se o HD secundário ou pen drive possui taxa de transferência adequada para streaming de mídia ou descompressão de arquivos ZIM.
