
# Group [Nome do Grupo de Rotas]

Consultar Valor do Veículo [localhost:8080/consultas/api/fipe/marcas/59/modelos/5940/anos/2014-3?tipoVeiculo=CARROS]

## [Nome da Rota] [http://localhost:8080/consultas/api]

Breve descrição da requisição.

### [Nome da Rota] [MÉTODO HTTP]
Consultar Valor do Veículo [GET]

:::

## Descrições dos campos

Nome          | Requisição |   Tipo  |  Tamanho  |  Ocorrência  |  Observação

[nome\_campo] |   [E/S]    |  [Tipo] | [Tamanho] | [Ocorrência] | [Observação]
[nome\_campo] |   [E/S]    |  [Tipo] | [Tamanho] | [Ocorrência] | [Observação]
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