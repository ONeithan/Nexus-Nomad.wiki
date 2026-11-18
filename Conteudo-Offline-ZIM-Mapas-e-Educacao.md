# 📚 Conteúdo Offline: ZIM, Wikipédia, Kolibri & Mapas

> **A ARCA DO CONHECIMENTO HUMANO: ENCICLOPÉDIAS, MANUAIS MÉDICOS, EDUCAÇÃO INTERATIVA E CARTOGRAFIA VETORIAL 100% OFF-GRID**

---

## 🏛️ O Que é o Formato ZIM e Por Que Ele é Vital?

O formato **openZIM** é o padrão internacional utilizado pelo **Kiwix** para comprimir terabytes de acervos da internet em arquivos únicos de alta densidade (`.zim`).

Dentro de um único arquivo `.zim`, você tem acesso a:
* **Milhões de páginas HTML indexadas** com busca instantânea por palavras no título ou corpo do texto.
* **Todas as imagens e tabelas originais** comprimidas com alta eficiência.
* **Operação 100% autônoma:** Nenhum byte de dados é solicitado da internet. Se o mundo inteiro ficar offline, sua enciclopédia continuará intacta.

---

## 📖 Explorador de Conteúdo ZIM & Wikipédia (`/settings/zim/remote-explorer`)

O N.O.M.A.D. organiza os acervos da Wikipédia e manuais técnicos em pacotes modulares:

### 1. Pacotes Curados da Wikipédia

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/explorador-zim-wikipedia.png
*Figura 1: Seleção de pacotes da Wikipédia com tamanhos, estimativa de download e botão de provisionamento direto.*

| Pacote da Wikipédia | Tamanho Aprox. | Conteúdo Incluído | Indicação de Uso |
| :--- | :---: | :--- | :--- |
| **Wikipédia em Português (Essencial)** | **~850 MB** | Os 50.000 artigos mais lidos e consultados da Wikipédia em português. | Dispositivos com pouco espaço ou pen drives de emergência. |
| **Wikipédia em Português (Sem Imagens)** | **~13.9 GB** | Mais de **1,1 milhão de artigos na íntegra** com todas as tabelas e fórmulas (apenas as fotos são removidas). | **Recomendado para a maioria dos homelabs:** excelente equilíbrio entre espaço e profundidade de conteúdo. |
| **Wikipédia em Português (Integral / Maxi)**| **~45.4 GB** | A enciclopédia definitiva: todos os artigos com todas as imagens, mapas e fotografias em alta resolução. | Servidores com HD secundário de 500 GB ou mais. |
| **Wikipédia em Inglês (Compacta)** | **~12.2 GB** | Mais de 6 milhões de artigos resumidos da Wikipédia anglófona. | Referência global complementar para termos técnicos e artigos internacionais. |

---

### 2. Coleções Curadas de Conteúdo Adicional (Manuais de Campo & Saúde)

Além da Wikipédia, o N.O.M.A.D. disponibiliza pacotes temáticos organizados em 3 níveis de profundidade (*Essencial*, *Padrão* e *Completo*):

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/explorador-zim-conteudo-adicional.png
*Figura 2: Coleções de conteúdo adicional — Medicina, Sobrevivência, DIY, Agricultura e Computação.*

* 🩺 **Medicina & Saúde:** Enciclopédias de emergência médica, manuais cirúrgicos de campo, primeiros socorros em trauma, diagnóstico clínico e farmacologia offline.
* 🏕️ **Sobrevivência & Preparação:** Manuais de campo militares (FM/US Army), técnicas de purificação de água, abrigos de emergência, navegação celeste e conservação de alimentos.
* 🔧 **Oficina & Reparos (DIY):** Manuais de mecânica automotiva, eletricidade predial, marcenaria, serralheria e eletrônica básica para manutenção autônoma.
* 🌾 **Agricultura & Alimentação:** Técnicas de cultivo hidropônico e agroecológico, criação de pequenos animais, conservação de sementes e desidratação de alimentos.
* 💻 **Computação & Tecnologia:** Documentações completas de linguagens de programação (Python, Rust, C++, JavaScript), manuais de redes e guias de administração Linux.

---

### 3. Catálogo Global Kiwix & Download em Lote

Para quem deseja explorar os milhares de outros acervos mantidos pela comunidade internacional do Kiwix:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/explorar-catalogo-kiwix.png
*Figura 3: Catálogo global do Kiwix com filtros por idioma, tamanho de arquivo e botão "Baixar Tudo".*

* **Filtros por Idioma:** Filtre facilmente apenas arquivos em Português (`pt`), Espanhol (`es`) ou Inglês (`en`).
* **Botão "Baixar Tudo":** Permite enfileirar todos os acervos da categoria com um único clique. Os downloads são gerenciados sequencialmente na Central de Downloads.

---

## 🗄️ Gerenciador de Conteúdo ZIM Local (`/settings/zim`)

Painel para administrar os arquivos `.zim` que já estão armazenados no seu computador ou servidor:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/gerenciador-conteudo-zim-discos.png
*Figura 4: Gerenciador de ZIMs local exibindo disco ativo, link simbólico e botão de upload manual.*

* **Identificação de Disco Ativo:** Exibe em qual disco físico a biblioteca está alocada (ex: link simbólico ativo apontando para `/mnt/nomad_storage/zim`).
* **Upload Manual de Arquivos ZIM:** Permite enviar arquivos `.zim` que você baixou previamente em outro computador diretamente pelo navegador.
* **Reescanear Biblioteca:** Força o Kiwix a reindexar a pasta imediatamente, tornando qualquer novo arquivo adicionado visível no catálogo em segundos.

---

## 🎓 Central de Educação Offline Kolibri (`/kolibri` na porta `:8085`)

O N.O.M.A.D. integra nativamente o **Kolibri**, a principal plataforma mundial de educação autônoma:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/central-conteudo-kolibri.png
*Figura 5: Central de Conteúdo Kolibri com os 4 canais educacionais integrados em português.*

### 📚 Principais Canais Homologados em PT-BR:
1. **Khan Academy em Português:** Mais de 5.000 videoaulas e centenas de milhares de exercícios práticos de matemática (da pré-escola ao cálculo universitário), física, química, biologia e introdução à programação.
2. **Wikipédia para Escolas:** Seleção pedagógica de artigos da Wikipédia revisados e categorizados por faixa etária e matéria escolar.
3. **Simulações Interativas PhET (Universidade do Colorado):** Laboratórios virtuais e simulações interativas em HTML5 para demonstrar visualmente leis da gravidade, circuitos elétricos, reações químicas e ondas mecânicas.
4. **StoryWeaver (Pratham Books):** Centenas de livros ilustrados infantis em português para alfabetização e incentivo à leitura de crianças.

---

## 🗺️ Gerenciador de Cartografia & Mapas Offline (`/settings/maps`)

A cartografia vetorial do N.O.M.A.D. é alimentada pelo ecossistema **Protomaps / PMTiles**, proporcionando mapas mundiais interativos sem rastreamento e sem internet:

https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/gerenciador-de-mapas-offline.png
*Figura 6: Gerenciador de Mapas Offline com opção de mapa mundial completo ou download por país/região.*

* **Mapa Global do Planeta (130 GB):** Contém todas as rodovias, cidades, curvas de nível, rios e fronteiras do mundo inteiro com zoom até o nível de ruas.
* **Download Seletivo por País ou Região:** Economize centenas de gigabytes baixando apenas os blocos de interesse (ex: apenas o Brasil, América do Sul ou continente europeu).
* **Vínculo com HD Secundário:** Os mapas baixados são gravados diretamente na pasta de armazenamento vinculada, podendo residir em qualquer disco externo.
