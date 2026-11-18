# ⚡ Mapeamento de Discos em Lote (Mapear TUDO)

Em instalações homelab ou estações de campo rodando em hardware com SSD interno pequeno (ex: 64 GB ou 128 GB), o operador frequentemente conecta um HD externo USB de 1 TB a 4 TB para armazenar o grande volume de dados (Wikipédia de 45 GB, Mapas Mundiais de 130 GB e vídeos Kolibri).

O **Nexus N.O.M.A.D.** resolve essa complexidade com o recurso exclusivo **⚡ Mapear TUDO para este HD**.

---

## 🖱️ 1. Central de Mapeamento com 1 Clique

Acessível na tela de Armazenamento e Discos:

![Central de Mapeamento de Discos](https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/docs/images/central-mapeamento-discos-download.png)

### Como Funciona:
1. Conecte seu disco rígido ou SSD externo em qualquer porta USB do servidor.
2. Na tabela de discos detectados, localize a partição do seu HD externo (ex: /media/hdd1 ou /mnt/dados).
3. Clique no botão de ação dourada **⚡ Mapear TUDO para este HD**.
4. O Nexus N.O.M.A.D. executa em segundo plano:
   * Cria as pastas de destino: media, zim, maps, downloads dentro da unidade externa.
   * Cria os links simbólicos (symlinks) no sistema de arquivos do Linux apontando /nomad/media, /nomad/zim, /nomad/maps e /nomad/downloads para o novo disco.
   * Atualiza as permissões de gravação (chmod 777 tático) para permitir escrita fluida pelos contêineres Docker sem conflitos de permissão de usuário.
