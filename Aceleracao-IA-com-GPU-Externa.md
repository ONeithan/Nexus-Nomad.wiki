# 🚀 Aceleração de IA com GPU Externa na Rede Local

Mini-PCs de baixo consumo (como Intel N100, Raspberry Pi 5 ou mini estações x86) são perfeitos para rodar o **Nexus N.O.M.A.D.** devido ao baixo consumo elétrico (15W a 25W), mas possuem poder limitado para inferência de LLMs pesadas (modelos de 7B a 70B parâmetros).

O Nexus N.O.M.A.D. permite desacoplar a IA, utilizando a GPU NVIDIA de um PC Gamer ou workstation Windows/Linux conectado à mesma rede local para gerar respostas ultra-rápidas!

---

## 🛠️ Passo a Passo de Configuração:

### 1. No PC Gamer / Estação com GPU NVIDIA (Host de Inferência)
1. Instale o [Ollama](https://ollama.com) no seu Windows ou Linux.
2. No Windows, configure a variável de ambiente do sistema para permitir conexões externas:
   * Abra o menu Iniciar e busque por **Variáveis de Ambiente do Sistema**.
   * Clique em **Variáveis de Ambiente** -> em *Variáveis de Usuário*, clique em **Novo**.
   * Nome da variável: `OLLAMA_HOST`
   * Valor da variável: `0.0.0.0:11434`
3. Reinicie o aplicativo Ollama pela bandeja do sistema (System Tray).
4. Libere a porta `11434` no Firewall do Windows (Regra de Entrada TCP na porta 11434).
5. Baixe os modelos desejados no terminal do Windows:
   ```cmd
   ollama pull llama3:8b
   ollama pull qwen2.5:7b
   ollama pull phi3:mini
   ```

### 2. No Nexus N.O.M.A.D. (Posto de Comando)
1. Acesse o menu **Configurações de IA & Modelos** no N.O.M.A.D.
2. Altere o endereço do Ollama de `http://localhost:11434` para o IP da sua máquina com GPU:
   ```text
   http://192.168.1.150:11434
   ```
3. O N.O.M.A.D. detectará instantaneamente todos os modelos instalados na sua GPU gamer com velocidade total de inferência (30 a 80 tokens/segundo via VRAM CUDA)!
