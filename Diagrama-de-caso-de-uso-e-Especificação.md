## Diagrama de caso de uso

![](https://github.com/Gustavoarrod/PackThings/blob/main/Diagrama%20de%20caso%20de%20uso.jpeg)

Disponível para melhor visualização em: <br /> https://github.com/Gustavoarrod/PackThings/blob/main/Diagrama%20de%20caso%20de%20uso.jpeg

## Especificação de caso de uso: Manutenção
### Referente a realização do serviço de manutenção pelo técnico

| Referência          |  Descrição          |
| ------------------- | ------------------- |
|Identificador	      |  BO002              |
|Nome	              |  Manutenção         |
|Ator	              |  Técnico            |
|Sumário	      | Confirma a disponibilidade para realizar o atendimento, recebe o pagamento, vai até o endereço do cliente, faz a avaliação com relatório da manutenção a ser feita e realiza o serviço|
|Complexidade	      |  Alta
|Pré-condições	      | Confirmação do agendamento pelo cliente
|Pós-condições	      | Autorização do cliente


## Histórico de Revisão
| Data                |  Versão          | Descrição           | Autores       |    
| ------------------- | ------------------- |---------------- | ---------------|
|  01/05/2022 |  1.0 | Especificação do cenário | Gustavo de Araujo Ramos Rodrigues <br /> Gabriela Lopes Francisco  <br /> Lucas Gasparetto Narcizo de Morais <br /> Heitor Ce Sun Lin <br /> Raphael Ferrari|



## Fluxo Principal
| Ações do Ator  |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1. cliente realiza login <br /> 2. cliente define serviço e data <br /> 3. cliente especifica seu pedido <br /> 4. cliente realiza pagamento | 5. plataforma confirma pagamento do cliente <br /> 6. plataforma filtra melhor técnico pro serviço <br /> 7. plataforma seleciona o técnico <br /> 8. plataforma cria pedido em andamento| 
|  9. plataforma envia pagamento para o técnico| 10. técnico realiza serviço |
| 11. cliente realiza avaliação do técnico e do serviço                   |  12. plataforma encerra pedido       |

