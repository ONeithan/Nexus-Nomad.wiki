# 🚀 Instalação, Boot Militar & Primeiro Acesso

O **Nexus N.O.M.A.D.** foi arquitetado para ser implantado de forma simples em qualquer servidor doméstico, notebook antigo de campo ou máquina dedicada rodando Linux com Docker.

---

## 🛠️ Requisitos de Sistema Recomendados

* **Processador:** 2 Cores / 4 Threads (Intel Core i3/i5 ou AMD Ryzen equivalentes).
* **Memória RAM:** Mínimo de 4 GB (8 GB ou mais recomendado para rodar múltiplos contêineres e modelos de IA).
* **Armazenamento:** 
  * 32 GB para o sistema base e contêineres essenciais.
  * 1 TB+ em SSD/HD secundário para acervos completos (Wikipédia com imagens ~45 GB, mapas globais ~130 GB, bibliotecas ZIM e vídeos educativos).
* **Ambiente de Execução:** Docker Engine & Docker Compose ou Portainer.

---

## 💻 Como Subir a Imagem Oficial do N.O.M.A.D.

Você pode rodar a imagem oficial compilada diretamente do GitHub Packages:

```yaml
services:
  nomad_admin:
    image: ghcr.io/oneithan/nexus-nomad:latest
    container_name: nomad_admin
    restart: unless-stopped
    ports:
      - "8080:80"
      - "9999:9999"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /opt/project-nomad/storage:/app/storage
      - /mnt/nomad_storage:/mnt/nomad_storage
    environment:
      - NODE_ENV=production
      - PORT=80
```

Após executar `docker compose up -d`, acesse no navegador:
`http://IP-DO-SERVIDOR:8080`

---

## 🎖️ A Sequência de Boot Tático (Padrão Militar MIL-STD-810H)

Ao carregar o sistema, o N.O.M.A.D. executa uma sequência de inicialização militar completa pelo componente `TacticalBootGate`:

![Boot Militar - Restaurando Sessão](images/boot-e-seguranca/boot-militar-restaurando.png)

### Etapas da Inicialização:
1. **BIOS MIL-STD-810H LOADED:** Verificação de integridade do hardware de campo.
2. **INITIALIZING NVME ENCRYPTED MATRIX:** Montagem das partições de dados em modo Read/Write.
3. **MOUNTING ZIM SURVIVAL CORPUS:** Verificação e indexação dos volumes ZIM disponíveis para leitura offline.
4. **RADIO SILENCE / LOCAL LAN ENFORCED:** Isolamento de rede garantindo que nenhuma requisição vaze para servidores externos não autorizados.
5. **AUTH DATABASE ONLINE:** Verificação e conexão com a tabela de credenciais de operadores no MySQL.

![Boot Militar - Concluído 100%](images/boot-e-seguranca/boot-militar-concluido.png)

Assim que o indicador atinge 100%, o sistema libera o acesso ao Centro de Comando.

---

## 🧑‍💻 Primeiro Provisionamento do Operador Mestre

Na primeira execução de uma nova instalação, o console do terminal interativo solicita o cadastro do primeiro operador:

1. **Definição de Identificador:** Digite o nome de usuário do operador de campo (ex: `Operador-01`).
2. **Definição de Senha Mestra:** Digite e confirme uma senha segura.
3. **Gravação Criptográfica:** A credencial é persistida com algoritmo de hash `scrypt` com salt aleatório na tabela `nomad_operators` do banco de dados MySQL interno, atribuindo automaticamente o **Nível 05 // ADMIN TOTAL (Comando-Geral)**.
4. **Persistência de Sessão:** Um cookie HTTP seguro com identificador de sessão único é gravado para permitir navegação contínua na sua estação de trabalho.
