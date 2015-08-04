Bem-vindos ao wiki do trabalho sobre Neo4J!

O Neo4J, como é um banco de dados orientado a grafos, possui uma linguagem própria para fazer sua consultadas, chamada cypher.

Aqui deixaremos um pequeno exemplo para um primeiro uso, mas aconselhamos que pesquise como utilizar a linguagem para suas consultas, caso precise de consultas mais avançadas.

--- Para criar um novo nó, o comando seria basicamente esse: CREATE (n {name:"World"}) RETURN "hello", n.name, onde 'n' seria o nome do nó e name o campo desse nó, que no exemplo recebe a string "World". No caso, estamos retornando uma string "hello" e recuperando do nó n o campo name. 

--- Para fazer um select simples usamos o comando: MATCH (n:'nomeDoNó') RETURN n LIMIT 25. Nesse exemplo, estamos retornando todos os elementos do nó que passamos como referência e limitando a mostrar apenas 25 desses registros.

