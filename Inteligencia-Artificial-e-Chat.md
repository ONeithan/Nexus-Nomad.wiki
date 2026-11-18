# 🤖 Inteligência Artificial, Open WebUI & Assistente Nativo

O **Nexus N.O.M.A.D.** traz a inteligência artificial para o centro da sobrevivência e pesquisa offline. Todas as consultas e raciocínios são processados inteiramente no seu próprio hardware, garantindo total privacidade, ausência de censura e funcionamento sem internet.

---

## 🔀 Seletor de Interface de IA Conectada

Ao clicar no botão flutuante de chat presente em qualquer página do N.O.M.A.D., o sistema detecta os motores de IA disponíveis e abre o seletor tático:

![Seletor de Interface de IA](images/inteligencia-artificial/seletor-interface-ia-conectada.png)

O operador pode escolher instantaneamente entre duas grandes experiências:

### 1. Assistente Nativo N.O.M.A.D. (`/chat`)
* **Propósito:** Chat operacional minimalista integrado à base de conhecimento interna do N.O.M.A.D.
* **Arquitetura RAG com Qdrant:** Conecta-se diretamente ao banco vetorial Qdrant para consultar manuais técnicos, livros em PDF e verbetes da Wikipédia offline antes de formular a resposta.
* **Interface 100% em Português:** Controles de modelos, atalhos de sugestões, histórico de conversas e modo de raciocínio profundo (*Thinking*) traduzidos para PT-BR.

### 2. Open WebUI (Multi-Modelos & APIs)
* **Porta:** `:8500` (ou porta personalizada configurada)
* **Propósito:** Interface web avançada com visual moderno estilo ChatGPT / Claude.
* **Recursos:** Alternância rápida entre múltiplos modelos locais (Llama 3, Mistral, Qwen, DeepSeek), geração de imagens, execução de código Python em sandbox, múltiplos usuários e criação de prompts de sistema personalizados.

---

## ⚡ Aceleração por Hardware: Usando sua Placa de Vídeo (RTX)

O N.O.M.A.D. é projetado para flexibilidade total de hardware:

### Cenário A: Execução no Próprio Servidor (Docker Local)
Se o computador onde o N.O.M.A.D. está instalado possui GPU NVIDIA ou AMD, o contêiner do Ollama pode utilizar aceleração nativa via CUDA / ROCm para inferência ultrarrápida.

### Cenário B: Ollama Rodando no PC Principal (Ex: Windows com RTX 5060)
Você pode rodar o N.O.M.A.D. em um servidor leve (notebook ou mini PC) e aproveitar toda a potência da sua GPU dedicada rodando no seu computador pessoal:

1. No seu PC Windows, abra o **Ollama Desktop**.
2. Vá em **Settings** e marque a opção **"Expose Ollama to the network"** (Permitir que outros dispositivos da rede acessem o Ollama).
3. No N.O.M.A.D., acesse **Configurações → Assistente de IA** (`/settings/models`) e defina a URL remota como `http://IP-DO-SEU-PC:11434`.
4. Tanto o Assistente Nativo quanto o Open WebUI passarão a utilizar imediatamente a sua placa de vídeo para processar as respostas na velocidade máxima do hardware!

---

## 🧠 Modelos Recomendados para Ambientes Off-Grid

Para uso equilibrado entre velocidade, consumo de memória de vídeo (VRAM) e precisão de respostas:

* **Dia a Dia & Conversação Geral:** `llama3.2:3b` ou `qwen2.5:7b` (respostas instantâneas, excelente português e raciocínio lógico).
* **Programação & Automação:** `qwen2.5-coder:7b` ou `deepseek-coder:6.7b`.
* **Raciocínio Profundo & Finanças:** `deepseek-r1:8b` ou `llama3.1:8b`.
* **Leitura de Imagens / Visão Computacional:** `llava:7b` ou `llama3.2-vision:11b` (para envio de prints, gráficos e manuais ilustrados).
