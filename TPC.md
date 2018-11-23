## <a name="tpc-01">TPC 01</a> ##

* Instalar o [node.js](https://nodejs.org)
* Instalar o workshop [Javascripting do nodeschool.io/](https://github.com/sethvincent/javascripting)
* Resolver o maior número de exercícios do workshop Javascripting 

## <a name="tpc-02">TPC 02</a> ##

* Resolver o workshop [Functional Javascript](https://github.com/timoxley/functional-javascript-workshop)

## <a name="tpc-03">TPC 03</a> ##

* Resolver o workshop [Planet Proto](https://github.com/sporto/planetproto)


## <a name="tpc-04">TPC 04</a> ##

* Resolver o workshop [Learn you node](https://github.com/workshopper/learnyounode)

## <a name="tpc-05">TPC 05</a> ##

Alterar o programa `app10-tcp-server` para aceitar da linha de comando vários nomes de ficheiros.
A aplicação escuta alterações sobre todos os ficheiros e notifica todos os clientes.

## <a name="tpc-06">TPC 06</a> ##

[Enunciado do Laboratório 3](https://github.com/isel-leic-pi/PI-1819i-LI51N/wiki/Laborat%C3%B3rio-3)

## <a name="tpc-07">TPC 07</a> ##

1. Implementar o módulo `parallel.js` que exporta a função utilitária `parallel(tasks, callback)` -- _Run the `tasks` array of functions in parallel. If any of the functions pass an error to its callback, the main `callback` is immediately called with the value of the error. Once the `tasks` have completed, the results are passed to the final `callback` as an array._

2. Implementar um teste unitário para o módulo anterior baseado no exemplo de [https://caolan.github.io/async/docs.html#parallel](https://caolan.github.io/async/docs.html#parallel)

3. Alterar a implementação do método [addBook()](https://github.com/isel-leic-pi/PI-1819i-LI51N/blob/master/aula21-b4-addBook-to-Bundle/lib/bundle.js#L46) para que os dois pedidos GET de `books` e `bundles` sejam executados em paralelo através da utilização da função `parallel` do ponto 1.

## <a name="tpc-08">TPC 08</a> ##

Implementar o `bundle-mock` baseado em `Promise` e validar nos respectivos teste unitarios.