# 📥 Fila de Downloads & Limpeza Automática (.TMP)

O gerenciamento de downloads de grandes acervos em ambientes de internet instável (via rádio, celular 4G/5G ou satélite de baixa órbita) exige resiliência máxima e controle de banda.

---

## 📊 1. Fila de Downloads em Tempo Real

Acessível através do Gerenciador de Downloads do N.O.M.A.D.:

![Gerenciador de Downloads e Limpeza TMP](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/gerenciador-downloads-fila-tmp.png)

### Capacidades da Fila:
* **Download Segmentado Multi-Thread:** Acelera a transferência dividindo arquivos grandes em partes simultâneas.
* **Pausa e Retomada Automática:** Se o link cair ou a energia oscilar, o download recomeça exatamente do último byte gravado.
* **Indicadores Visuais:** Porcentagem concluída, taxa de transferência em tempo real (MB/s) e estimativa de tempo restante (ETA).

---

## 🧹 2. Detecção e Limpeza de Arquivos Corrompidos (.tmp)

Quando um download sofre corte brusco de energia ou interrupção forçada, arquivos parciais com extensão .tmp podem ficar órfãos, consumindo espaço vital do disco.

### O N.O.M.A.D. introduz o Sanitizador de Downloads:
* **Varredura Proativa:** Inspeciona periodicamente os diretórios de download identificando arquivos .tmp sem processo ativo associado.
* **Botão Limpar Arquivos Temporários:** Com um único clique, todos os resíduos incompletos são expurgados com segurança, liberando o armazenamento para novas operações sem afetar downloads em andamento.
