# Corpus JEV — Eleições brasileiras de 2022

Versão 1.0 da amostra usada para avaliar o JEV em classificação binária de textos eleitorais curtos em português brasileiro. São 1.000 itens, com 500 referências falsas e 500 verdadeiras. O período de referência vai de 1º de agosto a 30 de novembro de 2022.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [dados/jev_entrada.jsonl](dados/jev_entrada.jsonl) | As 1.000 entradas em JSON Lines UTF-8, com id e texto. |
| [dados/jev_gabarito.jsonl](dados/jev_gabarito.jsonl) | Rótulo de referência, URL, título, data, origem, tema e informações de pareamento para cada id. |
| [metodologia/nota.txt](metodologia/nota.txt) | Critérios de seleção, rotulagem, pareamento, referências e limitações. |
| [metodologia/jev_auditoria.json](metodologia/jev_auditoria.json) | Contagens, validações e identificação dos dados de origem. |
| [SHA256SUMS](SHA256SUMS) | Hashes dos arquivos de dados e metodologia para verificar a integridade. |

Para repetir a classificação, use o campo texto como entrada e associe as previsões ao gabarito pelo campo id na avaliação.

## Composição

| Referência | Origem | Itens |
|---|---|---:|
| Falsa | FactPolCheckBr | 441 |
| Falsa | FakeRecogna 2.0 | 59 |
| Verdadeira | Agência Brasil | 243 |
| Verdadeira | G1 | 257 |
| **Total** | | **1.000** |

As entradas falsas são alegações extraídas ou reconstituídas a partir de checagens. As entradas verdadeiras são manchetes publicadas, cuja referência vem da fonte editorial, sem rechecagem independente de cada fato. O mês é o da checagem nas falsas e o da publicação nas verdadeiras. Em ambas as classes há 72 itens de agosto, 106 de setembro, 237 de outubro e 85 de novembro.

A associação entre classe, origem e forma textual pode influenciar o desempenho. As métricas se aplicam a este corpus de manchetes e alegações eleitorais curtas.

## Fontes e atribuição

- **FactPolCheckBr**, Iasulaitis et al. (2025). O repositório declara licença CC BY-NC-SA 4.0. Esta seleção contém alegações extraídas e adaptadas. [Artigo](https://doi.org/10.53805/lads.v5i1.76) · [Repositório de origem](https://github.com/Interfaces-UFSCAR/Dataset-FactPolCheckBr)
- **FakeRecogna 2.0**, Garcia et al. (2024). [Artigo](https://aclanthology.org/2024.propor-1.9/) · [Versão extrativa](https://huggingface.co/datasets/recogna-nlp/fakerecogna2-extrativa)
- **Agência Brasil** e **G1**. O gabarito preserva a URL e o título de origem de cada manchete. [Cobertura da Agência Brasil](https://agenciabrasil.ebc.com.br/tags/eleicoes-2022) · [Arquivo do G1](https://g1.globo.com/politica/eleicoes/2022/)
