# -bd_mer_der_aula02-

Dicionário de Dados

|Entidade|Atributo|Tipo|Tamanho|Descricao|
|-|-|-|-|-|
|Motorista|id|int|11|Chave primaria do Motorista|
|Motorista|Nome|varchar|40|Nome do Motorista|
|Motorista|CPF|varchar|10|documento oficial de identificacao de pessoas|
|Motorista|CNH|varchar|10|documento oficial que prova que uma pessoa pode dirigir veiculos em vias pulicas|
|Motorista|Telefone|varchar|10|Numero do aparelho para comunicacao|
|Veiculo|id|int|11|Chave primaria do Veiculo|
|Veiculo|Placa|varchar|10|Numero do veiculo|
|Veiculo|Modelo|varchar|40|Modelo do veiculo|
|Veiculo|Marca|varchar|40| Marca de quem produziu o veiculo|
|Veiculo|capacidade_kg|decimal|10|2|Valor de capacidade de carga do Veiculo|
|Rota |id|int|11|Chave primaria da Rota|
|Rota |Origem|varchar|60|local do inicio de Rota|
|Rota |Destino|varchar|60|Local destinado da Rota|
|Rota |distancia_km|decimal|10|2|Valor percorrido no percuso|
|Viagem |id|int|11|Chave primaria da Viagem|
|Viagem |id_motorista|int|11|Chave estrangeira referencia Motorista(id)|
|Viagem |id_veiculo|int|11|Chave estrangeira referencia Veiculo(id)|
|Viagem |id_rota|int|11|Chave estrangeira referencia Rota(id)|
|Viagem |Data_saida|Date|Data da viagem|
|Viagem |Status|varchar|50|Acompanhamento da viagem|
