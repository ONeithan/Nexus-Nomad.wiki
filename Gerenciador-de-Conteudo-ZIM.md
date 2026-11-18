# 💾 Gerenciador de Conteúdo ZIM & Varredura de Discos

O **Gerenciador de Conteúdo ZIM** (/zim/manage ou aba Discos) é o painel de controle responsável pela indexação física, verificação de integridade e montagem dos arquivos .zim armazenados localmente no hardware do Nexus N.O.M.A.D.

---

## 📡 1. Varredura Automática de Discos Conectados

Quando um novo disco rígido externo, SSD portátil ou pendrive é conectado ao servidor, o Nexus N.O.M.A.D. permite escanear e catalogar todos os acervos existentes sem necessidade de comandos de terminal.

![Gerenciador de Conteúdo ZIM nos Discos](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/gerenciador-conteudo-zim-discos.png)

### Funcionalidades do Painel:
* **Rescan de Biblioteca:** O botão de recarregamento inspeciona o caminho /nomad/zim (e links simbólicos montados) procurando por novos arquivos terminados em .zim.
* **Identificação de Metadados:** Leitura do cabeçalho do arquivo para extrair o título real, data de compilação, tamanho em disco e idioma original.
* **Exclusão Segura:** Remoção de pacotes obsoletos com liberação instantânea de espaço no armazenamento.

---

## 📤 2. Upload Manual via Navegador

Caso o operador possua arquivos .zim previamente baixados em outro computador, não é necessário usar SSH ou linha de comando:
1. Acesse o **Gerenciador de Conteúdo ZIM**.
2. Clique na área de **Upload Manual de Arquivo .ZIM**.
3. Selecione o arquivo no computador local. O sistema transmitirá em blocos (chunks) diretamente para a pasta /nomad/zim/.
4. Após o término, o Kiwix registrará o novo livro instantaneamente no índice de leitura.
