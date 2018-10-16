## 0. Setup 

1. Instalar o ElasticSearch (Requer JRE >= 8)

2. Criar um shortcut para execução de `elasticsearch.bat` em modo **Administrator**

## 1. Implementar uma biblioteca `task-service.js`

Implemente numa biblioteca `task-service.js` a classe `TaskService` para gestão de tarefas armazenadas numa base de dados ElasticSearch. Os documentos `task` seguem uma organização semelhante à usada na aula 16.

A biblioteca `task-service.js` deve ter uma estrutura semelhante à usada em [stream-json-parser.js](https://github.com/isel-leic-pi/PI-1819i-LI51N/blob/master/aula12-stream-json-parser/lib/stream-json-parser.js). Ou seja, a biblioteca exporta a classe (função construtora) `TaskService` que tem um método estático `init` responsável por criar uma instância de `TaskService`.

`TaskService` tem os seguintes membros:
* construtor com parâmetros `host` e `index` que formam o URI dos recursos na base de dados ElasticSearch.
* método estático `init(host, index)`
* método de instância ` getTask(id, cb)`
* método de instância `findBy(prop, value, cb)` -- devolve um _array_ com as **tarefas** que tenham a propriedade `prop` com o valor `value`. Use o path `_search?q=prop:value`.
* método de instância `delete(id, cb)`
* método de instância `insert(title, description, local, cb)` -- o callback `cb` tem a assinatura `(err, _id) => void` onde `_id` é o identificador único da tarefa gerado pelo ElasticSearch na inserção do documento com o método `POST`
* método de instância `update(task, cb)`

Implemente testes unitários que validem o funcionamento dos métodos anteriores.

## 3. Implemente uma aplicação consola para executar operações sobre `task-service.js`.

Use o módulo `commander` descrito na secção “6.1 Creating a Command-Line Program in Node.js with Commander” do livro de referência.
