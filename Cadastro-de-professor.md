### Nome
Cadastro de professor

### Descrição
Efetuar cadastro de professor no sistema

### Atores
1. Secretaria

### Pré-condições
2. Ter executado CDU [Cadastro de disciplina](https://github.com/gustavoolden/olden/wiki/Cadastro-de-disciplina)

### Fluxo principal
1. Usuário acessa o link "Cadastro de professor"
2. Sistema mostra consulta de professor já cadastradas (Nome,Telefone,Endereço,Disciplina)
3. Usuário clica no botão cadastrar
4. Sistema abre a tela de cadastro (conforme protótipo em anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistemas validar as regras de negócio (RN1)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos alternativos
**Alternativa ao passo 7**
1. Usuário não cadastrou uma disciplina para o professor
2. Sistema valida RN1
3. Sistema exibe mensagem "Escolha uma disciplina para o professor"

### Estrutura de dados
**PROFESSOR**
1. NOME
2. TELEFONE
3. ENDEREÇO
4. [DISCIPLINA](https://github.com/gustavoolden/olden/wiki/Cadastro-de-disciplina)

### Regra de negócio
1. RN1 - Validar disciplina {não deixar em branco}