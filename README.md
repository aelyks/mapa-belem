# Mapa turístico de Belém

Mapa interativo dos bairros de Belém do Pará, com 163 pontos turísticos e serviços em 16 categorias.

## Colocar o mapa em outra página

Depois de ativar o GitHub Pages, cole este código na página do site:

```html
<iframe src="https://aelyks.github.io/mapa-belem/" title="Mapa turístico de Belém" loading="lazy"
  style="width:100%;height:85vh;min-height:640px;border:0"></iframe>
```

## Arquivos

- `index.html`: a página e a lista de pontos
- `data.json`: bairros, ruas, rios e limites
- `leaflet.js`, `leaflet.css` e `fontes/`: biblioteca do mapa e fonte

## Créditos

Bairros e distritos: IBGE 2022. Limite municipal: IBGE 2024, via [geobr](https://github.com/ipeaGIT/geobr). Ruas e rios: [Overture Maps](https://overturemaps.org) e © [colaboradores do OpenStreetMap](https://www.openstreetmap.org/copyright). Mantenha esses créditos visíveis no mapa.

Leaflet e a fonte Overpass têm licenças próprias, incluídas no repositório.

## Fotos

As fotos dos locais, na pasta `fotos/`, vêm do Wikimedia Commons, foram reduzidas e mantêm a licença original. O autor e a licença de cada uma aparecem na ficha do local, com link para a página da foto.
