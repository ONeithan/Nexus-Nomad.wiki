# ⚙️ Configurações Avançadas, Rede & Diagnósticos

O painel de **Configurações Avançadas** (`/settings`) concentra o controle de conectividade, diagnósticos de telemetria e o protocolo de sobrevivência eletrônica do hardware.

---

## 📡 1. Conectividade e Modo Silêncio de Rádio

![Configurações Avançadas e Conectividade](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/configuracoes-avancadas-conectividade.png)

### Controles Críticos de Rede:
* **Modo Silêncio de Rádio (Radio Silence):** Bloqueia imediatamente todo e qualquer tráfego de saída não solicitado (pings NTP, buscas de DNS públicas e checagens de versão), garantindo invisibilidade espectral da máquina na rede.
* **Teste Ativo de Conexão com a Internet:** Dispara um pacote de teste ICMP/HTTP controlado para validar se a conexão WAN externa está operacional, exibindo latência em milissegundos.
* **Inspetor de Interfaces de Rede:** Exibe endereços IP atribuídos (LAN, Wi-Fi, pontes Docker `docker0` e `nomad_default`), tráfego de entrada/saída (TX/RX) e endereços MAC físicos.

---

## 🛠️ 2. Diagnóstico & Extração de Logs de Suporte
* **Gerador de Relatório de Diagnóstico:** Compila em segundos a versão do kernel Linux, modelo do processador, contêineres ativos e integridade do banco MySQL em um arquivo de texto limpo para análise técnica de suporte.
