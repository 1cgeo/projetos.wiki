# Introdução

O site de projetos permite uma visualização do andamento dos projetos de forma espacial.

# Configuração


## Exemplo de configuração

### Símbolo da OM

#### 1) Substitua a o arquivo "projetos/images/om.png" por uma imagem no formato ".png" e resolução "2921x4165":

![](images/om.png)


### GeoJSON dos projetos

#### 1) Na pasta "projetos/data/" crie um GeoJSON para cada projeto. 

> ***⚠ ATENÇÃO: Os nomes de cada GeoJSON deve começar com letra, ser único, ser minúsculo, não conter acentuação e para separa palavras use apenas "-".***  

![](images/data.png)

#### 2) Cada GeoJSON deve está no "EPSG:4326" e possuir os seguintes campos:
* "id": uma chave primária.
* "situacao": esse será preenchido com o valor da legenda. 
* "identificador": esse campo deve conter o nome da unidade de trabalho.
> ***⚠ ATENÇÃO: O campo "situacao" deve apenas assumir os seguinte valores: 'Previsto', 'Digitalização', 'Disseminação', 'Reambulação', 'Validação', 'Edição', 'Vetorização', 'Avaliação', 'Generalização', 'Fototriangulação', 'Restituição', 'Processamento Digital de Imagens', 'Medição de pontos de controle', 'Geração de ortoimagem', 'Geração de MDE e Levantamento topográfico'.***
    

