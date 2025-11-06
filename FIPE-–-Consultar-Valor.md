
# Group [Nome do Grupo de Rotas]

Consultar Valor do Veículo [localhost:8080/consultas/api/fipe/marcas/59/modelos/5940/anos/2014-3?tipoVeiculo=CARROS]

## [Nome da Rota] [http://localhost:8080/consultas/api]

Breve descrição da requisição.

### [Nome da Rota] [MÉTODO HTTP]
Consultar Valor do Veículo [GET]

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

Descrição dos erros específicos da rota, se houver, e como eles se relacionam com a documentação geral de erros do projeto.
:::

  + Parameters

      + Headers
        [Nome do Header]: [Valor do Exemplo] (required/optional, [tipo]) - [Descrição do Header]
        ...
      + Path
          + [nome\_parametro\_path]: `[exemplo_valor]` (required/optional, [tipo]) - [Descrição do Parâmetro]
            ...
      + Query
          + [nome\_parametro\_query]: `[exemplo_valor]` (required/optional, [tipo]) - [Descrição do Parâmetro]
            ...

  + Request (application/json)

<!-- end list -->

```json
{
  "campo1": "valor1",
  "campo2": [
    {
      "sub_campo": "valor"
    }
  ]
}
```

  + Response 200 (application/json)

<!-- end list -->

```json
{
  "campo_sucesso": "valor_sucesso",
  "lista_resultados": []
}
```

  + Response 400 (application/json)

<!-- end list -->

```json
{
  "erros": [
    {
      "codigo": "[codigo_erro]",
      "mensagem": "Mensagem de erro detalhada."
    }
  ]
}
```

  + Response 500 (application/json)

<!-- end list -->

```json
{
  "erros": [
    {
      "mensagem": "Ocorreu um erro interno no servidor."
    }
  ]
}
```