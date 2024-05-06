# **Projeto Aquila**



<div style="width: 30%; height: 30%">

![Aquila](aquila.jpg)

</div>


Projeto destinado para conseguir salvar coordenadas geográficas e recuperar as mesmas.

A principio teremos um crud com todas as operações básicas para salvar o json abaixo:
```
{
   "sensorName":"Bug factory DBL",
   "coordinates":[
      42.012,
      32.00
   ]
}
```


Este json representa as posições geográficas relativas de um sensor, carro, algo que coletou a
coordenada geografica e enviou ao servidor para ser armazenada e processada.


Vamos usar algum banco de dados que tenha suporte a coordenadas geograficas, não vou definir o banco
faz parte do aprendizado descobrir qual ferramenta se encaixa na demanda.

##  Apis:

Todas as chamadas do backend deverão respeitar a nomeclatura de rest apis descritas no link abaixo:
https://medium.com/@nadinCodeHat/rest-api-naming-conventions-and-best-practices-1c4e781eb6a5
https://pratapsharma.io/api-naming-convention

A linguagem deve ficar a cargo da pessoa que irá desenvolver, lembrando que é bom pegar
linguagens que tenham suporte ou driver de conexão com o mongodb.

## Documentação
Fazer a documentação das apis utilizando o padrão OpenApi, tem suporte para várias linguagens, e um json que vc pode gerar na mão.

## Git e GitHub


Vamos fazer o uso de git e github para armazenar e versionar o projeto e iremos seguir o seguinte githubflow

* Branchs Release
* Branchs de Feature
* * feature-1
* * feature-2
* * feature-3
* * feature-4
* Dev
* Staging
* Master

O fluxo de criação/submissão de code review será feito via diagrama abaixo


Stg -> release
Release -> feature
feature -> pr -> release
release -> cria uma branch temporaria -> dev (não precisa de code review)
Sprint -> release -> stg (code review) -> Mostramos para o pessoal
STG -> PRD



## Github Actions

Fiz merge na develop eu tenho que rodar os testes unitários.
Abri pull request -> rodar os testes unitários.
Rodar testes quando o pr for aprovado.
Vamos colocar o github actions para rodar os testes unitários para a nossa aplicação
Isso devera ser configurado para cada aplicação, dependendo da linguagem.


## Front end
Front irá ter uma tela de busca simples, aceitando data inicio e data fim 
e o nome do sensor descrito no (json)- hiperlink
Front irá comunicar com o back atravez de http.
Linguagem do front end fica a cargo do dev (a);

### Lib de gráfico:
Como no final iremos mostrar um gráfico de heatmap conforme abaixo, sugiro usar uma lib
parecida com [D3js](https://d3js.org/)

![img.png](img.png)

TODO

Fazer deploy na nuvem do backend

Fazer deploy na nuvem do front end

## Recursos

[Recursos](./resources.md)