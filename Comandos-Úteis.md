A seguir alguns comandos uteis que podem ser executados no prompt de comando do Windows ou no Robomongo.

**Comandos uteis do MongoDB via prompt de comando:**
* Criação de banco de dados: use dbCursoMongoDb
* Lista banco de dados existentes: show dbs
* Informar o banco de dados logado: db

**Consultas de documentos:**
* db.colecao1.find() //Retorna todos os documentos completos
* db.colecao1.find().pretty() //Retorna em formato json
* db.colecao1.findOne() //Retorna apenas um documento**
* db.colecao1.findOne({nome:'Andre Silva'},{email:0}) //Retorna todos os campos do documento, com exceção do campo email.

**Atualização de documentos:**
* db.colecao1.update({nome:'Andre Silva'},{nome:'Andre Tiago Silva'}) //atualiza o nome e exclui os outros campos.
* db.colecao1.update({nome:'Andre Silva'},{$set:{nome:'Andre Tiago Silva'}}) //atualiza apenas o nome.
* db.colecao1.update({nome:'Andre Silva'},{$set:{nome:'Andre Tiago Silva'}},{multi:true}) //atualiza apenas o campo nome de todos os documentos com o nome definido no criterio de busca.
* db.colecao1.update({nome:'Andre Silva'},{$set:{nome:'Andre Tiago Silva'}},{multi:true,upsert:1}) //atualiza apenas o campo nome de todos os documentos com o nome definido no criterio de busca e caso não exista insere o documento.
		
**Exclusão de documentos:**
db.colecao1.remove({nome:'maria'}) //remove o documento com o nome maria														


**$regex:** 
* db.colecao1.find({nome:{$regex:/^Maria/}}) // Retorna os documentos com nomes que começam com a descrição "Maria"
* db.colecao1.find({nome:{$regex:/.*Maria*./}}) // Retorna os documentos com nomes que tem a descrição "Maria"
* db.colecao1.find({nome:{$regex:/^\d.*$/}}) // Retorna os documentos com nomes que tenham a descrição em valor decimal

**Like**
* db.colecao1.find({nome:/Maria/}) // Retorna os documentos que possui o nome Maria
* db.colecao1.find({nome:/Maria$/}) // Retorna os documentos que termina com nome Maria
* db.colecao1.find({nome:/^Maria/}) // Retorna os documentos que inicia com nome Maria
* db.colecao1.find({nome:/^MARIA/i}) // Retorna os documentos que inicia com nome Maria ignorando o case sensitive

**Sort**
* db.colecao1.find().sort({idade:1}) //(Ordena o resultado pelo campo idade em ordem crescente)
* db.colecao1.find().sort({idade:-1}) //(Ordena o resultado pelo campo idade em ordem decrescente)
* db.colecao1.find({},{_id:0, nome:1, idade:1}).sort({idade:1}) //Retorna em ordem crescente apenas os campos nome e idade.
* db.colecao1.find({idade:{$exists:true}},{_id:0, nome:1, idade:1}).sort({idade:1}) //Retorna em ordem crescente apenas os campos nome e idade, somente os documentos que possuem o campo idade.
* db.colecao1.find({idade:{$exists:true}},{_id:0, nome:1, idade:1}).sort({idade:1}).limit(1) //Limita o resultado para 1 documento
* db.colecao1.find({idade:{$exists:true}},{_id:0, nome:1, idade:1}).sort({idade:1}).limit(1).skip(2) //Limita o resultado para 1 documento apos o 2º documento

**Operadores:**
* **$gt:** db.colecao1.find({idade:{$gt:10}}) // Retorna os documentos com idade maior a 20
* **$gte:** db.colecao1.find({idade:{$gte:10}}) // Retorna os documentos com idade maior igual a 20
* **$lt:** db.colecao1.find({idade:{$lt:20}}) // Retorna os documentos com idade menor a 20
* **$lte:** db.colecao1.find({idade:{$lte:20}}) // Retorna os documentos com idade menor igual a 20
* **$ne:** db.colecao1.find({estadocivil:{$ne:'casada'}}) // Retorna apenas os documento com estado civil diferente de casada
* **$eq:** db.colecao1.find({estadocivil:{$eq:'casada'}}) // Retorna apenas os documento com estado civil casada
* **$in:** db.colecao1.find({idade:{$in:[10,20]}}) // Retorna apenas os documentos com idade 10 e 20
* **$nin:** db.colecao1.find({idade:{$nin:[10,20]}}) // Retorna os documentos exceto os documentos com idade 10 e 20
* **distinct:** db.colecao1.distinct("estadocivil") // Retorna apenas os estados civis distintos
* **$or:** db.colecao1.find({$or: [{nome: {$eq:"Maria 1"}}, {idade: {$eq:15}}]}) // retorna apenas documentos com nome igual a "Maria 1" ou idade igual a 15
* **$and:** db.colecao1.find({$and: [{nome: {$regex:/.*Maria*./}}, {idade: {$eq:15}}]}) // retorna documentos com nome tenha a descrição "Maria" e a idade seja igual a 15
* **Exists:** db.colecao1.find({estadocivil:{$exists:true}}) // Retorna somente os documentos que possuem o campo estadocivil
