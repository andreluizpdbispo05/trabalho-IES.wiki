# TG1 — Modelo de Caso de Uso: Biblioteca Digital

**Disciplina:** Introdução à Engenharia de Software
**Integrantes:** Ana Carolina (10771387), André Bispo (10190670), Hector Chust (10771402), Mariana Fidelis (10721308)

## 1. Contexto

A digitalização de acervos vem ganhando força com a democratização das
ferramentas necessárias para essa tarefa. No entanto, digitalizar não basta:
é preciso um sistema que permita gerenciar as obras digitalizadas e
disponibilizá-las de forma organizada.

A Biblioteca Digital é um sistema de gerenciamento de obras virtuais que
permite a leitores de qualquer parte do mundo acessar remotamente o acervo
digitalizado de uma biblioteca, tornando o acesso democrático e de baixo custo.

No sistema, os bibliotecários realizam a inclusão (digitalização), a
atualização e a remoção de obras, além de consultá-las. Os leitores podem
consultar o acervo, realizar a leitura, salvar livros, adicionar comentários,
resumir obras utilizando inteligência artificial e gerar questionários a
partir de um livro ou de um conjunto de livros.

**Envolvidos:** estudantes, pesquisadores e público em geral interessado em
acessar o conteúdo das obras do acervo.

**Critérios de qualidade:** o principal é a simplicidade, disponibilizando as
funções de forma fácil e rápida. Segurança e disponibilidade das informações
também são critérios relevantes.

## 2. Atores

| Ator | Descrição |
|---|---|
| Leitor | Estudante, pesquisador ou membro do público geral que consulta o acervo e consome o conteúdo das obras |
| Bibliotecário | Responsável pela gestão do acervo digital: inclusão, atualização e remoção de obras |

## 3. Diagrama de Casos de Uso

<img width="838" height="1003" alt="Diagrama_DCU_TG1 drawio-3" src="https://github.com/user-attachments/assets/7a3685c5-1d1c-463f-8bed-6a218d7112e5" />

## 4. Casos de Uso

| Caso de Uso | Descrição |
|---|---|
| Realizar leitura | Permite ao Leitor abrir uma obra do acervo e realizar a leitura no sistema |
| Salvar livros | Permite ao Leitor guardar uma obra em sua estante pessoal para acesso posterior |
| Adicionar comentários | Permite ao Leitor registrar comentários sobre uma obra |
| Resumir livros com IA | Gera, por inteligência artificial, um resumo do conteúdo de uma obra |
| Gerar questionários com IA | Gera, por inteligência artificial, um questionário a partir de uma ou mais obras |
| Consultar obras | Permite localizar obras no acervo por título, autor ou categoria |
| Realizar inclusão de obras | Permite ao Bibliotecário digitalizar e cadastrar uma nova obra no acervo |
| Realizar atualização de obras | Permite ao Bibliotecário alterar os dados ou o arquivo de uma obra existente |
| Remover obra | Permite ao Bibliotecário excluir uma obra do acervo |

## 5. Decisões de modelagem

**Ausência do caso de uso "Fazer login".** O grupo optou por não incluí-lo,
por não constar na descrição do sistema fornecida. A modelagem foi mantida
fiel aos requisitos levantados.

**Uso do relacionamento de inclusão.** Os casos de uso que operam sobre uma
obra específica incluem obrigatoriamente "Consultar obras", uma vez que é
necessário localizar a obra no acervo antes de qualquer operação sobre ela.

**Uso do relacionamento de extensão.** "Gerar questionários com IA" estende
"Resumir livros com IA" por se tratar de funcionalidade opcional: o Leitor
pode encerrar a interação após obter o resumo, sem solicitar o questionário.

## 6. Especificações de Caso de Uso

### 6.1 [Ana Carolina] — UC01 Realizar leitura
 
| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC01 |
| **Nome** | Realizar leitura |
| **Atores** | Leitor |
| **Sumário** | Permite que o Leitor localize uma obra no acervo e realize sua leitura diretamente no sistema, navegando entre as páginas e retomando do ponto onde parou. |
| **Pré-condição** | A obra deve estar disponível no acervo digital |
| **Pós-condição** | A obra é exibida em modo de leitura e a última página acessada fica registrada |
| **Pontos de Inclusão** | Consultar obras |
| **Pontos de Extensão** | - |
 
#### Fluxo Principal
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O Leitor seleciona a opção "Ler obra" | |
| | 2. O sistema aciona o caso de uso Consultar obras |
| 3. O Leitor seleciona a obra desejada no resultado da consulta | |
| | 4. O sistema verifica a disponibilidade do arquivo digitalizado |
| | 5. O sistema abre a obra em modo de leitura e exibe a primeira página |
| 6. O Leitor navega entre as páginas da obra | |
| | 7. O sistema registra a última página visualizada |
| 8. O Leitor encerra a leitura | |
| | 9. O sistema salva o ponto de parada e retorna à tela anterior. Caso de uso é encerrado |
 
#### Fluxo Alternativo 1: O Leitor já havia iniciado a leitura da obra
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | 5.1.1. O sistema identifica um ponto de parada registrado para essa obra |
| | 5.1.2. O sistema pergunta ao Leitor se deseja retomar a leitura |
| 5.1.3. O Leitor confirma a retomada | |
| | 5.1.4. O sistema abre a obra na última página lida e volta ao passo 6 do fluxo principal |
 
#### Fluxo Alternativo 2: O Leitor ajusta a exibição
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 6.1.1. O Leitor altera o tamanho da fonte ou o modo de exibição | |
| | 6.1.2. O sistema aplica a configuração e a mantém para as próximas leituras |
| | 6.1.3. O sistema volta ao passo 6 do fluxo principal |
 
#### Fluxo de Exceção 1: Arquivo da obra indisponível
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | E.1.1. O sistema não consegue carregar o arquivo digitalizado da obra |
| | E.1.2. O sistema exibe mensagem de erro e encerra o caso de uso sem abrir a leitura |
 
---

### 6.2 [André Bispo] — UC04 Resumir livros com IA
 
| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC04 |
| **Nome** | Resumir livros com IA |
| **Atores** | Leitor |
| **Sumário** | Permite que o Leitor gere, por meio de inteligência artificial, um resumo do conteúdo de uma obra do acervo, facilitando a compreensão geral antes ou durante a leitura. |
| **Pré-condição** | A obra deve estar disponível no acervo digital |
| **Pós-condição** | O resumo é gerado e fica disponível para consulta pelo Leitor |
| **Pontos de Inclusão** | Consultar obras |
| **Pontos de Extensão** | Gerar questionários com IA |
 
#### Fluxo Principal
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O Leitor seleciona a opção "Resumir com IA" | |
| | 2. O sistema aciona o caso de uso Consultar obras |
| 3. O Leitor seleciona a obra desejada e a abrangência do resumo | |
| | 4. O sistema valida as opções informadas |
| | 5. O sistema envia o conteúdo da obra ao serviço de inteligência artificial |
| | 6. O sistema recebe o resumo gerado e o apresenta ao Leitor |
| | 7. O sistema salva o resumo na área do Leitor. Caso de uso é encerrado |
 
#### Fluxo Alternativo 1: O Leitor solicita um novo resumo
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 6.1.1. O Leitor seleciona a opção de gerar o resumo novamente | |
| | 6.1.2. O sistema descarta o resumo atual e volta ao passo 5 do fluxo principal |
 
#### Fluxo Alternativo 2: O Leitor gera um questionário a partir do resumo
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 6.2.1. O Leitor seleciona a opção "Gerar questionários com IA" | |
| | 6.2.2. O sistema aciona o caso de uso Gerar questionários com IA |
| | 6.2.3. Ao término, o sistema volta ao passo 7 do fluxo principal |
 
#### Fluxo de Exceção 1: Falha no serviço de inteligência artificial
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | E.1.1. O sistema não obtém resposta do serviço de inteligência artificial |
| | E.1.2. O sistema exibe mensagem de erro e encerra o caso de uso sem gerar o resumo |
 
---
 
### 6.3 [Hector Chust] — UC07 Realizar inclusão de obras
 
| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC07 |
| **Nome** | Realizar inclusão de obras |
| **Atores** | Bibliotecário |
| **Sumário** | Permite que o Bibliotecário digitalize e cadastre uma nova obra no acervo, enviando o arquivo e preenchendo os dados de catalogação. |
| **Pré-condição** | O Bibliotecário deve possuir o arquivo digitalizado da obra |
| **Pós-condição** | A obra é incluída no acervo e passa a estar disponível para consulta e leitura |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | - |
 
#### Fluxo Principal
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O Bibliotecário seleciona a opção "Incluir obra" | |
| | 2. O sistema exibe o formulário de catalogação e o campo de envio de arquivo |
| 3. O Bibliotecário informa título, autor, ano e categoria, e envia o arquivo digitalizado | |
| | 4. O sistema valida os dados obrigatórios e o formato do arquivo |
| | 5. O sistema verifica que a obra ainda não consta no acervo |
| | 6. O sistema armazena o arquivo e registra a obra no acervo |
| | 7. O sistema exibe mensagem de confirmação. Caso de uso é encerrado |
 
#### Fluxo Alternativo 1: Dados obrigatórios não informados
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | 4.1.1. O sistema identifica que algum dado obrigatório não foi preenchido |
| | 4.1.2. O sistema destaca os campos pendentes e solicita o preenchimento |
| 4.1.3. O Bibliotecário completa os dados e confirma novamente | |
| | 4.1.4. O sistema volta ao passo 4 do fluxo principal |
 
#### Fluxo Alternativo 2: Obra já cadastrada no acervo
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | 5.1.1. O sistema identifica obra já cadastrada com o mesmo título e autor |
| | 5.1.2. O sistema informa a duplicidade e oferece a opção de atualizar a obra existente |
| 5.1.3. O Bibliotecário cancela a inclusão | |
| | 5.1.4. O sistema encerra o caso de uso sem registrar a obra |
 
#### Fluxo de Exceção 1: Falha no armazenamento do arquivo
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | E.1.1. O sistema não consegue armazenar o arquivo digitalizado |
| | E.1.2. O sistema exibe mensagem de erro e encerra o caso de uso sem registrar a obra |
 
---
 
### 6.4 [Mariana Fidelis] — UC09 Remover obra
 
| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC09 |
| **Nome** | Remover obra |
| **Atores** | Bibliotecário |
| **Sumário** | Permite que o Bibliotecário localize uma obra no acervo e a remova definitivamente, tornando-a indisponível para os Leitores. |
| **Pré-condição** | A obra deve existir no acervo digital |
| **Pós-condição** | A obra é removida do acervo e deixa de aparecer nas consultas |
| **Pontos de Inclusão** | Consultar obras |
| **Pontos de Extensão** | - |
 
#### Fluxo Principal
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O Bibliotecário seleciona a opção "Remover obra" | |
| | 2. O sistema aciona o caso de uso Consultar obras |
| 3. O Bibliotecário seleciona a obra que deseja remover | |
| | 4. O sistema exibe os dados da obra e solicita a confirmação da remoção |
| 5. O Bibliotecário confirma a remoção | |
| | 6. O sistema verifica se a obra possui vínculos ativos com Leitores |
| | 7. O sistema remove a obra do acervo e exclui o arquivo digitalizado |
| | 8. O sistema exibe mensagem de confirmação. Caso de uso é encerrado |
 
#### Fluxo Alternativo 1: O Bibliotecário cancela a remoção
 
| Ações do Ator | Ações do Sistema |
|---|---|
| 5.1.1. O Bibliotecário seleciona a opção de cancelar | |
| | 5.1.2. O sistema encerra o caso de uso mantendo a obra no acervo |
 
#### Fluxo Alternativo 2: A obra está salva na estante de Leitores
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | 6.1.1. O sistema identifica que a obra está salva na estante de um ou mais Leitores |
| | 6.1.2. O sistema alerta o Bibliotecário sobre o impacto da remoção e solicita nova confirmação |
| 6.1.3. O Bibliotecário confirma a remoção | |
| | 6.1.4. O sistema volta ao passo 7 do fluxo principal |
 
#### Fluxo de Exceção 1: Falha ao remover a obra
 
| Ações do Ator | Ações do Sistema |
|---|---|
| | E.1.1. O sistema não consegue remover o registro ou excluir o arquivo por falha de conexão ou de banco de dados |
| | E.1.2. O sistema exibe mensagem de erro e encerra o caso de uso mantendo a obra no acervo |

---
## 7. Código-fonte do diagrama (PlantUML)

```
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
```
