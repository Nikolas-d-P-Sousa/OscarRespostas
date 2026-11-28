@ -1,326 +0,0 @@
# Oscar - Exercícios MongoDB

Bem-vindo à base de dados do **Oscar**!

O Oscar é a premiação mais prestigiada do cinema mundial, realizada anualmente desde 1929 pela Academia de Artes e Ciências Cinematográficas. Nesta base de dados, você encontrará registros históricos de indicados e vencedores de diversas categorias ao longo de quase 100 anos de história do cinema.

Nestes exercícios, você vai explorar o banco de dados MongoDB do Oscar e responder perguntas que revelam insights fascinantes sobre a história do cinema, tendências de premiação, e momentos marcantes da indústria cinematográfica.

## Dicas Gerais

- **Conversão de Dados**: Use `$toInt`, `$toBool` para converter tipos
- **Arrays**: Use `$addToSet` para valores únicos
- **Datas**: Use `$year` para extrair o ano de campos de data
- **Performance**: Para queries complexas, considere criar índices em campos frequentemente consultados
- **Boa prática**: Sempre teste com `.limit(5)` antes de executar queries que retornam muitos resultados

---

## Avaliação

- **Nível 1-4**: Operações básicas e queries simples
- **Nível 5-8**: Agregações e análise de dados
- **Nível 9-11**: Queries complexas e pensamento analítico
- **Nível 12-14**: Expertise avançada e pensamento estratégico

**Objetivo de aprendizado**: Ao completar todos os níveis, você será capaz de trabalhar com bases de dados históricas complexas, realizar análises estatísticas sofisticadas e extrair insights valiosos de grandes volumes de dados.

---

## Nível 1: Primeiros Passos

### Conhecendo a Base de Dados

**1.1** Quantos registros existem na coleção de indicados ao Oscar?

R: 10889 registros

```javascript
db.oscar.countDocuments();
```

**1.2** Quais são as diferentes categorias de premiação que existem no banco de dados? Liste todas as categorias únicas.

R: 115

```javascript
db.oscar.distinct("categoria");
```

**1.3** Qual foi o primeiro ano de cerimônia do Oscar registrado na base?

R: 1928

```
db.oscar.find().sort({ano_cerimonia : 1}).limit(1)
``` 


**1.4** Qual foi o último ano de cerimônia registrado na base?

R: 2024

```
db.oscar.find().sort({ano_cerimonia : -1}).limit(1)
``` 

**1.5** Quantas cerimônias do Oscar estão registradas no total?

R: 96

```
db.oscar.distinct("ano_cerimonia").length
``` 

**1.6** Atualize os registros da coleção com os dados do Oscar 2025 e 2026 (pesquise os indicados e adicione-os).
R: Não quero
---

```
db.oscar.insertMany([
{ano_filmagem:2023, ano_cerimonia: 2025, cerimonia: 97, categoria:ACTRESS IN LEADING ROLE, nome_do_indicado: Mikey Maddison, nome_do_filme:"Anora", vencedor:1},
blablabla...
])
``` 

## Nível 2: Explorando Categorias

**2.1** Quantas indicações existem para cada categoria? Agrupe por categoria e ordene da mais frequente para a menos frequente.

R: _id: 'DIRECTING' total: 469

  _id: 'SPECIAL ACHIEVEMENT AWARD (Sound Editing)' total: 1

O resto da resposta está no arquivo "Categorias"

```
([{$group: {_id: "$categoria", total:{$sum: 1}}},{$sort:{total: -1}}])
```

**2.2** Qual categoria teve mais indicações ao longo da história do Oscar?

R: Directing
  total: 469

```
db.oscar.aggregate([{$group: {_id: "$categoria", total:{$sum: 1}}},{$sort:{total: -1}},{$limit:1}])
```

**2.3** Qual categoria teve menos indicações ao longo da história?

R:SPECIAL ACHIEVEMENT AWARD (Sound Effects)
  total: 1

```
db.oscar.aggregate([{$group: {_id: "$categoria", total:{$sum: 1}}},{$sort:{total: 1}},{$limit:1}])
```

**2.4** A partir de que ano a categoria "ACTRESS" deixou de existir? (Dica: procure a última cerimônia com essa categoria)

R: 1976

```
db["oscar"].find({categoria: "ACTRESS"}).sort({ano_cerimonia: -1}).limit(1)
```

**2.5** Quais categorias existiam na primeira cerimônia (1928) e não existem mais hoje?

R:  Engineering Effects [1928]
    Writing (Title Writing) [1928]
    Directing (Comedy Picture) [1928]
    Unique and Artistic Picture [1928]
    Outstanding Picture [1929]
    Directing (Dramatic Picture) [1928]
    Art Direction [2012]
    Writing (Original Story) [1942]
    Special Award [2018]
    Actor [1976]
    Actress [1976]

```
db.oscar.aggregate([
  {
    $group: {
      _id: "$categoria",
      primeiro_ano: { $min: "$ano_cerimonia" },
      ultimo_ano: { $max: "$ano_cerimonia" }
    }
  },
  {
    $match: {
      primeiro_ano: 1928,
      ultimo_ano: { $lt: 2024 } // Substitua 2024 pelo último ano presente na sua base
    }
  }
])
```



**2.6** Liste todas as categorias que contêm a palavra "DIRECTING" no nome.

R:'DIRECTING',
  'DIRECTING (Comedy Picture)',
  'DIRECTING (Dramatic Picture)'

```
db.oscar.distinct("categoria", { categoria: /DIRECTING/ })
```

---

## Nível 3: Atores e Atrizes Famosos

### Natalie Portman

**3.1** Quantas vezes Natalie Portman foi indicada ao Oscar?

R: 3

```
db.oscar.countDocuments({ nome_do_indicado: "Natalie Portman" })
```

**3.2** Quantos Oscars Natalie Portman ganhou?

R: 1

```
db.oscar.countDocuments({ nome_do_indicado: "Natalie Portman", vencedor: 1 })
```

**3.3** Em quais anos e por quais filmes Natalie Portman foi indicada?

R:  Closer (2005)
    Black Swan (2011)
    Jackie (2017)
```
db.oscar.find(
  { nome_do_indicado: "Natalie Portman" },
  { _id: 0, ano_cerimonia: 1, nome_do_filme: 1 }
).sort({ ano_cerimonia: 1 })
```

**3.4** Liste todas as indicações de Natalie Portman mostrando: ano, categoria, filme e se venceu.

R: Closer (2005) ACTRESS IN A SUPPORTING ROLE/ Não venceu
    Black Swan (2011) ACTRESS IN A LEADING ROLE/ Venceu
    Jackie (2017) ACTRESS IN A LEADING ROLE/ Não venceu

```
db.oscar.find(
  { nome_do_indicado: "Natalie Portman" },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1, vencedor: 1 }
).sort({ ano_cerimonia: 1 })
```

### Viola Davis

**3.5** Quantas vezes Viola Davis foi indicada ao Oscar?

R: 4
```
db.oscar.countDocuments({nome_do_indicado: "Viola Davis"})
```

**3.6** Quantos Oscars Viola Davis ganhou?

R: 1
```
db.oscar.countDocuments({ nome_do_indicado: "Viola Davis", vencedor: 1 })
```

**3.7** Por quais filmes Viola Davis foi indicada?

R:  Doubt
    The Help
    Fences
    Ma Rainey's Black Bottom


### Amy Adams

**3.8** Amy Adams já ganhou algum Oscar?

R: Não

```
db.oscar.countDocuments({nome_do_indicado: "Amy Adams", vencedor: 1})
```

**3.9** Quantas vezes Amy Adams foi indicada sem ganhar?

R: 6 Vezes

```
db.oscar.countDocuments({nome_do_indicado: "Amy Adams"})
```

### Denzel Washington

**3.10** Denzel Washington já ganhou algum Oscar?

R: Sim
```
db.oscar.countDocuments({nome_do_indicado: "Denzel Washington")
```

**3.11** Quantas vezes Denzel Washington foi indicado ao Oscar?

R: 9 vezes

```
db.oscar.countDocuments({nome_do_indicado: "Denzel Washington")
```

**3.12** Liste todos os Oscars que Denzel Washington ganhou (ano, categoria, filme).

R:  Glory (1990) -  ACTOR IN SUPPORTING ROLE

    Training Day (2002) - ACTOR IN A LEADING ROLE

```
db.oscar.find({nome_do_indicado: "Denzel Washington", vencedor:1}, {ano_cerimonia:1, nome_do_filme:1, categoria:1})
```

---

## Nível 4: Vencedores Históricos

**4.1** Quem ganhou o primeiro Oscar para Melhor Atriz (ACTRESS)? Em que ano e por qual filme?

R: Janet Gaynor ganhou o primeiro Oscar de melhor atriz em 1928 pelo filme "7th Heaven"

```
db.oscar.find({ categoria: "ACTRESS", vencedor: 1 })
  .sort({ ano_cerimonia: 1 }).limit(1)
```

**4.2** Quem ganhou o primeiro Oscar para Melhor Ator (ACTOR)? Em que ano e por qual filme?

R: Emil Janning ganhou o primeiro Oscar de melhor ator em 1928 pelo filme "The Last Command"

```
db.oscar.find({ categoria: "ACTOR", vencedor: 1 })
  .sort({ ano_cerimonia: 1 }).limit(1)
```

**4.3** Quantos vencedores existem ao todo na base de dados?

R: 2070

```
db.oscar.distinct("nome_do_indicado", { vencedor: 1 }).length
```

**4.4** Liste todos os filmes que ganharam o Oscar de Melhor Filme (categoria "OUTSTANDING PICTURE" ou "BEST PICTURE").

R: Olhe o arquivo "Oustanding Movies"

```
db.oscar.find(
  { categoria: { $in: ["OUTSTANDING PICTURE", "BEST PICTURE"] }, vencedor: 1 },
  { _id: 0 ,categoria: 1, ano_cerimonia: 1, nome_do_filme: 1 }
```
**4.5** Quantos filmes diferentes já ganharam o Oscar?

R: 1329

```
db.oscar.distinct("nome_do_filme", { vencedor: 1 }).length
```

---

## Nível 5: Análise de Indicações

**5.1** Quais atores/atrizes foram indicados mais de uma vez? Liste o nome e o número de indicações.

R: Olhe o arquivo "Queridinhos"

```
db.oscar.aggregate([
  { $match: { categoria: { $regex: "ACTOR|ACTRESS", $options: "i" } } },
  { $group: { _id: "$nome_do_indicado", total_indicacoes: { $sum: 1 } } },
  { $match: { total_indicacoes: { $gt: 1 } } },
  { $sort: { total_indicacoes: -1 } }
]).forEach(doc => print(`${doc._id} (${doc.total_indicacoes})`));
```

Só consegui resolver com o robozão :(

**5.2** Qual ator ou atriz tem o maior número de indicações na história do Oscar?

R: Meryl Streep com 21 indicações. A query anterior já ordena por qtd de indicações

**5.3** Quais atores foram indicados mais de 3 vezes, mas nunca ganharam?

R: Olhe o arquivo "Azarados"

```
db.oscar.aggregate([
  { $match: { categoria: { $regex: "ACTOR|ACTRESS", $options: "i" } } },
  { 
    $group: { 
      _id: "$nome_do_indicado", 
      total_indicacoes: { $sum: 1 },
      vitorias: { $sum: "$vencedor" }
    } 
  },
  { 
    $match: { 
      total_indicacoes: { $gt: 3 },
      vitorias: 0
    } 
  },
  { $sort: { total_indicacoes: -1 } }
]).forEach(doc => print(`${doc._id} (${doc.total_indicacoes})`));
```

**5.4** Encontre todos os artistas que foram indicados em categorias diferentes (ex: ator e diretor).

R: Olhe o arquivo "Protean"

```
db.oscar.aggregate([
  // 1. Agrupa por artista e coleta um conjunto de categorias únicas
  { 
    $group: { 
      _id: "$nome_do_indicado", 
      categorias: { $addToSet: "$categoria" },
      total_indicacoes: { $sum: 1 }
    } 
  },
  // 2. Filtra apenas quem tem mais de 1 categoria diferente (verifica se o índice 1 do array existe)
  { 
    $match: { 
      "categorias.1": { $exists: true } 
    } 
  },
  // 3. Ordena pelo maior número de indicações (ou por _id: 1 para ordem alfabética)
  { 
    $sort: { total_indicacoes: -1 } 
  }
]).forEach(doc => print(`${doc._id} (${doc.total_indicacoes}) - [${doc.categorias.join(", ")}]`));
```

Robozão dnv :(

**5.5** Quantos indicados têm exatamente 1 indicação na história?

R: 5589

```
db.oscar.aggregate([
  { $group: { _id: "$nome_do_indicado", total_indicacoes: { $sum: 1 } } },
  { $match: { total_indicacoes: 1 } },
  { $count: "total_indicados_unicos" }
]);
```

**5.6** Qual o maior números de indicados em um único ano? Essa é uma pergunta franca.

R: 1944 com 164 indicados

```
  { $group: { _id: "$ano_cerimonia", indicados: { $addToSet: "$nome_do_indicado" } } },
  { $project: { ano: "$_id", total: { $size: "$indicados" } } },
  { $sort: { total: -1 } },
  { $limit: 1 }
])
```

---

## Nível 6: Análise de Filmes

### Toy Story

**6.1** A série de filmes Toy Story ganhou Oscars em quais anos?

R:  Toy Story 3 em 2011 por ANIMATED FEATURE FILM e MUSIC (Original SOng)
    Toy Story 4 em 2020 por ANIMATED FEATURE FILM

```
db.oscar.find(
  { nome_do_filme: /Toy Story/i, vencedor: 1 },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1 }
)
```
  

**6.2** Quantas indicações a franquia Toy Story recebeu no total?

R: 11

```
db.oscar.countDocuments({ nome_do_filme: /Toy Story/ })
```

**6.3** Em quais categorias os filmes Toy Story foram indicados?

R:  'ANIMATED FEATURE FILM',
    'BEST PICTURE',
    'MUSIC (Original Musical or Comedy Score)',
    'MUSIC (Original Song)',
    'SOUND EDITING',
    'WRITING (Adapted Screenplay)',
    'WRITING (Screenplay Written Directly for the Screen)

```
db.oscar.distinct("categoria", { nome_do_filme: /Toy Story/ })
```

### Crash

**6.4** Em qual edição do Oscar o filme "Crash" concorreu?

R: O filme Crash concorreu na 78° edição do Oscar no ano de 2006

```
db.oscar.find({nome_do_filme: "Crash"})

```

Obs: Depois da query, fiz uma conta simples. a primeira edição ocoreu em 1928, Crash concorreu em 2006. 2006 - 1928 = 78

**6.5** Quantas indicações o filme "Crash" recebeu?

R: 6

```
db.oscar.countDocuments({nome_do_filme: "Crash"})
```

**6.6** "Crash" ganhou o Oscar de Melhor Filme?

R: Sim

```
db.oscar.find({
  nome_do_filme: "Crash",
  categoria: { $in: ["BEST PICTURE", "OUTSTANDING PICTURE"] },
  vencedor: 1
})
```

### Central do Brasil

**6.7** O filme "Central do Brasil" aparece no banco de dados?

R: Não

```
db.oscar.find({nome_do_filme: "Central Brasil"})
```

**6.8** Se sim, quantas indicações "Central do Brasil" recebeu?

R: Não está no banco de dados, logo não tem nenhuma indicação

---

## Nível 7: Operações de Atualização

**7.1** No campo "vencedor", altere todos os valores "true" (string) para true (booleano) e "false" (string) para false (booleano).

R:
```
db.oscar.updateMany({ vencedor: 1 }, { $set: { vencedor: true } })
```

```
db.oscar.updateMany({ vencedor: 0 }, { $set: { vencedor: false } })
```

**7.2** Inclua no banco 3 filmes que nunca foram nomeados ao Oscar, mas que você acha que merecem. Use dados fictícios mas realistas.

**7.3** Adicione uma nova categoria chamada "BEST INTERNATIONAL FEATURE FILM" com alguns vencedores recentes (2020-2024).
R:
```
db.oscar.insertMany([
  {
    ano_cerimonia: 2020,
    categoria: "BEST INTERNATIONAL FEATURE FILM",
    nome_do_indicado: "South Korea",
    nome_do_filme: "Parasite",
    vencedor: true
  },
  {
    ano_cerimonia: 2021,
    categoria: "BEST INTERNATIONAL FEATURE FILM",
    nome_do_indicado: "Denmark",
    nome_do_filme: "Another Round",
    vencedor: true
  },
  {
    ano_cerimonia: 2022,
    categoria: "BEST INTERNATIONAL FEATURE FILM",
    nome_do_indicado: "Japan",
    nome_do_filme: "Drive My Car",
    vencedor: true
  },
  {
    ano_cerimonia: 2023,
    categoria: "BEST INTERNATIONAL FEATURE FILM",
    nome_do_indicado: "Germany",
    nome_do_filme: "All Quiet on the Western Front",
    vencedor: true
  },
  {
    ano_cerimonia: 2024,
    categoria: "BEST INTERNATIONAL FEATURE FILM",
    nome_do_indicado: "United Kingdom",
    nome_do_filme: "The Zone of Interest",
    vencedor: true
  }
]);
```

**7.4** Corrija possíveis erros de digitação nos nomes dos filmes (ex: espaços extras, caracteres especiais desnecessários).
R:
```
db.oscar.updateMany(
  {},
  [{ $set: { nome_do_filme: { $trim: { input: "$nome_do_filme" } } } }]
)
```

**7.5** Remova todos os registros com valor NULL no campo nome_do_filme.

R:
```
db.oscar.deleteMany({ nome_do_filme: null })
```

---

## Nível 8: Análise Temporal

**8.1** Quantas indicações aconteceram por década? Agrupe por década (1920s, 1930s, etc.) e mostre o total.

**8.2** Em qual década houve o maior número de indicações?

**8.3** Como o número de categorias evoluiu ao longo dos anos? Mostre quantas categorias únicas existiam a cada década.

**8.4** Qual foi o ano com o maior número de indicações registradas?

**8.5** Calcule a taxa de crescimento de indicações comparando a primeira década com a última.

---


## Nível 9: Questões Históricas e Sociais

### Representatividade

**9.1** Sidney Poitier foi o primeiro ator negro a ser indicado ao Oscar. Em que ano ele foi indicado? Por qual filme?

**9.2** Sidney Poitier ganhou o Oscar nessa indicação?

**9.3** Quantos atores/atrizes negros foram indicados na categoria ACTOR ou ACTRESS antes de 1970?

**9.4** Liste todos os filmes dirigidos por mulheres que ganharam algum Oscar.

### Coincidências

**9.5** Denzel Washington e Jamie Foxx já concorreram ao Oscar no mesmo ano?

**9.6** Se sim, em qual ano e quem ganhou?

**9.7** Encontre casos onde o mesmo filme ganhou Oscar em múltiplas categorias na mesma cerimônia. Mostre o nome do filme e quantas categorias ele venceu.

---

## Nível 10: Análise Avançada

**10.1** Quais filmes ganharam o Oscar de Melhor Filme ("OUTSTANDING PICTURE" ou "BEST PICTURE") e Melhor Diretor na mesma cerimônia?

**10.2** Qual filme recebeu o maior número de indicações em uma única cerimônia?

**10.3** Qual filme teve a maior taxa de conversão (porcentagem de indicações que viraram vitórias)?

**10.4** Encontre atores que foram indicados em anos consecutivos. Liste o nome e os anos.

**10.5** Qual a média de indicações por cerimônia ao longo da história?

**10.6** Identifique "surpresas" - indicados em categorias principais (ACTOR, ACTRESS, BEST PICTURE) cujo filme só teve uma indicação.

---

## Nível 11: Desafios Complexos

**11.1** Crie um ranking dos 10 filmes mais premiados da história (que ganharam mais Oscars).

**11.2** Crie um ranking dos 10 artistas (atores/diretores) mais indicados da história, independente da categoria.

**11.3** Encontre "azarões" - artistas com mais de 5 indicações e 0 vitórias.

**11.4** Qual categoria tem a maior concentração de vitórias (menos vencedores diferentes ao longo do tempo)?

**11.5** Calcule a "competitividade" de cada categoria (média de indicados por cerimônia).

**11.6** Encontre filmes que foram indicados em uma categoria em um ano e ganharam em outra categoria em outro ano.

---

## Nível 12: Casos Práticos

### Cenário 1: Curadoria de Mostra de Cinema

Você está organizando uma mostra de cinema e precisa selecionar filmes.

**12.1** Liste os 20 filmes mais premiados do Oscar para sua mostra.

**12.2** Selecione 5 filmes de cada década (1930s até 2020s) que ganharam pelo menos um Oscar.

**12.3** Crie uma lista de "clássicos esquecidos" - filmes que ganharam Oscars, mas são de mais de 50 anos atrás.

### Cenário 2: Análise para Documentário

Você está produzindo um documentário sobre a história do Oscar.

**12.4** Identifique os 5 momentos mais importantes (cerimônias com mais premiações históricas).

**12.5** Liste todos os "primeiros" históricos (primeira mulher a ganhar melhor direção, primeiro ator negro, etc.) - use sua criatividade para encontrar esses marcos.

**12.6** Encontre casos de "injustiça" - filmes/atores muito indicados, mas que nunca ganharam.

### Cenário 3: Estatísticas para Apostas

Você trabalha para um site de apostas e precisa de estatísticas.

**12.7** Qual a probabilidade histórica de um filme indicado em 10 categorias ganhar Melhor Filme?

**12.8** Atores que ganharam Melhor Ator tendem a ter quantas indicações antes da primeira vitória?

**12.9** Qual categoria tem os vencedores mais "previsíveis" (mesmo artista/filme ganha múltiplas vezes)?

---

## Nível 13: Queries Criativas

**13.1** Encontre todos os filmes cujo nome começa com "The" e ganharam pelo menos um Oscar.

**13.2** Liste todos os indicados cujo nome contém um sobrenome composto (ex: "Mary-Louise Parker").

**13.3** Encontre todas as cerimônias onde houve empate (múltiplos vencedores na mesma categoria no mesmo ano).

**13.4** Crie uma query que simule uma "loteria" - selecione 5 filmes aleatórios que ganharam Melhor Filme.

**13.5** Encontre padrões nos nomes dos filmes vencedores (ex: quantos têm uma palavra só, duas palavras, etc.).

---

## Desafio Final: Dashboard Completo

**14.1** Crie UMA ÚNICA query de agregação que retorne um dashboard executivo com:
   - Total de indicações
   - Total de cerimônias
   - Total de vencedores
   - Categoria com mais indicações
   - Filme mais premiado
   - Ator/atriz mais indicado(a)
   - Década com mais premiações
   - Número de categorias únicas

---



Bons estudos!
