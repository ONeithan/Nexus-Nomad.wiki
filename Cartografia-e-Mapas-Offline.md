# 🗺️ Cartografia & Mapas Vetoriais Offline (Protomaps PMTiles)

A navegação e consciência situacional espacial são vitais para operações de campo e sobrevivência. O **Nexus N.O.M.A.D.** abandona servidores de tiles raster legados e pesados em favor do formato moderno **Protomaps PMTiles** — um padrão de arquivo único que empacota bilhões de vetores cartográficos com compressão extrema.

---

## 🌍 1. Gerenciador de Mapas de Campo

Acessível através de /maps ou da Central de Mapas no Posto de Comando:

![Gerenciador de Mapas Offline Vetoriais](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/gerenciador-de-mapas-offline.png)

### Coberturas Cartográficas Disponíveis:
1. **Planeta Terra Completo (~130 GB):** Todos os países, cidades, ruas, rodovias, contornos topográficos e relevos com nível de zoom profundo (Z0 a Z15).
2. **Pacote Continente — América do Sul (~18 GB):** Detalhamento viário de todas as rodovias, cidades, bacias hidrográficas e áreas rurais do continente sul-americano.
3. **Pacote Brasil Tático (~8 GB):** Malha completa do Brasil com cidades, povoados, estradas vicinais e pontos de referência cruciais.

---

## 📍 2. Recursos de Navegação sem Internet

* **Renderização Vetorial Fluida:** Os mapas são desenhados diretamente pela GPU do dispositivo que estiver acessando (smartphone, tablet ou notebook), garantindo rotação suave, texto nítido em qualquer nível de ampliação e troca de estilos visuais (Modo Noturno / Militar Olive Drab).
* **Busca Geográfica Offline:** Localização de municípios, coordenadas de latitude/longitude e elevações sem requisições à nuvem.
* **Armazenamento Otimizado:** Os arquivos .pmtiles ficam salvos no disco secundário em /nomad/maps, não ocupando o SSD principal do sistema operacional.
