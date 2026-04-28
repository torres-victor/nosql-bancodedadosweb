## Fast Burguer


- Criando um novo banco de dados

```
use fastBurguer
```

- Exibindo todos os bancos existentes

```
show dbs
```

- Criando duas collections e inserindo mais de um dado dentro de cada uma

```
db.lanches.insertMany([
    {
        id: 1,
        nome: "X-Burguer",
        preco: 10.00,
        peso: "220g",
        ingredientes: ["Pão", "Carne", "Queijo"]
    },

    {
        id: 2,
        nome: "X-Salad",
        preco: 15.00,
        peso: "260g",
        ingredientes: ["Pão", "Carne", "Queijo", "Alface", "Tomate"]
    },

    {
        id: 3,
        nome: "X-Bacon",
        preco: 20.00,
        peso: "280g",
        ingredientes: ["Pão", "Carne", "Queijo", "Alface", "Tomate", "Bacon"]
    }
]);
```

```
db.bebidas.insertMany([
    {
        id: 1,
        nome: "Coca-Cola",
        preco: 5.00,
        tamanho: "Lata"
    },

    {
        id: 2,
        nome: "Fanta",
        preco: 5.00,
        tamanho: "Lata"
    },

    {
        id: 3,
        nome: "Guaraná",
        preco: 5.00,
        tamanho: "Lata"
    }
]);
```

- Exibindo todas as collections existentes dentro do banco ativo

```
show collections
```

- Retornando todos os dados das collections criadas

```
db.lanches.find();
db.bebidas.find();
```

- Realizando o backup do banco de dados e de todas as collections

```
mongodump --db fastBurguer --out fastBurguer
```

- Deletando o banco de dados ativo no momento

```
db.dropDatabase();
```

- Restaurando banco de dados

```
mongorestore fastBurguer
```

- Exibindo os bancos existentes

```
show dbs
```

- Deletando o banco de dados ativo no momento

```
db.dropDatabase();
```