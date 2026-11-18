# 🧠 Inteligência Artificial, Assistente Nativo & Open WebUI

O **Nexus N.O.M.A.D.** traz uma arquitetura híbrida de inteligência artificial de ponta, permitindo operar modelos de linguagem (LLMs) tanto em computação local de baixo consumo quanto via aceleração externa em GPUs conectadas na rede local.

---

## 🔀 1. Seletor de Interface de IA Conectada

Ao acionar o atalho flutuante de Chat ou acessar a barra superior, o N.O.M.A.D. apresenta o modal inteligente de seleção de interface:

![Seletor de Interface de IA Conectada](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/seletor-interface-ia-conectada.png)

### As Duas Interfaces Integradas:

1. **Assistente Nativo N.O.M.A.D. (Ollama & RAG):**
   * **Chat Direto na Interface:** Opera dentro do Posto de Comando (`/chat`) com integração ao banco vetorial **Qdrant**.
   * **RAG Offline (Retrieval-Augmented Generation):** Permite conversar diretamente com os manuais de campo, acervos em Markdown e artigos da Wikipédia baixados localmente.
   * **Resiliência Máxima:** Quando nenhum modelo de IA está instalado ou o contêiner Ollama está desligado, a interface exibe o aviso claro `Nenhum modelo instalado` sem travar a tela ou emitir códigos de erro indevidos.

2. **Open WebUI (Multi-Modelos & APIs):**
   * **Ambiente Avançado Estilo ChatGPT:** Interface visual completa rodando na porta `3000` (ou proxy reverso integrado).
   * **Multi-Usuários e Histórico:** Criação de múltiplos chats simultâneos, upload de documentos, personalização de prompts de sistema (System Prompts) e suporte a modelos de visão e áudio.
   * **Isolamento de Contêiner:** Comunica-se diretamente com o serviço Ollama do host ou nós remotos.
