**Processo de instalação:**

* Baixar o MongoDB no site www.mongoDB.org/download. A sugestão é baixar na raiz (c:\MongoDB) do HD.

* Atualizar a variável de ambiente Path, adicionando um novo valor com o caminho (c:\MongoDB\Bin) para a pasta pasta bin

* Criar pasta c:\data\db para armazenar o banco de dados.

* Criar serviço do MongoDB com o seguinte comando no prompt de comando do windows: 
mongod -dbpath=c:\data\db -logpath=c:\data\db\log.txt -install

* Apos criar o serviço, iniciá-lo em modo automático no windows Service (services.msc).

* Apos subir o serviço, realize um teste de conexão, digitando no prompt o comando "mongo". se estiver correto será exibido a versão instalada.