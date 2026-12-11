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

## Dicionário de dados: principais colunas do CSV

| Coluna | O que significa |
| :--- | :--- |
| `video_id` | Identificador do vídeo. Liga a linha de resultados aos metadados e à pasta da transcrição. |
| `formato` | `longo` ou `short`, conforme os metadados. Não é uma classificação inferida pela duração. |
| `visualizacoes` | Contagem registrada na coleta, não o contador atual do YouTube. |
| `fala_palavras` | Total de palavras da fala transcrita. É o denominador da taxa; não inclui a descrição do vídeo. |
| `fala_sem_ocorrencias` | Total de correspondências de status `principal` com o MOL sem frases específicas de cena. |
| `fala_sem_flags` | Quantidade de segmentos com pelo menos uma ocorrência principal. Um segmento com duas ocorrências soma duas na coluna anterior e apenas uma nesta. |
| `fala_sem_por_mil` | Taxa principal: ocorrências ÷ palavras transcritas × 1.000. Zero indica busca realizada sem ocorrência principal; sem texto analisável, não há taxa. |
| `fala_sem_violencia_sexual_ocorrencias` | Contagem auxiliar de menções à violência sexual. Não entra no numerador da taxa principal. |

A série `fala_com_*` usa o léxico com frases específicas de cena; `descricao_*` se refere ao texto escrito na página do vídeo, em separado.

**Exemplo real, vídeo `Cyai8_m_ZQ8`:** a linha registra 3.559 palavras, 8 ocorrências principais em 7 segmentos sinalizados e 6 menções auxiliares à violência sexual. Para a taxa principal, a conta é **8 ÷ 3.559 × 1.000 ≈ 2,248** ocorrências por mil palavras. Nem os 7 segmentos nem as 6 menções auxiliares entram nessa conta.

## Registro de reprodução

- **Código:** [notebook desta análise, em um commit fixo](https://github.com/lidibelas/pesquisa_lol/blob/82caa9f5f8d629de00f8c7c9a0d7fc1f23a22173/scripts/analise-mol-yiok.ipynb).
- **Entradas fixadas pelo notebook:** [commit `c441203`](https://github.com/lidibelas/pesquisa_lol/tree/c4412033401006b7e94b73cde3a05c61e045c12b). Ele lê 46 CSVs: 43 transcrições, uma tabela de metadados e dois léxicos. Alterar um arquivo na `main` não muda as entradas desta versão do notebook.
- **Saídas padrão no Colab:** `resultados_mol/resultado-mol-yiok-43-videos.csv` e `resultados_mol/mol-yiok-views.png`. O CSV e as figuras publicados estão em [`resultado_v2/`](../data/analise/resultado/resultado_v2/). A planilha tratada é uma apresentação derivada do CSV, não uma nova análise.
- **O que conferir ao executar:** 43 IDs únicos (22 longos, 21 Shorts); 28 ocorrências principais, em 15 longos e nenhum Short; Spearman de −0,350 no conjunto e +0,067 entre os longos, a três casas decimais. Para os Shorts, o coeficiente não é calculável. A troca entre os dois léxicos não altera as contagens principais por vídeo neste corpus.
- **Se fizer uma nova versão:** registre o commit das entradas, o léxico aplicado e o nome da nova saída. Preserve o CSV publicado para que seja possível comparar as versões.

### Conferência a partir da tabela por vídeo

A taxa foi recalculada a partir de `fala_sem_ocorrencias` e `fala_palavras` (ou `fala_com_ocorrencias` na especificação alternativa), sem arredondar antes de ordenar os vídeos. Para Spearman, correlacionam-se as posições da taxa e de `visualizacoes`, usando a média das posições em caso de empate. O recorte por formato usa `formato`, e não um limite de duração. Essa conferência parte do CSV de resultados: o script legado da pasta `scripts/` não refaz a contagem da análise atual a partir das transcrições.
