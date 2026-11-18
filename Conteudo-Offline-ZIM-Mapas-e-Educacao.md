# 📚 Conteúdo Offline: ZIM, Wikipédia, Kolibri & Mapas

Um dos maiores diferenciais do **Nexus N.O.M.A.D.** é sua capacidade de transformar qualquer computador portátil ou servidor em uma **Arca do Conhecimento Humano**, totalmente funcional sem internet.

---

## 📖 Explorador de Conteúdo ZIM & Wikipédia (`/settings/zim/remote-explorer`)

O formato ZIM (*openZIM*) comprime terabytes de páginas da internet, imagens e enciclopédias inteiras em arquivos compactos e pesquisáveis localmente pelo Kiwix.

### 1. Pacotes Curados da Wikipédia
A central divide a Wikipédia em pacotes adaptados para qualquer tamanho de armazenamento disponível:

![Explorador de Conteúdo ZIM - Wikipédia](images/conteudo-offline-zim-mapas/explorador-zim-wikipedia.png)

* **Wikipédia em Português (Essencial - Top 50.000):** ~850 MB — Os 50.000 artigos mais consultados em português, rápido e ultraleve.
* **Wikipédia em Português Completa (Sem Imagens):** ~13.9 GB — Mais de 1,1 milhão de artigos na íntegra, ideal para equilíbrio entre conteúdo e espaço em disco.
* **Wikipédia em Português Integral (Com Todas as Imagens):** ~45.4 GB — A enciclopédia definitiva com fotos e ilustrações em alta resolução.
* **Wikipédia em Inglês (Compacta):** ~12.2 GB — Referência mundial secundária condensada com mais de 6 milhões de artigos.

### 2. Coleções Curadas de Conteúdo Adicional
O N.O.M.A.D. disponibiliza pacotes temáticos com seleção em 3 níveis (*Essencial*, *Padrão* e *Completo*):

![Conteúdo Adicional Curado](images/conteudo-offline-zim-mapas/explorador-zim-conteudo-adicional.png)

* 🩺 **Medicina & Saúde:** Enciclopédias de emergência médica, primeiros socorros, guias cirúrgicos e farmacológicos (331 MB a 6.9 GB).
* 🏕️ **Sobrevivência & Preparação:** Manuais de campo militares, técnicas de purificação de água, abrigo e navegação (2.3 GB a 14.5 GB).
* 🎓 **Educação & Referência:** Enciclopédias gerais, materiais de física, química, biologia e história (3 GB a 46.4 GB).
* 🔧 **Oficina, Reparos & Faça Você Mesmo:** Manuais de mecânica veicular, marcenaria, elétrica e eletrônica (420 MB a 5.6 GB).
* 🌾 **Agricultura & Alimentação:** Técnicas de cultivo hidropônico, conservação de alimentos e agroecologia (40 MB a 9.2 GB).
* 💻 **Computação & Tecnologia:** Documentações completas de linguagens (Python, Rust, JavaScript, Linux) e redes (22 MB a 4.5 GB).

### 3. Catálogo Global Kiwix & Busca Remota
Para além das coleções recomendadas, o N.O.M.A.D. conecta-se ao acervo mundial do Kiwix, permitindo filtrar por idioma, tamanho e realizar downloads individuais ou em lote pelo botão **Baixar Tudo**:

![Catálogo Completo Kiwix](images/conteudo-offline-zim-mapas/explorar-catalogo-kiwix.png)

---

## 🗄️ Gerenciador de Conteúdo ZIM Local (`/settings/zim`)

Permite visualizar os arquivos `.zim` que já estão baixados e montados no servidor:

![Gerenciador de Conteúdo ZIM Local](images/conteudo-offline-zim-mapas/gerenciador-conteudo-zim-discos.png)

* **Disco Ativo da Biblioteca:** Informa exatamente em qual partição a pasta de ZIMs está gravada (ex: link simbólico ativo para o HD secundário `/mnt/nomad_storage/zim`).
* **Enviar Arquivo ZIM:** Permite fazer upload de arquivos `.zim` que você já tenha no seu computador diretamente para a biblioteca do servidor.
* **Reescanear Biblioteca:** Atualiza o índice do Kiwix na hora para detectar novos arquivos adicionados manualmente via pen drive ou Samba.

---

## 🎓 Central de Conteúdo Educacional Kolibri

O N.O.M.A.D. integra o **Kolibri**, a mais poderosa plataforma de educação offline do mundo (com suporte a videoaulas, exercícios interativos e acompanhamento de alunos):

![Central de Conteúdo Kolibri](images/conteudo-offline-zim-mapas/central-conteudo-kolibri.png)

### Principais Canais Pré-Configurados em PT-BR:
* **Khan Academy em Português:** Cursos completos de matemática do fundamental ao superior, física, química, biologia e programação.
* **Wikipédia para Escolas:** Artigos selecionados e alinhados à grade curricular escolar.
* **Simulações Interativas PhET:** Laboratórios virtuais e interativos de física e matemática para aprendizado visual.
* **Leitura e Alfabetização StoryWeaver:** Centenas de livros ilustrados infantis traduzidos para o português.

---

## 🗺️ Gerenciador de Mapas Offline (`/settings/maps`)

A cartografia do N.O.M.A.D. é alimentada pelo formato **Protomaps / PMTiles**, proporcionando navegação vetorial fluida com zoom profundo sem depender de conexões com provedores de mapas:

![Gerenciador de Mapas Offline](images/conteudo-offline-zim-mapas/gerenciador-de-mapas-offline.png)

* **Cobertura de Mapa Global (130 GB):** Pacote mundial completo com todos os continentes, países, cidades e rodovias do planeta.
* **Baixar por País ou Região:** Opção inteligente que permite baixar blocos específicos (apenas o Brasil, América do Sul ou países vizinhos), economizando dezenas de gigabytes de espaço em disco.
* **Regiões de Mapas Curadas:** Atalhos diretos para pacotes regionais pré-processados.
* **Vínculo com HD Secundário:** O N.O.M.A.D. direciona os arquivos de mapas automaticamente para a pasta `/storage/maps`, podendo ser mapeada para qualquer disco externo em 1 clique.
