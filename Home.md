# Bem Vindo ao Simples!

O objetivo desse projeto é trazer uma alternativa simples e progressiva para o desenvolvimento em PHP.

O projeto é pequeno e consiste de apenas 7 (sete) grandes áreas:

## Estrutura do projeto

### [Kernel](https://github.com/phpzm/simples/wiki/Kernel)
Agrupa os principais handlers, é usado para acessar as configurações e resolução dos pedidos feitos a aplicação.

### [Http](https://github.com/phpzm/simples/wiki/Http)
Esta seção abriga os recursos de manipulação de Requests e Responses, sendo também onde ficam os principais Controllers que serão estendidos pela aplicação.

### [Route](https://github.com/phpzm/simples/wiki/Route)
O namespace de rotas será usado para compor as rotas da sua aplicação. Ele consiste basicamente no mecanismo para incluir as rotas na lista de possibilidades, o algoritmo de pesquisa (baseado em expressões regulares), facilitadores de sintaxe para criação otimizada de rotas e rotinas flexíveis de testes de transição entre rotas.

### [Data](https://github.com/phpzm/simples/wiki/Data)
Este pacote contém recursos que manipulam registros e coleções dispensando o uso de models como objetos de dados. Esta abordagem embora seja mais apropriada ao uso do model `DataMapper` também estará disponível no `ActiveRecord`.

### [Model](https://github.com/phpzm/simples/wiki/Model)
Com as classes, traits e tudo o mais desta seção do projeto é possível compor classes definindo sua estrutura e mapeamento de relacionamentos de forma descomplicada e efetiva.

### [Persistence](https://github.com/phpzm/simples/wiki/Persistence)
Normalmente acoplada aos models também é possível usar a camada de persistência através de um simples construtor de comandos capaz de compor instruções para serem executados nos serviços de armazenamento.

### [Template](https://github.com/phpzm/simples/wiki/Template)
O namespace que agrupa os recursos relacionados a templates é obviamente simples, mas suporta layouts e seções ; )

## [Por onde começar](https://github.com/phpzm/simples/wiki/Model)