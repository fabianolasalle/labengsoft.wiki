## Requisitos Funcionais
**[R1]** O sistema deve possuir um CRUD para a inserção remoção e alteração de cadastro de pessoas que serão remetentes ou destinatários de pacotes

**[R2]** O cadastro de pessoas deverá apresentar os campos:

**[R2.1]** Campo nome, o qual pode aceitar nomes de até 60 caracteres.

**[R2.2]** Campo CPF ou CNPJ validado de acordo com função de validação usada pela Receita Federal.

**[R2.3]** Caixa de seleção e cadastro de um ou mais endereços em listagem de endereços cadastrados.

**[R2.4]** Caixa de seleção e cadastro de um até quatro número de telefones.

**[R3]** O sistema deve possuir um CRUD para a inserção remoção e alteração de cadastro de endereços que serão associados a pessoas.

**[R4]** O cadastro de endereços deverá apresentar os campos:

**[R4.1]** Campo CEP validado que quando preenchido deve preencher automaticamente os campos obrigatórios: tipo de logradouro, logradouro, Cidade, Estado.

**[R4.2]** Campo Número do Logradouro de preenchimento obrigatório.

**[R4.3]** Campo Complemento com tamanho de 30 caracteres de preenchimento opcional.

**[R5]** O sistema deve possuir um CRUD para a inserção remoção e alteração de cadastro de pacotes que serão adicionados à lista de objetos despachados.

**[R6]** O cadastro de pacotes deverá apresentar os campos:

**[R6.1]** Campo Tipo de Embalagem com os valores seguintes como escolha em uma lista: Caixa de Encomenda Flex, Caixa de encomenda 1, Caixa de Encomenda 2, Caixa de Encomenda 3, Caixa de Encomenda 4, Caixa de Encomenda 5, Caixa de Encomenda 6, Caixa de encomenda 7, Envelope básico - RPC, Envelope Ofício Pré-Pago, Envelope Plástico - Médio, Envelope Plástico - Grande, Envelope Bolha Médio (CD), Envelope Bolha Grande (DVD), Envelope Tipo Saco I, Envelope Tipo Saco II, Envelope Ofício, Envelope Cartonado - Médio, Envelope Cartonado - Grande.

**[R6.2]** Campo peso como um número de até quatro dígitos.

**[R6.3]** Dimensões com 3 campos com até 4 dígitos cada para inserção das informações de altura, largura e profundidade.

**[R6.4]** Caixa de seleção ou cadastro de uma Pessoa como Destinatário.

**[R6.5]** Caixa de seleção ou cadastro de uma Pessoa como Remetente.

**[R6.6]** Campo de aviso de entrega que pode ou não ser marcado para caso o remetente queira receber o aviso de recebimento da encomenda pelo destinatário.

**[R6.7]** Campo Tipo de entrega com os valores seguintes como escolha em uma lista:  PAC, PAC pagamento na entrega, SEDEX, SEDEX 10, SEDEX 12, SEDEX Hoje, SEDEX Pagamento na entrega.

**[R7]** O sistema deve possuir uma tela de busca de pacotes despachados dado um número de rastreio que deve se comunicar com os correios para obter a informação.

**[R8]** O sistema deve gerar uma lista de pacotes cadastrados para envio.