# 🌐 Explorador ZIM & Wikipédia Completa Offline

O formato **.ZIM** (Zeno IMproved) é o padrão de preservação de alta compressão adotado pelo projeto Kiwix para empacotar enciclopédias completas, portais educacionais e bibliotecas técnicas em arquivos únicos navegáveis sem conexão à internet.

O **Nexus N.O.M.A.D.** possui um explorador nativo em /zim integrado ao motor Kiwix, permitindo busca instantânea e leitura fluida de todo o conhecimento humano.

---

## 📖 1. Versões da Wikipédia em Português

O sistema suporta e disponibiliza três modalidades pré-configuradas da Wikipédia em língua portuguesa, atendendo a diferentes capacidades de armazenamento:

![Explorador ZIM - Wikipédia em Português](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/explorador-zim-wikipedia.png)

| Edição | Tamanho Aproximado | Conteúdo Incluso | Cenário Operacional Recomendado |
| :--- | :--- | :--- | :--- |
| **Wikipédia Maxi (Completa)** | ~45 GB a 52 GB | Todos os artigos + Todas as imagens em alta resolução | Servidores de Base Fixa, HDs de 1TB+ |
| **Wikipédia Nopic (Sem Imagens)** | ~14 GB | Todos os artigos completos + tabelas + fórmulas KaTeX | Mini-PCs de campo, SSDs de 256GB/512GB |
| **Wikipédia Mini (Resumo)** | ~850 MB a 1.2 GB | Primeiros parágrafos e introduções essenciais | Pendrives de emergência, cartões MicroSD |

### Recursos da Interface:
* **Download com 1 Clique:** O botão de download baixa o arquivo diretamente para o diretório /nomad/zim no disco configurado.
* **Barra de Progresso e Velocidade:** Monitoramento da taxa de transferência em megabytes por segundo (MB/s).
* **Montagem Automática:** Assim que o download é concluído, o catálogo do Kiwix recarrega e o livro digital fica imediatamente acessível para leitura.

---

## 🗃️ 2. Acervos Adicionais Integrados

Além da enciclopédia geral, o N.O.M.A.D. disponibiliza pacotes temáticos especializados para situações de isolamento ou desastre:

![Acervos ZIM Adicionais](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/explorador-zim-conteudo-adicional.png)

1. **Wikivoyage:** Guias geográficos de todas as cidades e regiões do mundo, mapas locais e rotas de deslocamento.
2. **Wikcionário & Wikisource:** Dicionário completo de língua portuguesa e biblioteca de obras de domínio público.
3. **Manuais de Sobrevivência & Engenharia:** Guias práticos de purificação de água, geração de energia solar e eólica, agricultura urbana e soldagem.
4. **Stack Exchange & SuperUser:** Bases de resolução de problemas de computação, eletrônica e programação para suporte técnico em campo.

---

## 🔍 3. Catálogo Global Kiwix

Através do botão **Explorar Catálogo Kiwix**, o operador pode acessar o repositório global com mais de 5.000 títulos em dezenas de idiomas:

![Catálogo Kiwix Integrado](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/explorar-catalogo-kiwix.png)

* **Busca por Palavra-Chave:** Localize pacotes por idioma (ex: por para português), tema ou autor.
* **Filtros por Categoria:** Medicina, Ciência, Literatura, História, Tecnologia.
* **Compatibilidade 100%:** Arquivos baixados são preservados como arquivos físicos .zim, podendo ser copiados para qualquer pendrive e lidos no celular com o app Kiwix.
