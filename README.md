# Pesquisa LoL | Corpus Yiok

Estudo de caso exploratório de **Lídia Belas** (Antropologia/UFBA). A pesquisa pergunta se vídeos do canal Yiok com mais ocorrências de termos associados à misoginia por mil palavras transcritas tendem a ter mais visualizações. O corpus tem **43 vídeos** (22 longos e 21 Shorts), publicados entre 21/08/2025 e 21/11/2025.

## 1. Resultados

- [Resumo dos resultados e interpretação](artigo/resultados.md)
- [CSV oficial de resultados: uma linha por vídeo](data/analise/resultado/resultado_v2/resultado-mol-yiok-43-videos.csv)
- [Figuras e legendas](data/analise/resultado/resultado_v2/figuras/) · [planilha e CSV para leitura](data/analise/resultado/resultado_v2/tratamento/)

A medida principal registrou 28 ocorrências em 15 vídeos longos e nenhuma nos Shorts. A análise não sustentou a hipótese de associação positiva com as visualizações. Esses números descrevem o corpus e a medida lexical adotada, não a prevalência de misoginia no jogo.

## 2. Como reproduzir

1. Abra o [notebook da análise atual](scripts/analise-mol-yiok.ipynb) no Google Colab.
2. Selecione **Ambiente de execução → Executar tudo**. Ele lê os CSVs públicos de uma versão fixa do repositório; não precisa de chave ou GPU e não grava no GitHub.
3. Compare a saída com o CSV oficial acima. Para consultar as regras de contagem, a coleta e a transcrição, veja as [decisões metodológicas](artigo/decisoes-metodologicas.md).

## 3. Dados e léxicos oficiais

| Recurso | Caminho oficial |
| --- | --- |
| Metadados, formato, categorias e visualizações | [`data_base yiok - videos.csv`](data/data_base%20yiok%20-%20videos.csv) |
| Transcrições segmentadas | [`data/videos/`](data/videos/), arquivo `<videoId>_transcricao.csv`, coluna `texto` |
| Léxico de referência | [MOL sem frases de cena](lexico/mol-sem-frases-de-cena.csv) |
| Léxico para comparação de sensibilidade | [MOL com frases de cena](lexico/mol-com-frases-de-cena.csv) |
| Referências da versão final | [Bibliografia com 24 entradas](artigo/referencias-bibliograficas.md#bibliografia-da-versão-final) |

As visualizações são as registradas na coleta, não os números atuais do YouTube. Cada pasta de vídeo reúne descrição, transcrição em CSV/TXT e metadados técnicos. Em 35 pastas há também um MP3 identificado pelo título e pelo ID do vídeo; os áudios não são usados pelo notebook. Os vídeos são do canal Yiok; este repositório documenta uma pesquisa acadêmica.

## 4. Histórico

- [`resultado_v1/`](data/analise/resultado/resultado_v1/), [`data/comentarios/`](data/comentarios/) e [`analise_lexical.py`](scripts/analise_lexical.py): análise anterior de comentários e segmentos. Não use essas saídas para reproduzir a relação entre falas e visualizações.
- [`data_base yiok.csv`](data/data_base%20yiok.csv): cópia anterior dos metadados. Tem os mesmos IDs e visualizações, mas não tem `categoria_video` e difere no campo `transcrição_ytb`. Não é a entrada do notebook.
- [`lexico/descartados/`](lexico/descartados/): versões de trabalho preservadas para rastreabilidade. O arquivo `mol-lexicon-v3.csv` é idêntico ao MOL ativo com frases de cena.
- [README anterior](https://github.com/lidibelas/pesquisa_lol/blob/82caa9f5f8d629de00f8c7c9a0d7fc1f23a22173/README.md): descrição detalhada das categorias e lista dos 43 vídeos como apareciam antes da reorganização.
