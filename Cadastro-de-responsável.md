### Nome
Cadastro de responsável

### Descrição
Efetuar cadastro de responsáveis no sistema

### Atores
1. Secretaria

### Pré-condições
2. Ter executado CDU [Cadastro de turmas](https://github.com/gustavoolden/olden/wiki/Cadastro-de-turmas)

### Fluxo principal
1. Usuário acessa o link "Cadastro de responsável"
2. Sistema mostra consulta de responsável já cadastradas (Nome,Telefone,Endereço,Turmas)
3. Usuário clica no botão cadastrar
4. Sistema abre a tela de cadastro (conforme protótipo em anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistemas validar as regras de negócio (RN1)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos alternativos
**Alternativa ao passo 7**
1. Usuário não selecionou as turmas
2. Sistema valida RN1
3. Sistema exibe mensagem "Selecione as turmas"

### Estrutura de dados
**TURMA**
1. NOME
2. TELEFONE
3. ENDEREÇO
4. [TURMAS](https://github.com/gustavoolden/olden/wiki/Cadastro-de-turmas)

### Regra de negócio
1. RN1 - Validar a escolha das turmas {não deixar em branco}