# Mapas de Belém

A página inicial lista os mapas, cada um com minimapa e título. O primeiro é o **Mapa turístico de Belém**, em `belem/`: mapa interativo dos bairros de Belém do Pará, com 327 locais em 19 categorias, mais 9 paradas que só aparecem dentro dos roteiros, e 44 passeios à venda na categoria Serviços.

## Colocar o mapa em outra página

Depois de ativar o GitHub Pages, cole este código na página do site:

```html
<iframe src="https://aelyks.github.io/mapa-belem/belem/" title="Mapa turístico de Belém" loading="lazy"
  style="width:100%;height:85vh;min-height:640px;border:0"></iframe>
```

## Arquivos

- `index.html`: a página inicial, com a lista de mapas
- `belem/index.html`: o mapa turístico e a lista de pontos
- `belem/data.json`: bairros, ruas, rios e limites
- `belem/leaflet.js`, `belem/leaflet.css` e `belem/fontes/`: biblioteca do mapa e fontes

## Créditos

Bairros e distritos: IBGE 2022. Limite municipal: IBGE 2024, via [geobr](https://github.com/ipeaGIT/geobr). Ruas e rios: [Overture Maps](https://overturemaps.org) e © [colaboradores do OpenStreetMap](https://www.openstreetmap.org/copyright). Mantenha esses créditos visíveis no mapa.

Leaflet e as fontes Alfa Slab One e Figtree têm licenças próprias, incluídas no repositório.

## Fotos

As fotos dos locais, na pasta `belem/fotos/`, vêm do Wikimedia Commons, foram reduzidas e mantêm a licença original. O autor e a licença de cada uma aparecem na ficha do local, com link para a página da foto.
