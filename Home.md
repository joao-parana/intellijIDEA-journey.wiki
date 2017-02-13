Welcome to the intellijIDEA-journey wiki!

Factory Method Desig Pattern proposto por GoF 1995

![Factory Method GoF 1995](http://www.plantuml.com/plantuml/png/TKzB2i8m4Dtd54DNBL8F48fGnO8xbxeSqmY1sjHyG55FuyA3z6B6agHMS3EBzvltyA2DGcQ0DQWrR9MihP5m8m0pa1rNsB_wfzobsG-oTyY3J5mby8lXRHs1ARtyGwyQmLl3YN177P5ng5mXgQwRolTWIg3tf4PqaiAwjQUCng1Gn1k9ZuHy4HTHi1f7mZ7Z5mg9ucShj30uF1iM9iGhlc9Af_q8IDnKv7b82jmONDpdWNm3)

```java
@startuml
abstract class Produto {
  + operaçãoX()
  + operaçãoY()
}
class ProdutoA extends Produto
class ProdutoB extends Produto
class Cliente
interface FactoryIF {
  + criaProduto(tipo: Enum): Produto
}
class Factory
Cliente -> Produto : usa
Cliente --> FactoryIF : "requisita criação"
Factory -> ProdutoA : cria
ProdutoB <-- Factory : cria
FactoryIF <|. Factory
@enduml
```