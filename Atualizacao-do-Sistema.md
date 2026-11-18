# 🔄 Atualização do Sistema (Pipeline Não-Destrutivo)

O processo de atualização do **Nexus N.O.M.A.D.** foi projetado sob os rigorosos princípios de não-destrutividade e manutenção de estado operacional contínuo.

---

## 🛡️ 1. Pipeline de Atualização em 3 Estágios

Acessível em `/system-update` ou no Posto de Comando:

![Atualização do Sistema Nexus N.O.M.A.D.](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/atualizacao-do-sistema.png)

### Os Três Estágios de Execução:
1. **Estágio 1 — Verificação de Versão e Integridade (SHA256):**
   * Consulta ao manifesto de versão oficial.
   * Verificação de hash criptográfico de todos os pacotes antes de iniciar a extração.
2. **Estágio 2 — Download e Migração de Esquema de Banco de Dados:**
   * Aplicação atômica de migrações no banco de dados MySQL local via AdonisJS/Lucid.
   * Criação de tabelas, índices e colunas sem exclusão ou perda de dados de operadores existentes.
3. **Estágio 3 — Hot-Reload de Serviços e Validação de Saúde:**
   * Reinicialização suave dos contêineres e do processo Node.js principal.
   * Restauração imediata do terminal sem necessidade de reconfiguração de Easy Setup.

---

## 🔒 2. Garantia de Preservação de Dados
Durante qualquer atualização de versão:
* Nenhuma pasta em `/nomad` (seus livros, mapas, ZIMs e downloads) é alterada ou sobrescrita.
* Seus usuários, senhas, chaves de API e temas permanecem 100% intactos no banco de dados persistido.
