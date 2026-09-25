@startuml
left to right direction
skinparam packageStyle rectangle

actor "Leitor" as leitor
actor "Bibliotecario" as bibliotecario

rectangle "Biblioteca Digital" {
  usecase "Realizar leitura" as UC01
  usecase "Salvar livros" as UC02
  usecase "Adicionar comentários" as UC03
  usecase "Resumir livros com IA" as UC04
  usecase "Gerar questionários com IA" as UC05
  usecase "Consultar obras" as UC06
  usecase "Realizar inclusão de obras" as UC07
  usecase "Realizar atualização de obras" as UC08
  usecase "Remover obra" as UC09
}

leitor --> UC01
leitor --> UC02
leitor --> UC03
leitor --> UC04

bibliotecario --> UC07
bibliotecario --> UC08
bibliotecario --> UC09

UC01 ..> UC06 : <<include>>
UC02 ..> UC06 : <<include>>
UC03 ..> UC06 : <<include>>
UC04 ..> UC06 : <<include>>
UC08 ..> UC06 : <<include>>
UC09 ..> UC06 : <<include>>

UC05 ..> UC04 : <<extend>>
@enduml