# Análise da divergência entre bases da maré (29/11/2026)

Legenda: **[FATO]** verificado em fonte/dado citado · **[CÁLCULO]** conta minha, reproduzível · **[HIPÓTESE]** não verificada.

## O que aconteceu às 14:55 de 29/11
| Tela | Base | Zero | Baixa-mar da tarde | Estado às 14:55 |
|---|---|---|---|---|
| Celular (GitHub Pages, versão web) | modelo Open-Meteo "célula da barra" | nível médio | 14:46 | enchendo |
| Link do Claude / JARVIS | marégrafo da barra 2018 | NR (0,755 m) | 15:46 | vazando |

As duas não podem estar certas ao mesmo tempo: a do celular estava errada.

## 1. Por que o celular estava na base do modelo [FATO + CÁLCULO]
- Histórico do repositório (`mare/index.html`): até o commit `d4b2e7b` (07/10/2026 04:06 UTC) o padrão era `base:"celula"`, `datum:"mean"`. Em `79b6e09` (04:11) a base padrão virou o marégrafo; em `229a09b` (04:16), o NR.
- O app guarda os ajustes inteiros no aparelho (`localStorage "mare-opt"`) quando qualquer ajuste é mexido, e na abertura os ajustes salvos **passam por cima** dos padrões. Quem mexeu em algo antes de 07/10 04:11 UTC ficou preso em "modelo + nível médio".
- Reproduzi no navegador: com ajustes salvos `{base:"celula", datum:"mean"}`, a versão publicada mostra exatamente a tela do celular ("base: modelo (barra)", "ref.: nível médio"). [HIPÓTESE forte: é o que ocorreu no seu iPhone; não tenho acesso ao armazenamento dele.]
- Correção neste branch: ajustes versionados (v2); base e zero herdados são descartados uma vez, atraso/fator/vento mantidos. Testado nos dois sentidos.

## 2. Qual base está certa hoje [FATO, dados Epagri/Ciram lidos às ~15:00]
Marégrafos de Ilha da Paz (2901) e Itapoá (2903), ao sul:
- Observado ainda **caindo** às 14:30 (Ilha da Paz 76,7 cm, −6 cm/15 min) e 14:45 (Itapoá 92,2 cm, −7 cm/15 min). Uma baixa-mar às 14:46 em Guaratuba é incompatível com isso.
- Previsão astronômica do próprio Ciram: baixa-mar 15:30 (Ilha da Paz) e 16:00–16:15 (Itapoá).
- Ressalva: o Ciram não declara o fuso na resposta; o app supõe horário de Brasília desde outubro.

## 3. Comparação das bases, 29/11 e 60 dias (nov–dez/2026) [CÁLCULO]
Baixa-mar da tarde de 29/11 e diferença mediana de horário de todos os extremos contra o marégrafo 2018:

| Base | Origem | BM tarde 29/11 | Mediana vs marégrafo (p10/p90) |
|---|---|---|---|
| Marégrafo Guaratuba 2018 | medição local, 55 dias | 15:46 | — |
| Galheta (reprod. tábua DHN) | tábua oficial | 15:56 | +26 min (−2/+52) |
| S. Francisco do Sul (reprod. DHN) | tábua oficial | 16:18 | +24 min (−2/+46) |
| Pontal do Sul | 1.010 dias medidos | 15:56 | +26 min (−8/+44) |
| Global EOT20+GOT5.6 | atlas, 4 km mar adentro | 15:18 | −28 min (−74/+26) |
| Modelo Open-Meteo média P+SFS | modelo oceânico | 14:56 | −48 min (−94/−12) |
| **Modelo Open-Meteo barra (celular)** | modelo oceânico | **14:46** | **−56 min (−92/−28)** |

Tudo que vem de medição fica entre 15:46 e 16:18; o modelo Open-Meteo é o ponto fora da curva, ~1 h adiantado.

Componente principal M2 (fase de Greenwich): medições 164–176°; modelo Open-Meteo 143–147° (≈ 40–60 min mais cedo). M3: medições 7–12 cm; modelo 1,8 cm (o modelo praticamente não tem a componente terdiurna, típica desta costa).

## 4. Por que o modelo erra [FATO + HIPÓTESE]
- [FATO, open-meteo.com/en/docs/marine-weather-api] a variável vem do modelo global Mercator/Copernicus a 0,08° (~8 km); a própria página diz "Accuracy at coastal areas is limited. This is not suitable for coastal navigation".
- A conversa de outubro registrou "Open-Meteo é o FES2014 com ~30 min de adiantamento"; **não confirmei** o FES2014 (a página não nomeia o modelo de maré).
- [HIPÓTESE] Com 8 km de grade, a barra e a baía não existem no modelo; o atraso de entrada e a deformação de água rasa somem.

## 5. "O modelo global tinha problema" [CÁLCULO + HIPÓTESE]
- A base global (EOT20+GOT5.6) adianta 28 min em mediana, com espalhamento grande (−74 a +26).
- Suspeita: a M3 dessa base (vinda do GOT5.6) tem fase 309°, contra 157–177° em todas as estações medidas. [HIPÓTESE] diferença de convenção de fase ao importar do GOT; não conferi o arquivo original do atlas.
- A base global não é padrão e não afeta o link nem o JARVIS.

## 6. Pendências
- Conferir 29/11 no PDF oficial da Tábua DHN 2026 (marinha.mil.br bloqueado a partir da nuvem; dá para fazer pelo XPS).
- Revalidar o marégrafo 2018 contra medição atual (só 55 dias, sensor parado desde 2018): erro mediano de 15 min em 20 dias fora do ajuste (dado de outubro, não refeito).
- Decidir se as bases do modelo saem da lista de opções (neste branch ficaram com aviso "adianta ~1 h; só teste").
