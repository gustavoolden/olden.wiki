### Nome
Enturmar aluno

### Descrição
Distribuir alunos nas turmas

### Atores
1. Secretaria

### Pré-condições
1. Ter executado CDU [Cadastro de turmas](https://github.com/gustavoolden/olden/wiki/Cadastro-de-turmas)
1. Ter executado CDU [Cadastro de aluno](https://github.com/gustavoolden/olden/wiki/Cadastro-de-aluno)

### Fluxo principal
1. Usuário acessa o link "Enturmar alunos"
2. Sistema mostra consulta de turmas já enturmadas (Nome,Curso,Ano)
3. Usuário clica no botão cadastrar
4. Sistema abre a tela de cadastro
5. Usuário seleciona a turma e os alunos que pertencerão à turma
6. Usuário clica no botão "Salvar"
7. Sistemas validar as regras de negócio (RN1, RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos alternativos
**Alternativa ao passo 7**
1. Usuário seleciona alunos acima do limite
2. Sistema valida RN1
3. Sistema exibe mensagem "Turma com número máximo de alunos"

**Alternativa ao passo 7**
1. Usuário seleciona alunos já enturmados
2. Sistema valida RN2
3. Sistema exibe mensagem "Esse(s) {nome dos alunos} já estão enturmados"

### Regra de negócio
1. RN1 - Validar limite de alunos {tamanho máximo de alunos}
1. RN2 - Validar alunos já enturmados {não permitir um aluno em duas turmas ao mesmo tempo}