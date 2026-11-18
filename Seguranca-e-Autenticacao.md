# 🛡️ Segurança, Perfis & Níveis de Operador

A partir da versão **v1.0.29**, o **Nexus N.O.M.A.D.** conta com um sistema de autenticação multi-usuário profissional baseado em banco de dados relacional MySQL, com sessões criptográficas persistidas por IP e controle de permissões granular em 5 níveis táticos.

---

## 🔒 Bloquear Terminal vs. Deslogar (Trocar de Usuário)

O N.O.M.A.D. distingue com precisão duas operações de segurança críticas no cabeçalho superior:

![Terminal Militar Bloqueado](images/boot-e-seguranca/terminal-bloqueado.png)

### 1. Bloquear Terminal (`IconLock`)
* **Finalidade:** Pausa rápida de segurança quando o operador se ausenta temporariamente da estação de trabalho.
* **Comportamento:** O terminal é bloqueado imediatamente. Para desbloquear, **apenas a senha do último operador ativo é solicitada**.
* **Proteção:** Não é possível cadastrar novos usuários através da tela de bloqueio, impedindo que terceiros criem acessos não autorizados em computadores deixados destravados.

### 2. Deslogar / Trocar Usuário (`IconLogout`)
* **Finalidade:** Encerrar completamente a sessão de trabalho e liberar a estação para outro membro da equipe ou residência.
* **Comportamento:** Invalida o token de sessão ativo no banco de dados e abre a tela completa de autenticação com campos de **Usuário** e **Senha**.

---

## 👥 Tela de Perfil & Operadores (`/settings/profile`)

A página de **Perfil & Operadores** reúne o controle de credenciais, auditoria de sessões ativas e gestão de acessos locais:

![Painel de Perfil e Operadores](images/boot-e-seguranca/perfil-e-operadores-niveis.png)

### Recursos Disponíveis:
* **Identificação do Operador Conectado:** Exibe o nome exato do usuário, seu nível de autorização militar e o endereço IP da máquina conectada na rede local.
* **Alterar Minha Senha:** Formulário seguro com validação de senha atual, nova senha (mínimo de 4 caracteres) e confirmação, com atualização instantânea do hash `scrypt` no banco.
* **Controle de Sessões por IP:** Permite que diferentes computadores, notebooks e celulares na mesma rede doméstica possuam sessões ativas simultâneas sem conflito de credenciais.

---

## 🎖️ Hierarquia de Permissões (Nível 01 ao Nível 05)

O backend do N.O.M.A.D. implementa um middleware rigoroso (`OperatorPermissionMiddleware`) que valida as permissões antes de qualquer requisição de alteração:

| Nível | Denominação | Permissões & Capacidades |
| :--- | :--- | :--- |
| **Nível 05** | **ADMIN TOTAL (Comando-Geral)** | Controle irrestrito do servidor. Cria, edita e remove operadores; atualiza e reinicia o N.O.M.A.D.; altera configurações de rede, discos, Samba e Portainer; instala e exclui qualquer aplicativo ou acervo. |
| **Nível 04** | **INSTALAR & EXCLUIR** | Instala, reinicia e desinstala aplicações; baixa acervos ZIM, pacotes de mapas e modelos de IA; pode excluir arquivos de mídia e acervos. Não pode alterar configurações estruturais nem gerenciar usuários. |
| **Nível 03** | **INSTALAR (SEM EXCLUIR)** | Pode instalar novas aplicações e baixar acervos e modelos de IA; controla status (iniciar/pausar contêineres). Fica estritamente bloqueado de excluir qualquer dado, app ou mapa armazenado. |
| **Nível 02** | **OBSERVADOR** | Acesso de leitura e operação básica. Pode navegar em Mapas, consultar artigos no Kiwix, ler livros no Calibre e usar o Chat com IA. Não pode baixar, instalar nem excluir nada. |
| **Nível 01** | **RESTRITO** | Acesso mínimo para convidados ou estações públicas. Visualiza apenas o Painel Inicial com aplicativos liberados, sem acesso a nenhuma aba de configurações ou gerenciamento de discos. |

---

## 🛡️ Proteções de Dados e Segurança do Banco

* **Algoritmo de Hash Seguro:** As senhas nunca são gravadas em texto puro, sendo processadas com algoritmo `scrypt` derivado com salt seguro.
* **Cookies HTTP-Only:** Os tokens de sessão são protegidos com flags de segurança que impedem ataques de injeção de script (XSS).
* **Capitalização Preservada:** Os nomes de operadores respeitam integralmente a forma como foram cadastrados (letras maiúsculas e minúsculas preservadas na interface e validadas de forma segura na autenticação).
