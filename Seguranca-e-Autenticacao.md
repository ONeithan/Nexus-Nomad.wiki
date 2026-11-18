# 🔐 Segurança, Banco MySQL & Bloqueio vs Logout

> **ARQUITETURA DE CONTROLE DE ACESSO, BANCO RELACIONAL E PROTEÇÃO DE SESSÕES**

---

## 🛡️ Fundamentos da Segurança no Nexus N.O.M.A.D.

O sistema de segurança do N.O.M.A.D. foi remodelado para oferecer proteção robusta de padrão militar:

* **Banco de Dados Real (MySQL):** Todos os operadores, níveis de acesso, perfis e permissões são persistidos na tabela `users` do banco relacional, garantindo integridade e eliminando falhas de armazenamento volátil.
* **Criptografia `scrypt`:** Nenhuma senha é armazenada em texto plano. As credenciais passam por hashing criptográfico com sal aleatório e alto fator de custo computacional antes de serem salvas.
* **Isolamento de Sessão por Dispositivo:** O sistema mantém cookies de sessão `httpOnly` e `SameSite` seguros, permitindo que operadores diferentes utilizem o N.O.M.A.D. em múltiplos computadores da mesma rede local simultaneamente com privilégios distintos.

---

## 🔒 Bloqueio de Terminal vs. Deslogar (Logout): A Diferença Crítica

No N.O.M.A.D., a segurança de campo opera com duas barreiras distintas:

![Terminal Bloqueado](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/terminal-bloqueado.png)
*Figura 1: Tela de Bloqueio Tático do Console com exigência de credenciais do operador ativo.*

### 1. Bloquear Console (Terminal Lock)
* **Quando usar:** Ao se afastar temporariamente da estação de trabalho ou do notebook de campo.
* **Como funciona:** O N.O.M.A.D. congela a interface operacional sob uma camada CRT com scanlines e exige a senha do **último operador autenticado**.
* **Proteção:** Impede que terceiros mexam nas aplicações sem autorização, sem fechar os processos em segundo plano ou encerrar a sessão de trabalho.
* **Regra de Segurança:** Na tela de console bloqueado, o campo de usuário é fixo (não editável) e **não existe botão de cadastrar novos operadores**. Somente quem bloqueou pode desbloquear.

### 2. Deslogar Operador (Logout)
* **Quando usar:** Ao encerrar o turno de trabalho para que outro membro da equipe ou família utilize o N.O.M.A.D. com sua própria conta.
* **Como funciona:** Encerra a sessão ativa, limpa os tokens do navegador e redireciona para a tela inicial de autenticação, permitindo a seleção ou inserção de qualquer operador cadastrado.
