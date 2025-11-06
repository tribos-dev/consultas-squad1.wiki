
# Group [Consultas Tabela FIPE]

## [Consultar Valor do Veículo] [localhost:8080/consultas/api/fipe/marcas/59/modelos/5940/anos/2014-3?tipoVeiculo=CARROS]

Esta rota permite consultar o valor de mercado de um veículo específico (carro, moto ou caminhão) com base no seu tipo, marca, modelo e ano-modelo, utilizando os dados da Tabela FIPE.

### [Consultar Valor do Veículo] [GET]

:::

## Descrições dos campos

| Nome | Requisição | Tipo | Tamanho | Ocorrência | Observação |

| tipoVeiculo] | E | String | N/A | 1 | [Parâmetro de path. Valores aceitos: `CARROS`, `MOTOS`, `CAMINHOES`]

| [idMarca] | E | String | N/A | 1 | [Parâmetro de path. Código da marca do veículo]

| [idModelo] | E | String | N/A | 1 | [Parâmetro de path. Código do modelo do veículo]

| [idAno] | E | String | N/A | 1 | [Parâmetro de path. Código do ano-modelo no formato `YYYY-M` (ex: `2021-1`)]

| [TipoVeiculo] | S | Integer | N/A | 1 | [Código numérico que representa o tipo de veículo]

| [Valor] | S | String | N/A | 1 | [Valor de mercado do veículo, formatado em Reais (ex: "R$ 48.378,00")]

| [Marca] | S | String | N/A | 1 | [Nome da fabricante do veículo (ex: "VW - VolksWagen")]

| [Modelo] | S | String | N/A | 1 | [Nome do modelo do veículo (ex: "Gol City (Trend) 1.0 T.Flex 8V 4p")]

| [AnoModelo] | S | Integer | N/A | 1 | [Ano de fabricação do modelo consultado]

| [Combustivel] | S | String | N/A | 1 | [Tipo de combustível do veículo (ex: "Gasolina")]

| [CodigoFipe] | S | String | N/A | 1 | [Código FIPE único para o veículo consultado]

| [MesReferencia] | S | String | N/A | 1 | [Mês de referência da cotação do valor (ex: "novembro de 2025")]

| [SiglaCombustivel]| S | String | N/A | 1 | [Sigla que representa o tipo de combustível (ex: "G")]
...
:::

:::

## Códigos de retorno 400

{"message": "O tipo de veículo informado é inválido. Valores aceitos: CARROS, MOTOS, CAMINHOES.", "description": "fipe.tipo.veiculo.invalido"} -  O valor fornecido no parâmetro de path `tipoVeiculo` deve ser um dos valores aceitos 
:::

  + Parameters

      + Headers [Authorization]: [Basic YWRtaW46YWRtaW4xMjM=] (required, [string]) - [Autenticação básica com credenciais admin:admin123
        ...
      + Path        
          + `idMarca`: `59` (required, String) - Código identificador da marca, obtido previamente em uma consulta de marcas.
          + `idModelo`: `5940` (required, String) - Código identificador do modelo, obtido previamente em uma consulta de modelos.
          + `idAno`: `2015-1` (required, String) - Código identificador do ano-modelo do veículo.            ...
      + Query
            + `tipoVeiculo`: `CARROS` (required, String) - Tipo do veículo a ser consultado. Valores aceitos: `CARROS`, `MOTOS`, `CAMINHOES`.
            ...

  
  + Request (application/json)


```

Esta requisição é do tipo GET e não possui corpo (body).
```

  + Response 200 (application/json)

<!-- end list -->

```json
{
    "TipoVeiculo": 1,
    "Valor": "R$ 48.378,00",
    "Marca": "VW - VolksWagen",
    "Modelo": "Gol City (Trend) 1.0 T.Flex 8V 4p",
    "AnoModelo": 2015,
    "Combustivel": "Gasolina",
    "CodigoFipe": "005222-2",
    "MesReferencia": "novembro de 2025",
    "SiglaCombustivel": "G"
}
```

  + Response 400 (application/json)

<!-- end list -->

```json
{
    "message": "O tipo de veículo informado é inválido. Valores aceitos: CARROS, MOTOS, CAMINHOES.",
    "description": "fipe.tipo.veiculo.invalido"
}
```

  + Response 404 (application/json)

<!-- end list -->

```json
{
    "message": "Nenhum dado encontrado para os critérios informados.",
    "description": "fipe.dados.nao.encontrados"
}

```

  + Response 500 (application/json)

<!-- end list -->

```json
{
  "erros": [
    {
      "codigo": "FIPE_002",
      "mensagem": "Erro na comunicação com a API FIPE externa"
    }
  ]
}
```

  + Response 503 (application/json)

<!-- end list -->

```json
{
    "message": "Serviço externo indisponível ou tempo de resposta esgotado.",
    "description": "connect timed out"
}
```