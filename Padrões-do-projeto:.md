## ### Nomenclatura
1. Toda class client deverá ter em sua nomenclatura **Client** no final do nome. 
2. Toda class constants deverá ter em sua nomenclatura **Constants** no final do nome.
3. Toda class Factory deverá ter em sua nomenclatura **Factory** no final do nome.
4. Toda class DTO deverá ter em sua nomenclatura **DTO** no final do nome (_DTO em letras maiúsculas_).
5. Todo enum deverá ter em sua nomenclatura **Enum** no final do nome.

### PascalCase para classes, enum e interfaces:
* exemplo: Health**Client**
* exemplo: Health**Constants**
* exemplo: Health**Factory**
* exemplo: Health**DTO**
* exemplo: Health**Enum**

***
As classes DTO e Factory deverão ter o mesmo nome mudando apenas a nomenclatura final que é DTO e Factory.

***
1. Toda class de teste deverá ter em sua nomenclatura **Test** no final do nome.
1. Todo class de teste do tipo contrato deverá ter em sua nomenclatura **ContratoTest** no final do nome.
### PascalCase para classes:
* exemplo: Health**Test**
* exemplo: Health**ContratoTest**

***
Nas Factories cada criação de objeto deverá começar com a palavra **build** na frente.
### camelCase para variáveis, atributos e métodos:
* exemplo: **build**HealthCheck

***
### Construtores
1. A class **BaseInicial** deverá ficar dentro do package client. Deverá ter um construtor do tipo protected e ser uma class do tipo abstract.

@NoArgsConstructor(access = AccessLevel.PROTECTED)

![image](https://github.com/fabriciamathes/poc-practice-expandtesting-api-test/assets/50772126/c52fb36b-b982-4b2f-ae12-e41a542892ad)

2. Adicionar construtor privado em todas as **factories**.

@NoArgsConstructor(access = AccessLevel.PRIVATE)

3. Adicionar construtor privado em todas as **constants**.

@NoArgsConstructor(access = AccessLevel.PRIVATE)

4. Adicionar todas as **DTO**.

@JsonInclude(JsonInclude.Include.NON_DEFAULT) // Ignorar os campos nulos e NÃO envia.

![image](https://github.com/fabriciamathes/poc-practice-expandtesting-api-test/assets/50772126/abf6cd6e-9a4f-4654-a70f-2c15072e7603)


***
## Pacotes
1. Realizar a separação do código por pasta correspondentes ao controller informada no swagger. Deverá ter ao final do nome da pasta a palavra controller estando ou não no swagger.
### Snake case para nomes de pastas
* exemplo: users**_controller **

2. Criar dentro da pasta de controller no package de DTO a pasta chamada **request**, onde ficará todos os DTOs de envio de informações.
3. Criar dentro da pasta de controller no package de DTO a pasta chamada **response**, onde ficará todos os DTOs de retorno de informações.

***
## Nomenclaturas condizentes ao Swagger
As classes **DTO** e **Factory** deverão ter o **mesmo nome** do schema do swagger tanto para **Requests** tanto para **Responses**.

Toda class de **client** deverá ter um **nome igual** ou condizente com endpoint/endpoints chamados.

Toda class de **teste** deverá ter um nome igual ou condizente com endpoint/endpoints testados.

Quando utilizada a **Factory** ela deve ser para cada **DTO** criado, ou seja **cada DTO terá sua Factory**