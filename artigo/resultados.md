# Resultados | Pesquisa LoL — Corpus Yiok

## Recorte e medida

- **Corpus:** 43 vídeos publicados de 21/08/2025 a 21/11/2025 (22 longos e 21 Shorts). Cada vídeo é uma unidade de análise.
- **Medida principal:** ocorrências classificadas como `principal` no léxico MOL, divididas pelo número de palavras na transcrição e multiplicadas por 1.000. Uma ocorrência é uma correspondência com o léxico; um segmento sinalizado pode conter mais de uma ocorrência.
- **Visualizações:** números registrados na coleta. Descrições escritas, comentários e marcadores auxiliares não entram na taxa principal.

## Contagens e associação com visualizações

| Formato | Vídeos | Vídeos com ≥ 1 ocorrência principal | Ocorrências principais | Menções a violência sexual (auxiliar) | Spearman (ρ) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Longos | 22 | 15 | 28 | 32 | +0,067 |
| Shorts | 21 | 0 | 0 | 2 | Não calculável |
| Total | 43 | 15 | 28 | 34 | −0,350 |

Nos Shorts, a taxa principal é zero em todos os vídeos, portanto não há variação para calcular a correlação. As duas versões do MOL, com e sem frases específicas de cena, produzem as mesmas contagens principais por vídeo e os mesmos coeficientes neste corpus.

O resultado não sustenta a hipótese de uma associação positiva entre taxa de ocorrências e visualizações. A associação negativa no conjunto não demonstra um efeito sobre as visualizações. Correspondências lexicais são indícios para análise em contexto, não uma classificação automática de vídeos como misóginos.

## Onde conferir

- [CSV com as contagens, denominadores, formatos e visualizações por vídeo](../data/analise/resultado/resultado_v2/resultado-mol-yiok-43-videos.csv)
- [Notebook para refazer a análise a partir das transcrições](../scripts/analise-mol-yiok.ipynb)
- [Planilhas e notas de tratamento](../data/analise/resultado/resultado_v2/tratamento/)
- [Figuras e legendas](../data/analise/resultado/resultado_v2/figuras/)
- [Léxico principal](../lexico/mol-sem-frases-de-cena.csv) e [versão de comparação](../lexico/mol-com-frases-de-cena.csv)
- [Decisões metodológicas](decisoes-metodologicas.md) e [bibliografia da versão final](referencias-bibliograficas.md#bibliografia-da-versão-final)

### Conferência a partir da tabela por vídeo

A taxa foi recalculada a partir de `fala_sem_ocorrencias` e `fala_palavras` (ou `fala_com_ocorrencias` na especificação alternativa), sem arredondar antes de ordenar os vídeos. Para Spearman, correlacionam-se as posições da taxa e de `visualizacoes`, usando a média das posições em caso de empate. O recorte por formato usa `formato`, e não um limite de duração. Essa conferência parte do CSV de resultados: o script legado da pasta `scripts/` não refaz a contagem da análise atual a partir das transcrições.
