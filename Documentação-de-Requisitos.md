## Requisitos Funcionais:

**[R1]** O sistema deve possuir um CRUD para a inserção, remoção e alteração de cadastro de pessoas que serão remetentes ou destinatários de pacotes

**[R2]** O cadastro de pessoas deverá apresentar os campos:

**[R2.1]** Campo nome, o qual pode aceitar nomes de até 60 caracteres.

**[R2.2]** Campo CPF ou CNPJ com validação do dado.

**[R2.3]** Cadastro de endereços vinculado à pessoa remetente e destinatário.

**[R2.4]** Caixa de seleção e cadastro de um até três números de telefones

**[R3]** O sistema deve possuir um CRUD para a inserção, remoção e alteração de cadastro de endereços que serão associados a pessoas.

**[R4]** O cadastro de endereços deverá apresentar os campos:

**[R4.1]** Campo CEP validado que quando preenchido deve preencher automaticamente os campos obrigatórios: logradouro, Cidade e Estado.

**[R4.2]** Campo Número do Logradouro de preenchimento obrigatório

**[R4.3]** Campo Complemento com tamanho de 30 caracteres de preenchimento opcional

**[R5]** O sistema deve possuir um CRUD para a inserção, remoção e alteração de cadastro de pacotes que serão adicionados à lista de objetos despachados.

**[R6]** O cadastro de pacotes deverá apresentar os campos:

**[R6.1]** Campo Tipo de Embalagem com os valores seguintes como escolha dentre as opções: Pacote, Envelope ou Caixa; com formatos Rolo ou Esférico.

**[R6.2]** Campo peso como um número de até cinco dígitos (gramas).

**[R6.3]** Dimensões com 4 campos com até 4 dígitos cada para inserção das informações de altura, largura, profundidade e diâmetro.

**[R7]** Objeto Postal deverá apresentar os campos:

**[R7.1]** Caixa de seleção ou cadastro de uma Pessoa como Destinatário.

**[R7.2]** Endereço destinatário selecionado - somente um

**[R7.3]** Serviço dos Correios a ser utilizado

**[R7.4]** Código do Rastreamento (gerado pelo webservice)

**[R7.5]** Descrição do objeto - opcional

**[R7.6]** Embalagem

**[R7.7]** Quantidade do objeto

**[R7.8]** Número de nota fiscal - opcional

**[R7.9]** Número de pedido - opcional

**[R7.9]** Observação - opcional

**[R8]** Pré-lista de Postagem deverá apresentar os campos:

**[R8.1]** Caixa de seleção ou cadastro de uma Pessoa como Remetente.

**[R8.2]** Endereço do remetente selecionado - somente um.

**[R8.3]** Cartão de Postagem - previamente cadastrado

**[R8.4]** Objetos Postais - um ou mais

**[R8.5]** Status - aberto ou fechada (situação para envio aos Correios)

**[R8.6]** Data de criação

**[R8.7]** Quantidade de objetos postais

**[R9]** O sistema deve gerar uma lista de pacotes cadastrados para envio ao fechamento da pré-lista de postagem.

**[R10]** O sistema deve possuir uma tela de busca de pacotes despachados dado um número de rastreio que deve se comunicar com os correios para obter a informação.


## Requisitos não-funcionais:

**[R1]** Deve estar disponível para utilização ao menos 16 horas por dia

**[R2]** Deve possuir comunicação em tempo real com o sistema dos Correios para envio de postagens e consultas de rastreamento e CEP

**[R3]** Deve armazenar dados históricos de postagens para consultas eventuais

**[R4]** Deve realizar as comunicações com os Correios em menos de 30 segundos

**[R5]** Deve possuir controle de acesso e segurança para os usuários