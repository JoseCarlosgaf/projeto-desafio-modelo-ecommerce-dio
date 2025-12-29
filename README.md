# projeto-desafio-modelo-ecommerce-dio
Objetivo: Refine o modelo apresentado acrescentando os seguintes pontos:  

- Cliente PJ e PF – Uma conta pode ser PJ ou PF, mas não pode ter as duas informações;
- Pagamento – Pode ter cadastrado mais de uma forma de pagamento;
- Entrega – Possui status e código de rastreio;

Execução:

CLIENTE PJ E CLIENTE PF:
Criado a entidade Cliente que é Superclasse das duas subclasses a seguir e representa a especialização disjunta e total do nosso modelo e gantindo apenas uma das opções, Cliente_PF ou Cliente_PJ. Cliente tem um atributo ENUM que definirá a escolha de uma das subclasses. 
Criados duas entidades Cliente_PJ e CLiente_PF que são subclasses da Entidade Superclasse Cliente e através delas que será persistido os dados a depender do input e regra de negócio.

DADOS_COBRANÇA:
Criado a entidade Dados_Cobrança que será a entidade responsável por persistir os dados de pagamento do cliente, onde um cliente pode ter muitos cadastros e separado da execução do pagamento ou transação financeira.

PAGAMENTO:
Evento com cardinalidade Um Pedido pode ter N pagamentos, como pedido no enunciado, e MetodoPagamento é o tipo de pagamento efetuado e já cadastrado em Dados_Cobrança.

ENTREGA:
Relacionado com a entidade Pedido, por ter um ciclo próprio e por isso não é atributo de Pedido, e pode ser realizado mais de uma vez para o mesmo pedido por exemplo em caso de extravio. Status da entrega "Postado”, “Em trânsito”, “Entregue”, etc..

Modelo do Banco de Dados:
<img width="848" height="1097" alt="Desafio_Ecommerce_Avaliacao" src="https://github.com/user-attachments/assets/09024cbd-eccf-4ce6-8566-610874f414be" />
