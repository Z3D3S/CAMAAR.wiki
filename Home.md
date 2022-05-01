# CAMAAR Grupo 6

Sistema para avaliação de atividades acadêmicas remotas do CIC

Grupo responsável por implementar um sistema de cadastro de usuários no sistema do SIGAA

## Objetivos do projeto:

* Registrar novos usuários no sistema quando eles existirem no banco de membros da instituição

## Kanban

### Roles:

#### Scrum Master
* Lucas de Sena - 13/0121894

#### Project Manager
* Gabriel Rodrigues Pacheco - 17/0058280

#### Project Owner
* Professor Marcus Vinicius Lamar

#### Developers

* Gabriel Rodrigues Pacheco - 17/0058280
* Lucas de Sena - 13/0121894
* Rodrigo Silva - Zedes 18/0139380
* Luca Delpino Barbabella - 18/0125559
* João Victor Alves - 18/0033760

### Issues:

* **Alterações para concluir botão na página de registro**
  > Foi necessário mudarmos o arquivo LoginCard.vue para concluirmos um botão na página com o intuito de registrar o usuário
  >
  > Responsável: Gabriel  
  > Revisor: João

* **Criar página de Cadastro**
  > Criamos o arquivo CadastrarPage.vue com o intuito de fornecer um formulário ao usuário para que possamos registrar o usuário a partir das informações fornecidas
  >
  > Responsável: Rodrigo  
  > Revisor: Luca

* **Incluir novas rotas do front-end**
  > Modificamos o arquivo routes.js para incluir as rotas das páginas do front end
  >
  > Responsável: Rodrigo  
  > Revisor: Lucas

* **Comunicação do front-end com o back-end para registro**
  > Criamos o arquivo user_controller.rb para fazer o cadastro do usuário no banco de dados quando o front end faz a requisição
  >
  > Responsável: Gabriel  
  > Revisor: Rodrigo

* **Adição de novas rotas no back-end**
  > Modificamos o arquivo routes.rb para adicionar as novas rotas que utilizamos no back end
  >
  > Responsável: Rodrigo  
  > Revisor: Luca


## Testes

### ABC Score
Usando a gema RubyCritic (https://github.com/whitesmith/rubycritic) obtivemos o seguinte resultado:

app/controllers/users_controller.rb: 6.7 complexity/method


### RSpec
Já ao executar a gema SimpleCov (https://github.com/colszowka/simplecov) foi relatado o seguinte cenário:
Cobertura de 100% para os seguintes arquivos app/controllers/application_controller.rb, app/controllers/users_controller.rb, app/models/application_record.rb, app/models/jwt_denylist.rb, app/models/member.rb e app/models/user.rb

### Happy Path e Sad Path nas features do Cucumber/Rspec

Funcionalidade: Cadastrar alunos do sistema
  Eu como Administrador
  Quero cadastrar alunos do CIC
  A fim de que eles acessem o sistema CAMAAR

Contexto:
  Dado que eu esteja na página de registro

Cenário: Registrar com campos válidos estando o email presente no banco de dados (happy path)
  Quando eu escrever "acjpjvjp@gmail.com" no campo email
  E eu escrever "senha123" no campo senha
  E eu clicar em "Efetuar o Registro"
  Então o registro deve suceder

Cenário: Registrar com campos inválidos (sad path)
  Quando eu escrever "" no campo email
  E eu escrever "" no campo senha
  E eu clicar em "Efetuar o Registro"
  Então o registro deve falhar

Cenário:  Registrar com campos válidos não estando o email presente no banco de dados (sad path)
  Quando eu escrever "meuemail@mail.com" no campo email
  E eu escrever "batatinha123" no campo senha
  E eu clicar em "Efetuar o Registro"
  Então o registro deve falhar

Os testes unitários do front end retornaram o seguinte resultado:
```
Test Suites: 2 passed, 2 total
Tests: 11 passed, 11 total
Snapshots:   0 total
Time: 29.624 s
Ran all test suites.
Done in 37.72s.
```

## Documentação do código com RDoc
Usando a gema RDoc (https://github.com/ruby/rdoc) foi possível gerar a documentação dos métodos implementados. Tal documentação está disponível na pasta /frontend/doc
