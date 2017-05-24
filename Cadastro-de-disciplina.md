### Nome
Cadastro de disciplina

### Descrição
Efetuar cadastro de disciplinas no sistema

### Atores
1. Secretaria

### Fluxo principal
1. Usuário acessa o link "Cadastro de disciplina"
2. Sistema mostra consulta de disciplinas já cadastradas (Nome,Carga Horária)
3. Usuário clica no botão cadastrar
4. Sistema abre a tela de cadastro (conforme protótipo em anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistemas validar as regras de negócio (RN1)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos alternativos
**Alternativa ao passo 7**
1. Usuário não preenche o nome da disciplina
2. Sistema valida RN1
3. Sistema exibe mensagem "Digite o nome da disciplina"

### Estrutura de dados
**DISCIPLINA**
1. NOME
2. CARGA HORÁRIA

### Regra de negócio
1. RN1 - Validar nome da disciplina {não permitir em branco}