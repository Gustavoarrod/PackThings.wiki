## Fluxo de Classes

![](https://github.com/Gustavoarrod/PackThings/blob/main/ClassDiagram1.jpg)

Disponível para melhor visualização em: <br /> https://github.com/Gustavoarrod/PackThings/blob/main/ClassDiagram1.jpg

## Dicionário do Fluxo de Classes

### Cliente:

* Atributos: nomeCliente, CPF, Telefone e Endereço
* Funções: realizaPagamento() e realizaSolicitação()

### Pedido:

* Atributos: CódigoDoPedido
* Funções: CriarPedido()

### Pagamento:

* Atributos: DataDoPagamento e ValorDoPagamento
* Funções: CriarPagamento()

### Técnico:

* Atributos: nomeTécnico, CPF, códigoTécnico, Telefone
* Funções: RecebeSolicitação(), ConfirmaDados() e RealizaManutenção()

### Aplicativo:

* Atributos: Nome, CNPJ e Telefone
* Funções: RecebeSolicitação() e EnviaSolicitação()



### Avaliação:

* Atributos: Nota, nomeTécnico, códigoTécnico, nomeCliente e CódigoCliente
* Funções: CriarAvaliação
