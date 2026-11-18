# 🛡️ Segurança, Autenticação & Níveis de Operador

> **ARQUITETURA DE CONTROLE DE ACESSO, BANCO RELACIONAL E HIERARQUIA DE AUTORIZAÇÃO MILITAR**

---

## 🔐 Fundamentos da Segurança no Nexus N.O.M.A.D.

O sistema de segurança do N.O.M.A.D. foi inteiramente remodelado para oferecer proteção robusta de padrão militar:

* **Banco de Dados Real (MySQL):** Todos os operadores, níveis de acesso, perfis e permissões são persistidos na tabela `users` do banco relacional, garantindo integridade e eliminando falhas de armazenamento volátil.
* **Criptografia `scrypt`:** Nenhuma senha é armazenada em texto plano. As credenciais passam por hashing criptográfico com sal aleatório e alto fator de custo computacional antes de serem salvas.
* **Isolamento de Sessão por Dispositivo:** O sistema mantém cookies de sessão `httpOnly` e `SameSite` seguros, permitindo que operadores diferentes utilizem o N.O.M.A.D. em múltiplos computadores da mesma rede local simultaneamente com privilégios distintos.

---

## 🔒 Bloqueio de Terminal vs. Deslogar (Logout): A Diferença Crítica

No N.O.M.A.D., a segurança de campo opera com duas barreiras distintas:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/terminal-bloqueado.png
*Figura 1: Tela de Bloqueio Tático do Console com exigência de credenciais do operador ativo.*

### 1. Bloquear Console (Terminal Lock)
* **Quando usar:** Ao se afastar temporariamente da estação de trabalho ou do notebook de campo.
* **Como funciona:** O N.O.M.A.D. congela a interface operacional sob uma camada CRT com scanlines e exige a senha do **último operador autenticado**.
* **Proteção:** Impede que terceiros mexam nas aplicações sem autorização, sem fechar os processos em segundo plano ou encerrar a sessão de trabalho.
* **Regra de Segurança:** Na tela de console bloqueado, o campo de usuário é fixo (não editável) e **não existe botão de cadastrar novos operadores**. Somente quem bloqueou pode desbloquear.

### 2. Deslogar Operador (Logout)
* **Quando usar:** Ao encerrar o turno de trabalho para que outro membro da equipe ou família utilize o N.O.M.A.D. com sua própria conta.
* **Como funciona:** Encerra a sessão ativa, limpa os tokens do navegador e redireciona para a tela inicial de autenticação, permitindo a seleção ou inserção de qualquer operador cadastrado.

---

## 🎖️ A Matriz de 5 Níveis de Autorização Militar

Para garantir que o N.O.M.A.D. possa ser compartilhado com familiares, equipes de campo ou outros usuários na mesma residência/rede local sem riscos de desconfiguração, o sistema implementa 5 níveis estritos de autorização:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/perfil-e-operadores-niveis.png
*Figura 2: Gerenciador de Operadores de Campo na tela de Perfil com atribuição de Níveis de 01 a 05.*

| Nível de Autorização | Título Operacional | Privilégios & Capacidades no N.O.M.A.D. | O que NÃO Pode Fazer |
| :---: | :--- | :--- | :--- |
| **NÍVEL 05** | **COMANDO-GERAL** | Acesso total e irrestrito. Criação, edição e exclusão de novos operadores; atualização do sistema; mapeamento de discos secundários; reinicialização do kernel; exclusão de volumes de dados; instalação e remoção de qualquer contêiner Docker. | *Nenhuma restrição.* |
| **NÍVEL 04** | **OPERAÇÕES TÁTICAS** | Instalação e remoção de aplicações na Central de Aplicativos; inicialização e parada de contêineres; download de acervos ZIM, mapas e modelos de IA; envio de arquivos para a biblioteca. | Não pode alterar discos do sistema, gerenciar operadores ou atualizar o N.O.M.A.D. |
| **NÍVEL 03** | **ESPECIALISTA TÉCNICO** | Acesso completo a todas as ferramentas já instaladas (IT-Tools, CyberChef, Stirling PDF, Calibre); visualização de logs e telemetria no Dozzle; uso pleno do assistente de IA e chat. | Não pode instalar novas aplicações no Docker nem remover contêineres ativos. |
| **NÍVEL 02** | **OPERADOR DE CAMPO** | Consulta à enciclopédia Kiwix (Wikipédia); navegação na cartografia offline Protomaps; acesso a canais educacionais do Kolibri e bibliotecas de e-books. | Não tem acesso a configurações de rede, logs de contêineres ou terminais. |
| **NÍVEL 01** | **OBSERVADOR / CONSULTA** | Modo somente-leitura estrito. Leitura de artigos e documentos públicos da biblioteca ZIM. | Não pode alterar temas, cadastrar favoritos, disparar downloads ou criar sessões de IA. |

---

## 👥 Gerenciando Operadores na Central de Perfil (`/settings/profile`)

O gerenciamento de contas é realizado exclusivamente pelo operador **Nível 05 (Comando-Geral)** através da página `/settings/profile`:

### Como Cadastrar um Novo Operador:
1. No menu lateral de configurações, acesse **Perfil & Operadores**.
2. No card **Cadastrar Novo Operador de Campo**, preencha:
   * **Identificador / Nome de Usuário:** (ex: `operador_sala`, `medico_campo`, `filho_estudos`).
   * **Nível de Autorização:** Selecione entre `Nível 01` a `Nível 04`.
   * **Senha de Campo:** Defina a senha de acesso inicial.
3. Clique em **+ Cadastrar Operador no Banco**.
4. A conta é criada instantaneamente no MySQL e exibida na tabela de operadores ativos.

### Como Alterar Senhas ou Excluir Acessos:
* Para alterar a senha de qualquer operador, clique no botão **Editar** correspondente na lista, insira a nova senha e confirme.
* Para revogar um acesso, clique no botão vermelho **Excluir Operador**. O operador mestre principal não pode ser excluído por medidas de segurança.
