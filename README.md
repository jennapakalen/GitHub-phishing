# Phishing Websites – Decision Tree Classification

## Projektin tausta

## Projektin tausta

Tämä projekti on toteutettu osana **Edistyneen data-analytiikan osaaja -koulutusta (2026)** ja toimii työnäytteenä henkilökohtaisessa data-analytiikan portfoliossani.

Olen täydentänyt koulutuksessa tehtyä harjoitusta laajemmalla datan tarkastelulla, tulosten tulkinnalla, visualisoinneilla ja dokumentaatiolla omaan oppimistarkoitukseen. Tavoitteena on havainnollistaa oppimaani sekä kehittää osaamistani data-analytiikan ja koneoppimisen parissa.

## Projektin tavoitteet

- Tutkia verkkosivustojen teknisten ominaisuuksien yhteyttä tietojenkalasteluun.
- Rakentaa päätöspuumalli normaalien sivustojen ja tietojenkalastelusivustojen tunnistamiseen.
- Arvioida mallin suorituskykyä ja tunnistaa mahdollisia kehityskohteita.

## Projektin sisältö

Projektin työvaiheet noudattavat CRISP-DM-prosessimallia.

- Datan laadun ja muuttujien jakaumien tarkastelu
- Datan esikäsittely ja korrelaatioanalyysi
- Päätöspuumallin rakentaminen ja opettaminen
- Muuttujien tärkeyden tarkastelu ja päätöspuun visualisointi
- Mallin arviointi ja tulosten tulkinta
- Johtopäätökset, rajoitteet ja jatkokehitys

## Keskeiset tulokset

| Arviointimittari | Tulos |
|---|---:|
| Ristiinvalidoinnin keskimääräinen accuracy | 92,1 % |
| Testidatan accuracy | 92,49 % |
| Phishing-luokan precision | 96,47 % |
| Phishing-luokan recall | 85,77 % |
| Phishing-luokan F1-score | 0,9081 |

## Käytetyt työkalut ja teknologiat

- Python
- Pandas ja NumPy
- Matplotlib ja Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## Datan lähde

[UCI Machine Learning Repository – Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites)

Data sisältää 11 055 havaintoa, 30 selittävää muuttujaa ja yhden vastemuuttujan.

## Huomioitavaa

Projekti on oppimistehtävä, jonka tarkoituksena on harjoitella data-analytiikan ja koneoppimisen menetelmiä käytännössä. Mallia ei ole tarkoitettu sellaisenaan tuotantokäyttöön.

*Tekoälyä on hyödynnetty projektissa oppimisen tukena, käsitteiden ymmärtämisessä ja dokumentaation selkeyttämisessä.*