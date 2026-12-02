# Como se resfria um data center

Ferramenta visual e interativa que explica a refrigeração de data centers em **circuito aberto** (torre de evaporação) e **circuito fechado** (resfriador seco / dry cooler), feita a partir dos slides da GloboNews (Cidades e Soluções).

**Abrir:** https://guilhermecorrea77.github.io/refrigeracao-data-center/

## Modos

- **Apresentar**: 12 passos com foco de luz e etiquetas. Setas ou espaço avançam, `F` abre tela cheia.
- **Explorar**: simulador com potência dos servidores, temperatura externa e umidade. Mostra água por dia, PUE, energia da refrigeração e temperatura de retorno, comparando os dois circuitos no mesmo clima.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Página completa (HTML, CSS e JS num arquivo só) |
| `bg_open.webp`, `bg_closed.webp` | Cenas isométricas em raster (2x) |
| `atlas.webp` | Atlas de sprites: ventiladores, LEDs dos racks, brilho quente/frio do prédio e vapor |

Gotas, spray, ar quente e o fluxo nos canos são desenhados em canvas a cada quadro.

## Observação

O simulador é um modelo didático simplificado; os números reais variam com o projeto, o clima ao longo do ano e a operação. Fórmulas e fontes estão no botão "Saiba mais" da página.
