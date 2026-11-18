# ⚙️ Configurações do Sistema, Atualizações & Temas Táticos

O painel de configurações do **Nexus N.O.M.A.D.** reúne o controle de manutenção, conectividade e personalização visual da plataforma.

---

## 🔄 Atualização do Sistema Sem Perda de Dados (`/settings/update`)

O N.O.M.A.D. implementa um ciclo de vida de atualização seguro e transparente:

![Tela de Atualização do Sistema](images/configuracoes-e-sistema/atualizacao-do-sistema.png)

### As 3 Etapas de uma Atualização:
1. **Baixar Imagens Mais Recentes:** Faz o pull das imagens oficiais mais novas do repositório no GitHub Container Registry (`ghcr.io/oneithan/nexus-nomad`).
2. **Recriar Contêineres:** Recria os contêineres preservando integralmente todos os volumes montados, bancos de dados MySQL/SQLite, links simbólicos de HDs e acervos ZIM.
3. **Recarregamento Automático:** Assim que os novos contêineres sobem e passam no healthcheck, a página se atualiza sozinha no navegador.

> [!TIP]
> **Lembrete de Segurança:** Embora o processo seja desenhado para ser idempotente e seguro, recomenda-se realizar cópias de segurança periódicas da pasta `/storage` antes de grandes saltos de versão.

---

## 🌐 Configurações Avançadas & Conectividade (`/settings/advanced`)

Ajuste o comportamento de diagnóstico de rede para ambientes estritamente isolados:

![Configurações Avançadas de Rede](images/configuracoes-e-sistema/configuracoes-avancadas-conectividade.png)

### Como Funciona a Verificação de Conexão:
* **Uso Comum (Recomendado):** Consulta em paralelo 3 endpoints confiáveis (Cloudflare `1.1.1.1/cdn-cgi/trace`, GitHub API e site do projeto). Se qualquer um responder, o sistema detecta conectividade WAN para permitir a verificação de versões e catálogo.
* **Rede Restrita / VPN / Firewall Corporativo:** Se sua rede bloqueia a Cloudflare, informe uma URL permitida personalizada (ex: `https://www.google.com/generate_204`) para checagem de saída.
* **Operação 100% Off-Grid:** Se o servidor estiver operando em um abrigo ou local isolado sem nenhuma conexão externa, nenhuma configuração é necessária — o N.O.M.A.D. opera em silêncio de rádio total sem emitir erros ou travas.

---

## 🎨 Temas & Interface Visual do Sistema (`/settings/themes`)

Personalize instantaneamente a estética de todo o sistema sem necessidade de recarregar páginas:

![Temas e Interface do Sistema](images/configuracoes-e-sistema/temas-e-interface-militar.png)

### Paletas Disponíveis:
1. **Militar Tático (MIL-STD-810H) — Padrão do Sistema:**
   * Chassi blindado em *Olive Drab* (`#1e2520`) e *Chumbo* (`#141715`), com detalhes de destaque em *Coyote Tan* (`#c2a677`) e *Ranger Green* (`#7d9680`), cantos chanfrados em 45º e efeito scanline CRT.
2. **Padrão NOMAD (Modo Claro):**
   * Fundo areia do deserto claro com painéis em verde oliva e terracota, ideal para ambientes abertos sob luz solar intensa.
3. **Padrão NOMAD Noturno (Night Ops):**
   * Tons profundos em carvão quente e tipografia creme suave, projetado para reduzir a fadiga visual em operações noturnas prolongadas.
