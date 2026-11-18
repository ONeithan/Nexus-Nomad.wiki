# 🤖 Inteligência Artificial, Open WebUI & Assistente Nativo

> **ECOSSISTEMA DE IA OFF-GRID: ASSISTENTE NATIVO COM RAG VETORIAL, OPEN WEBUI E ACELERAÇÃO VIA GPU GAMER NA LAN**

---

## 🧠 Os Dois Motores de IA do Nexus N.O.M.A.D.

O N.O.M.A.D. suporta duas abordagens complementares de inteligência artificial:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/seletor-interface-ia-conectada.png
*Figura 1: Seletor Tático de Motores de IA — Assistente Nativo N.O.M.A.D. e Open WebUI com status em tempo real.*

### 1. Assistente Nativo N.O.M.A.D. (`/chat`)
* **Propósito:** Chat focado em consulta semântica e busca em documentos offline.
* **Motor:** Integrado diretamente ao Ollama e ao banco vetorial **Qdrant**.
* **RAG (*Retrieval-Augmented Generation*):** Ao fazer uma pergunta no `/chat`, o sistema consulta seus documentos indexados, extrai os parágrafos relevantes e injeta no prompt do modelo, citando fontes exatas sem inventar dados ("alucinação zero").
* **Modo Raciocínio (*Thinking*):** Compatível com modelos da série DeepSeek R1 e Qwen, exibindo o processo de pensamento lógico do modelo antes da resposta final.

### 2. Open WebUI (Multi-Modelos & APIs) na porta `:8500`
* **Propósito:** Uma interface web moderna e completa no estilo ChatGPT, ideal para conversas gerais, geração de código, alternância dinâmica de modelos e suporte a múltiplos usuários.
* **Desacoplamento Total:** Pode se conectar tanto ao Ollama local quanto a instâncias remotas na rede ou chaves de API externas.

---

## 🔍 Detecção Precisa de Status: Fim dos Falsos "ONLINE"

Nas versões anteriores de projetos derivados do NOMAD, o sistema marcava a IA como `ONLINE` apenas porque o contêiner Docker estava ligado, mesmo que **nenhum modelo estivesse instalado**.

No **Nexus N.O.M.A.D.**, a detecção de status é estrita:
* **`OFFLINE (SEM MODELOS)`:** Se o contêiner estiver rodando mas nenhum modelo de IA foi baixado no Ollama e nenhuma IA remota está conectada, o sistema exibe status **OFFLINE**, orientando o operador a baixar um modelo.
* **`ONLINE`:** O selo verde com pulso luminoso só é ativado quando há pelo menos um modelo de linguagem instalado e pronto para conversar, ou quando um servidor de IA remoto está respondendo na rede.
* **Abertura Inteligente em 1 Clique:** Quando apenas uma das interfaces de IA estiver ativa e pronta (como o Open WebUI configurado), o botão flutuante de chat abre **diretamente o Open WebUI**, sem abrir modais intermediários desnecessários.

---

## 🚀 Tutorial Passo a Passo: Usando a GPU do seu PC Gamer (ex: RTX 5060) para Acelerar a IA no N.O.M.A.D.

Muitos servidores homelab ou notebooks de campo utilizam CPUs modestas sem placa de vídeo dedicada. Você pode rodar o N.O.M.A.D. nesses aparelhos e delegar todo o processamento pesado da IA para o seu **computador principal com placa de vídeo dedicada (NVIDIA GeForce RTX ou AMD Radeon)** através da rede local (LAN).

```mermaid
flowchart LR
    A["💻 Notebook / Servidor N.O.M.A.D.<br/>(Sem GPU dedicada)"] -- "Requisição de Chat HTTP na LAN (:11434)" --> B["🖥️ PC Gamer no Windows<br/>(NVIDIA RTX 5060 / Ollama Host)"]
    B -- "Inferência Ultra-Rápida via VRAM (Tensor Cores)" --> A
```

### Passo 1: Instale o Ollama no seu PC Principal (Windows)
1. Acesse o site oficial do Ollama (`https://ollama.com`) e baixe o instalador para Windows.
2. Execute o instalador e conclua a instalação padrão.

### Passo 2: Configure o Ollama para Escutar na Rede Local
Por padrão de segurança, o Ollama no Windows só aceita conexões vindas do próprio computador (`localhost / 127.0.0.1`). Para que o N.O.M.A.D. possa se conectar a ele pela rede Wi-Fi ou cabo:

**Opção A — Pela Interface Gráfica do Ollama (Recomendado):**
1. Abra o aplicativo do Ollama no Windows.
2. Vá em **Settings** (Configurações).
3. Ative a chave: **Expose Ollama to the network** (*Permitir que outros dispositivos da rede acessem o Ollama*).
4. Reinicie o aplicativo do Ollama.

**Opção B — Por Variável de Ambiente do Windows:**
1. No menu Iniciar do Windows, pesquise por `Variáveis de Ambiente do Sistema` e abra.
2. Em **Variáveis do Usuário**, clique em **Nova**.
3. Nome da variável: `OLLAMA_HOST`
4. Valor da variável: `0.0.0.0:11434`
5. Clique em OK e feche e abra o Ollama novamente.

### Passo 3: Baixe os Modelos Recomendados no seu PC
Abra o Prompt de Comando (CMD) ou PowerShell no seu PC gamer e baixe os modelos desejados:

```powershell
# Modelo leve e ultrarrápido para tarefas gerais e código (cabe em qualquer placa de 8 GB):
ollama run qwen2.5:7b

# Modelo com capacidade de raciocínio profundo (DeepSeek):
ollama run deepseek-r1:8b

# Modelo para leitura e análise de imagens/gráficos (Visão Computacional):
ollama run llava:7b
```

### Passo 4: Conecte o N.O.M.A.D. ao seu PC Gamer
1. Descubra o IP local do seu PC no Windows (abra o CMD e digite `ipconfig` — ex: `192.168.1.100`).
2. No N.O.M.A.D., acesse **Configurações > Assistente de IA / Modelos**.
3. No campo **URL do Ollama Remoto**, insira:
   ```text
   http://192.168.1.100:11434
   ```
4. Clique em **Testar Conexão**. O N.O.M.A.D. validará a conexão imediatamente e listará todos os modelos baixados na sua placa de vídeo!
5. Salve as configurações.

Pronto! Agora tanto o chat nativo `/chat` quanto o Open WebUI do N.O.M.A.D. utilizam toda a potência da sua placa de vídeo RTX com respostas em milissegundos!
