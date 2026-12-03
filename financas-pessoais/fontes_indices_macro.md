# Fontes e buscas usadas em `indices_macro.xlsx`

Registro de onde veio cada coluna da planilha, das buscas feitas e das tentativas que falharam, para servir de referência a uma automação futura.

Datas de coleta: 4 de novembro de 2026 (população, PIB) e 11 de novembro de 2026 (classificação).

## Resumo por coluna

| Coluna | Origem | Cobertura | Como foi obtida |
|---|---|---|---|
| `paises` | Lista original da planilha (195 nomes em português) | — | Convertida para código ISO-3 por um dicionário escrito à mão (Apêndice A) |
| `ano` | — | 1960–2025 | Uma linha por país e ano com população disponível |
| `populacao` | Banco Mundial, indicador `SP.POP.TOTL` | 1960–2025 | Download de CSV (espelho no GitHub) |
| `paises_regioes` | Regiões do Banco Mundial (versão clássica, 7 regiões) | fixo por país | Atribuída manualmente, sem download |
| `pib_nominal_usd` | Banco Mundial, indicador `NY.GDP.MKTP.CD` | 1960–2025 | Download de CSV (espelho no GitHub) |
| `pib_ppc_usd` | Banco Mundial, indicador `NY.GDP.PCAP.PP.CD` × `SP.POP.TOTL` | 1990–2024 | Calculada: PPC per capita × população |
| `classificacao` | Faixa de renda do Banco Mundial + grupo de economias avançadas do FMI | 1987–2025 | Regra combinada (seção 5) |

## 1. População (`populacao`)

Arquivo usado:

- `https://raw.githubusercontent.com/datasets/population/main/data/population.csv`
- Colunas: `Country Name, Country Code, Year, Value`. Anos 1960–2025, 17.394 linhas, inclui agregados regionais (que foram ignorados pelo filtro de código ISO).
- O mesmo conteúdo está em `https://raw.githubusercontent.com/datasets/world-development-indicators/main/indicators/sp.pop.totl/data.csv`.

Resultado: 12.774 linhas, 194 países. Vaticano não existe na base. Palestina (`PSE`) só tem dados a partir de 1990.

Versão descartada: a primeira versão da planilha tinha uma projeção para 2026 lida de `https://www.worldometers.info/world-population/population-by-country/` (coluna "Population 2026", que a página atribui à revisão 2024 das projeções da ONU, variante média). Foi removida a pedido, e nenhum número dela está no arquivo atual.

## 2. Região (`paises_regioes`)

Não houve download. Cada país foi atribuído à mão a uma das sete regiões clássicas do Banco Mundial, com nomes traduzidos: Leste Asiático e Pacífico, Europa e Ásia Central, América Latina e Caribe, Oriente Médio e Norte da África, América do Norte, Sul da Ásia, África Subsaariana.

Para automatizar: o arquivo `CLASS.dta` da seção 5 traz a coluna `region` por país e ano. Atenção: ele usa a classificação nova, em que Afeganistão e Paquistão saem do Sul da Ásia e entram em "Middle East, North Africa, Afghanistan & Pakistan". A planilha mantém os dois no Sul da Ásia.

## 3. PIB nominal (`pib_nominal_usd`)

- `https://raw.githubusercontent.com/datasets/world-development-indicators/main/indicators/ny.gdp.mktp.cd/data.csv`
- PIB em dólares correntes, 1960–2025, 14.743 linhas. Valores arredondados para inteiro.
- 10.992 das 12.774 linhas preenchidas.

Tentativa anterior, não usada: `https://raw.githubusercontent.com/datasets/gdp/main/data/gdp.csv` (mesmo indicador, mas só até 2023).

## 4. PIB em PPC (`pib_ppc_usd`)

O indicador direto do PIB total em PPC (`NY.GDP.MKTP.PP.CD`) não existe no espelho (erro 404). A coluna foi reconstruída:

```
pib_ppc_usd = NY.GDP.PCAP.PP.CD (PPC per capita, dólares internacionais correntes) × SP.POP.TOTL
```

- `https://raw.githubusercontent.com/datasets/world-development-indicators/main/indicators/ny.gdp.pcap.pp.cd/data.csv`
- Anos 1990–2024, 8.476 linhas. 6.490 linhas preenchidas na planilha.
- Numa automação com acesso à API oficial, use `NY.GDP.MKTP.PP.CD` direto e elimine a multiplicação.

## 5. Classificação (`classificacao`)

### 5.1 Faixa de renda por ano (Banco Mundial)

- `https://raw.githubusercontent.com/GPID-WB/Class/master/OutputData/CLASS.dta` (formato Stata, 1,7 MB; lido com `pandas.read_stata`)
- 8.502 linhas = 218 economias × 39 anos.
- Colunas usadas: `code` (ISO-3), `year_data` (1987–2025), `incgroup_code` (`LIC`, `LMIC`, `UMIC`, `HIC`).
- Outras colunas: `economy`, `year_fiscal`, `year_release`, `region`, `region_code`, `regionpcn`, `regionssa`, `incgroup`, `ida`, `fcv`.
- `year_data` = ano fiscal − 2 (a classificação do ano fiscal 2027 usa dados de 2025).
- O arquivo é balanceado: países que não existiam herdam a faixa do antecessor (ex-URSS, ex-Iugoslávia, Sudão para o Sudão do Sul), e a Venezuela, que o Banco Mundial deixou de classificar, aparece com faixa estimada.

O arquivo oficial equivalente é o OGHIST ("historical classification by income"), linkado na página `https://datahelpdesk.worldbank.org/knowledgebase/articles/906519-world-bank-country-and-lending-groups` e servido em `https://ddh-openapi.worldbank.org/resources/DR0095334/download`. Não consegui baixá-lo neste ambiente (seção 7); por isso usei o `CLASS.dta`, que é derivado dele.

### 5.2 Grupo de economias avançadas (FMI)

Lista atual: Tabela B do apêndice estatístico do World Economic Outlook de abril de 2026.

- `https://www.imf.org/-/media/files/publications/weo/2026/april/english/statsappendix.pdf`

Anos de entrada no grupo: **não vieram de uma fonte oficial legível por máquina.** Vieram de duas origens:

- Tabela comparativa em `https://en.wikipedia.org/wiki/Developed_country` (coluna "IMF"): Grécia e Portugal 1989; Israel, Coreia do Sul e Singapura 1997; San Marino 2012; Andorra 2021; Liechtenstein 2025; Bulgária 2026.
- Meu conhecimento prévio, sem conferência em documento: Chipre 2001, Eslovênia 2007, Malta 2008, Tchéquia 2009, Eslováquia 2009, Estônia 2011, Letônia 2014, Lituânia 2015, Croácia 2023.

A página `https://www.imf.org/en/publications/weo/weo-database/changes` foi consultada, mas quase não lista reclassificações por país.

Tabela aplicada (0 = avançado em toda a série):

| Ano de entrada | Países (ISO-3) |
|---|---|
| 0 | USA, CAN, JPN, DEU, FRA, ITA, GBR, AUS, AUT, BEL, DNK, FIN, ISL, IRL, LUX, NLD, NZL, NOR, ESP, SWE, CHE |
| 0 (escolha minha) | AND, SMR, LIE, MCO |
| 1989 | GRC, PRT |
| 1997 | ISR, KOR, SGP |
| 2001 | CYP |
| 2007 | SVN |
| 2008 | MLT |
| 2009 | CZE, SVK |
| 2011 | EST |
| 2014 | LVA |
| 2015 | LTU |
| 2023 | HRV |

Os quatro microestados foram marcados como avançados em todos os anos por decisão minha, não do FMI: Andorra, San Marino e Liechtenstein só entraram na base tarde, e Mônaco não é membro. A Bulgária entra em 2026, fora do período da planilha.

### 5.3 Regra

```python
if ano < 1987:
    classificacao = None                      # sem classificação anual antes disso
elif iso in avancados and ano >= avancados[iso]:
    classificacao = "Avançado"
elif incgroup_code == "LIC":
    classificacao = "Baixa renda"
else:                                         # LMIC, UMIC ou HIC fora do grupo avançado
    classificacao = "Emergente"
```

Contagem resultante: 1.273 linhas "Avançado", 4.490 "Emergente", 1.800 "Baixa renda", 5.211 vazias (1960–1986).

## 6. Buscas na web

Consultas feitas, na ordem:

1. `github raw WPP2024 total population medium variant csv 2026 by country`
2. `site:github.com "WPP2024" population csv country 2025 2026 projections medium variant`
3. `github csv "NY.GDP.MKTP.PP.CD" world bank indicator data file raw` — foi a que revelou o repositório `datasets/world-development-indicators`
4. `github OGHIST World Bank historical income classification by country year csv "OGHIST"`
5. `IMF World Economic Outlook advanced economies list reclassified year added Korea Singapore Israel 1997 Cyprus 2001 Slovenia 2007 Malta Czech Slovakia Estonia Latvia Lithuania Croatia Andorra San Marino`

O caminho do `CLASS.dta` não veio de busca: foi um palpite a partir do que eu lembrava do repositório `GPID-WB/Class`, confirmado pelo download.

Páginas lidas além dos arquivos de dados:

- `https://www.worldometers.info/world-population/population-by-country/`
- `https://raw.githubusercontent.com/yuiseki/un-wpp/main/README.md` (só código, sem dados; não usado)
- `https://github.com/Evgeniy2001Poluhin/-SORA.Earth/pull/465` (descreve um script que baixa o OGHIST; sem dados; não usado)
- `https://datahelpdesk.worldbank.org/knowledgebase/articles/906519-world-bank-country-and-lending-groups`
- `https://www.imf.org/en/publications/weo/weo-database/changes`
- `https://www.imf.org/-/media/files/publications/weo/2026/april/english/statsappendix.pdf`
- `https://en.wikipedia.org/wiki/Developed_country`

## 7. Tentativas que falharam

O ambiente em que trabalhei só alcança alguns domínios (GitHub raw e PyPI funcionaram). Por isso os dados vieram de espelhos, e não das APIs oficiais. Endereços recusados pela rede do ambiente:

| Endereço | O que seria |
|---|---|
| `https://population.un.org/wpp/assets/Excel%20Files/1_Indicator%20(Standard)/CSV_FILES/WPP2024_TotalPopulationBySex.csv.gz` | Projeções de população da ONU |
| `https://api.worldbank.org/v2/country/BRA/indicator/SP.POP.TOTL?format=json&mrv=3` | API oficial do Banco Mundial |
| `https://en.wikipedia.org/w/api.php` | API da Wikipédia |
| `https://ourworldindata.org/grapher/population-with-un-projections.csv` | Our World in Data |
| `https://huggingface.co/datasets/yuiseki/un-wpp` | Espelho das projeções da ONU |
| `https://datacatalogfiles.worldbank.org/ddh-published/0037712/DR0090754/OGHIST.xlsx` | OGHIST |
| `https://ddh-openapi.worldbank.org/resources/DR0095334/download` | OGHIST (link atual) |

Não encontrados (404): `datasets/gdp-ppp/main/data/gdp-ppp.csv`, `datasets/world-development-indicators/.../ny.gdp.mktp.pp.cd/data.csv`, `GPID-WB/Class/master/OutputData/CLASS.csv`, `PIP-Technical-Team/aux_income_groups/main/income_groups.csv`.

## 8. Sugestões para a automação

Estas são recomendações, não o que foi feito:

- Fora deste ambiente, prefira a API oficial do Banco Mundial em vez dos espelhos: `https://api.worldbank.org/v2/country/all/indicator/<CÓDIGO>?format=json&per_page=20000`, com os códigos `SP.POP.TOTL`, `NY.GDP.MKTP.CD` e `NY.GDP.MKTP.PP.CD`. Não testei esse endereço daqui.
- Os espelhos em `datasets/*` são atualizados por terceiros e podem atrasar em relação à base oficial.
- Guarde o código ISO-3 como coluna na planilha. O cruzamento por nome em português é o ponto mais frágil do processo.
- Mantenha a tabela de anos de entrada no grupo avançado do FMI como um arquivo separado e versionado, e confira cada ano nos apêndices estatísticos do WEO antes de confiar nela.
- A classificação do Banco Mundial sai uma vez por ano, em julho; a do FMI muda em abril ou outubro.

## Apêndice A — Nomes em português → ISO-3

Vaticano (`VAT`) está no dicionário, mas não tem dados em nenhuma das bases.

| Nome na planilha | ISO-3 |
|---|---|
| Afeganistão | AFG |
| África do Sul | ZAF |
| Albânia | ALB |
| Alemanha | DEU |
| Andorra | AND |
| Angola | AGO |
| Antígua e Barbuda | ATG |
| Arábia Saudita | SAU |
| Argélia | DZA |
| Argentina | ARG |
| Armênia | ARM |
| Austrália | AUS |
| Áustria | AUT |
| Azerbaijão | AZE |
| Bahamas | BHS |
| Bahrein | BHR |
| Bangladesh | BGD |
| Barbados | BRB |
| Bélgica | BEL |
| Belize | BLZ |
| Benim | BEN |
| Belarus | BLR |
| Birmânia (Myanmar) | MMR |
| Bolívia | BOL |
| Bósnia e Herzegovina | BIH |
| Botsuana | BWA |
| Brasil | BRA |
| Brunei | BRN |
| Bulgária | BGR |
| Burkina Faso | BFA |
| Burundi | BDI |
| Butão | BTN |
| Cabo Verde | CPV |
| Camarões | CMR |
| Camboja | KHM |
| Canadá | CAN |
| Catar | QAT |
| Cazaquistão | KAZ |
| Chade | TCD |
| Chile | CHL |
| China | CHN |
| Chipre | CYP |
| Colômbia | COL |
| Comores | COM |
| Congo | COG |
| Coreia do Norte | PRK |
| Coreia do Sul | KOR |
| Costa do Marfim | CIV |
| Costa Rica | CRI |
| Croácia | HRV |
| Cuba | CUB |
| Dinamarca | DNK |
| Djibuti | DJI |
| Dominica | DMA |
| Egito | EGY |
| El Salvador | SLV |
| Emirados Árabes Unidos | ARE |
| Equador | ECU |
| Eritreia | ERI |
| Eslováquia | SVK |
| Eslovênia | SVN |
| Espanha | ESP |
| Estados Unidos | USA |
| Estônia | EST |
| Eswatini | SWZ |
| Etiópia | ETH |
| Fiji | FJI |
| Filipinas | PHL |
| Finlândia | FIN |
| França | FRA |
| Gabão | GAB |
| Gâmbia | GMB |
| Gana | GHA |
| Geórgia | GEO |
| Granada | GRD |
| Grécia | GRC |
| Guatemala | GTM |
| Guiana | GUY |
| Guiné | GIN |
| Guiné-Bissau | GNB |
| Guiné Equatorial | GNQ |
| Haiti | HTI |
| Honduras | HND |
| Hungria | HUN |
| Iêmen | YEM |
| Ilhas Marshall | MHL |
| Ilhas Salomão | SLB |
| Índia | IND |
| Indonésia | IDN |
| Irã | IRN |
| Iraque | IRQ |
| Irlanda | IRL |
| Islândia | ISL |
| Israel | ISR |
| Itália | ITA |
| Jamaica | JAM |
| Japão | JPN |
| Jordânia | JOR |
| Kiribati | KIR |
| Kuwait | KWT |
| Laos | LAO |
| Lesoto | LSO |
| Letônia | LVA |
| Líbano | LBN |
| Libéria | LBR |
| Líbia | LBY |
| Liechtenstein | LIE |
| Lituânia | LTU |
| Luxemburgo | LUX |
| Macedônia do Norte | MKD |
| Madagascar | MDG |
| Malásia | MYS |
| Malawi | MWI |
| Maldivas | MDV |
| Mali | MLI |
| Malta | MLT |
| Marrocos | MAR |
| Maurício | MUS |
| Mauritânia | MRT |
| México | MEX |
| Micronésia | FSM |
| Moçambique | MOZ |
| Moldávia | MDA |
| Mônaco | MCO |
| Mongólia | MNG |
| Montenegro | MNE |
| Namíbia | NAM |
| Nauru | NRU |
| Nepal | NPL |
| Nicarágua | NIC |
| Níger | NER |
| Nigéria | NGA |
| Noruega | NOR |
| Nova Zelândia | NZL |
| Omã | OMN |
| Países Baixos | NLD |
| Paquistão | PAK |
| Palau | PLW |
| Palestina | PSE |
| Panamá | PAN |
| Papua-Nova Guiné | PNG |
| Paraguai | PRY |
| Peru | PER |
| Polônia | POL |
| Portugal | PRT |
| Quênia | KEN |
| Quirguistão | KGZ |
| Reino Unido | GBR |
| República Centro-Africana | CAF |
| República Democrática do Congo | COD |
| República Dominicana | DOM |
| República Tcheca (Tchéquia) | CZE |
| Romênia | ROU |
| Ruanda | RWA |
| Rússia | RUS |
| Samoa | WSM |
| San Marino | SMR |
| Santa Lúcia | LCA |
| São Cristóvão e Névis | KNA |
| São Tomé e Príncipe | STP |
| São Vicente e Granadinas | VCT |
| Seicheles | SYC |
| Senegal | SEN |
| Serra Leoa | SLE |
| Sérvia | SRB |
| Singapura | SGP |
| Síria | SYR |
| Somália | SOM |
| Sri Lanka | LKA |
| Sudão | SDN |
| Sudão do Sul | SSD |
| Suécia | SWE |
| Suíça | CHE |
| Suriname | SUR |
| Tailândia | THA |
| Tajiquistão | TJK |
| Tanzânia | TZA |
| Timor-Leste | TLS |
| Togo | TGO |
| Tonga | TON |
| Trinidad e Tobago | TTO |
| Tunísia | TUN |
| Turcomenistão | TKM |
| Turquia | TUR |
| Tuvalu | TUV |
| Ucrânia | UKR |
| Uganda | UGA |
| Uruguai | URY |
| Uzbequistão | UZB |
| Vanuatu | VUT |
| Vaticano | VAT |
| Venezuela | VEN |
| Vietnã | VNM |
| Zâmbia | ZMB |
| Zimbábue | ZWE |
