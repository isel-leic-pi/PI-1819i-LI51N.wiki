**Aulas**
* [Aula 01 - Apresentação](#aula-01)
* [Aula 02 - JS Intro; Scopes;](#aula-02)
* [Aula 03 - Tipos, Objectos e Funções](#aula-03)
---

## <a name="aula-01">Aula 01 - Apresentação</a>
_10-09-2018_

**Sumário**
* Apresentação da disciplina de Programação na Internet -- PI
* Regras de avaliação
* Bibliografia
* Documentação suplementar: [nodeschool.io](https://nodeschool.io/) e [github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)

## <a name="aula-02">Aula 02 - JS Intro; Scopes;</a>
_11-09-2018_

* Standard de uma linguagem de script. **ECMA – 262**
* Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objectivo inicial de uma linguagem de _scripting_ para o browser, até à versão **EcmaScript 6**
* Análise das características da linguagem de programação Javascript como: **dinâmica**, **untyped**, e **interpretada**.
* Papel da linguagem Javascript como: alto nível (e.g. Java, C\#, etc) e intermédia (e.g. bytecodes, IL).
* Ambiente de desenvolvimento:
   * Modo `use strict`
   * **ESLint** -- Javascript _linter_
   * Editor e.g. Visual Code, Notepad, InteliJ, etc.
* `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
* `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.

## <a name="aula-03">Aula 03 - Tipos, Objectos e Funções</a>
_11-09-2018_


* Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
* Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
* operador `typeof` e `instanceof`
* **Objecto Literal**: `{ prop1: valor1, prop: valor2, …}`
* **propriedades** são membros de um objecto que armazenam valores.
* Uma propriedade que armazena uma função é um **método**

***

Introspecção sobre objectos em Javascript  (comparação com Reflexão via .Net ou Java):

   * Enumeração sobre nomes das propriedades  de um objecto – `for(var key in objRef)`
   * Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
   * Chamar um método com nome dado por uma expressão: `obj[exp]()`

Dinâmica -- Adicionar e remover propriedades em Tempo de Execução:

   * `obj.nova_prop` -- adicionar uma propriedade que não existe
   * `delete obj.prop` -- remover uma propriedades existente 

***

* **Funções** são **first-class objects** -- as funções têm todas funcionalidades que tem qualquer outro objecto JavaScript:
   * Podem ser atribuídas a variáveis
   * Podem ser passadas por parâmetro
   * Podem ter propriedades definidas pelo programador (campos ou métodos)
* **Funções** têm uma capacidade adicional sobre os objectos que é poderem ser **invocadas**.

