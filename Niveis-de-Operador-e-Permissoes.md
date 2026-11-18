# 🎖️ Matriz Militar: Níveis 01 a 05 & Gestão de Contas

> **HIERARQUIA DE AUTORIZAÇÃO MILITAR, PERMISSÕES POR PERFIL E CADASTRO DE OPERADORES**

---

## 🎖️ A Matriz de 5 Níveis de Autorização Militar

Para garantir que o N.O.M.A.D. possa ser compartilhado com familiares, equipes de campo ou outros usuários na mesma residência/rede local sem riscos de desconfiguração, o sistema implementa 5 níveis estritos de autorização:

![Gerenciador de Operadores de Campo e Níveis](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/perfil-e-operadores-niveis.png)
*Figura 1: Gerenciador de Operadores de Campo na tela de Perfil com atribuição de Níveis de 01 a 05.*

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
