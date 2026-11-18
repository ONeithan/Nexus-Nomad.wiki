# 🪖 Sequência de Boot Militar & Inicialização do Kernel

> **PROTOCOLO DE CHECAGEM DE HARDWARE, INTEGRIDADE DO KERNEL TÁTICO E INICIALIZAÇÃO MIL-STD-810H**

---

## ⚡ A Sequência de Boot Tática

Sempre que a interface do **Nexus N.O.M.A.D.** é carregada pela primeira vez no navegador (ou após uma reinicialização de contêiner), o sistema aciona o **Tactical Boot Gate** inspirado em terminais militares de campo:

![Sequência de Boot Militar Restaurando](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/boot-militar-restaurando.png)
*Figura 1: Sequência de boot militar executando diagnóstico de hardware, montagem de volumes e verificação de banco de dados.*

O terminal executa uma checagem sequencial de 5 subsistemas essenciais:

1. `[ 0.001024 ] BIOS MIL-STD-810H LOADED: HARDWARE SECURE ... OK`  
   Valida que a camada de orquestração do Docker está ativa e que os privilégios do socket `/var/run/docker.sock` foram concedidos ao contêiner.
2. `[ 0.014290 ] INITIALIZING NVME ENCRYPTED MATRIX (/dev/nvme0n1) ... OK`  
   Checa a saúde do disco raiz primário, calculando espaço livre e pontos de montagem disponíveis.
3. `[ 0.038182 ] MOUNTING ZIM SURVIVAL CORPUS ... OK`  
   Verifica a integridade da pasta `/storage/zim` e valida os links simbólicos para HDs secundários em `/mnt/nomad_storage`.
4. `[ 0.051940 ] NETWORK STATUS: RADIO SILENCE / LOCAL LAN ENFORCED ... OK`  
   Garante que o N.O.M.A.D. opere estritamente dentro da rede local, sem depender de conexões com provedores externos de telemetria.
5. `[ 0.078210 ] AUTH DATABASE: ONLINE (nomad_auth_db) ... OK`  
   Testa a conexão com o banco de dados MySQL de operadores e verifica se o operador mestre está provisionado.

---

## 🏁 Conclusão do Boot & Primeiro Provisionamento

Assim que todos os testes são concluídos com sucesso, o console libera o acesso operacional:

![Boot Militar Concluído](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/boot-militar-concluido.png)
*Figura 2: Conclusão do diagnóstico militar e liberação para login do operador de campo.*

### O Que Acontece a Seguir:
* **Se o sistema acabou de ser instalado:** O painel solicita a criação do **Operador Principal (Nível 05 // Comando-Geral)**, definindo o nome de usuário e a senha criptografada em MySQL.
* **Se o sistema já estiver configurado:** O painel redireciona diretamente para o Centro de Comando `/home` caso a sessão esteja salva, ou exibe o campo de senha para autenticação de campo.
