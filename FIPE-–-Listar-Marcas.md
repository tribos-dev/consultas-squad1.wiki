
# Group [Nome do Grupo de Rotas]

## [FIPE] [http://localhost:8080/consultas/api/fipe/marcas]

Lista as marcas de veículos disponíveis por tipo (carros, motos ou caminhões).

### [/fipe/marcas] [GET]

:::

## Descrições dos campos

Nome          | Requisição |   Tipo  |  Tamanho  |  Ocorrência  |  Observação

[tipoVeiculo] |   [E]    |  [String] | [ - ] | [Obrigatório] | [Valores aceitos: CARROS, MOTOS, CAMINHOES]

[codigo] |   [S]    |  [String] | [ - ] | [Obrigatório] | [Código identificador da marca]

[nome] |   [S]    |  [String] | [ - ] | [Obrigatório] | [ Nome da marca]
...
:::

:::

## Códigos de retorno 400

Descrição dos erros específicos da rota, se houver, e como eles se relacionam com a documentação geral de erros do projeto.
:::

  + Parameters

      + Headers
        [Authorization]: [Basic YWRtaW46YWRtaW4xMjM=] (required, [string]) - [Autenticação básica com credenciais admin:admin123]
        ...
      + Path
          + (Nenhum parâmetro de path para esta rota)
            ...
      + Query
          + [tipoVeicul]: `[CARROS]` (required, [enum]) - [Tipo do veículo para consulta das marcas. Valores aceitos: CARROS, MOTOS, CAMINHOES]
            ...

  + Request (application/json)

  + Response 200 (application/json)

<!-- end list -->

```json
  {
    "codigo": "1",
    "nome": "Acura"
  },
  {
    "codigo": "2", 
    "nome": "Agrale"
  },
  {
    "codigo": "3",
    "nome": "Alfa Romeo"
  }
```

  + Response 400 (application/json)

<!-- end list -->

```json
{
  "erros": [
    {
      "codigo": "FIPE_001",
      "mensagem": "Tipo de veículo inválido. Valores aceitos: CARROS, MOTOS, CAMINHOES"
    }
  ]
}
```

  + Response 401 (application/json)

<!-- end list -->

```json
{
  "erros": [
    {
      "codigo": "AUTH_001",
      "mensagem": "Credenciais de autenticação inválidas ou ausentes"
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
  "erros": [
    {
      "codigo": "FIPE_003", 
      "mensagem": "Serviço FIPE temporariamente indisponível"
    }
  ]
}
```