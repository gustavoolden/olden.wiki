### Nome
Digitar notas das avaliações

### Descrição
Digitar notas das avaliações dos alunos

### Atores
1. Professor

### Fluxo principal
1. Usuário acessa o link "Adicionar nota"
2. Sistema mostra consulta de turmas que o usuário é professor (Nome,Curso,Ano,Disciplina)
3. Usuário seleciona a turma e clica no botão nota de avaliação
4. Sistema abre a tela com os alunos da turma e um campo de texto do lado de cada aluno
5. Usuário preenche as notas nos campos
6. Usuário clica no botão "Salvar"
7. Sistemas validar as regras de negócio (RN1)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos alternativos
**Alternativa ao passo 7**
1. Usuário não preenche o alguma nota
2. Sistema valida RN1
3. Sistema exibe mensagem "Você esqueceu de dar nota para o(s) alunos {nomes dos alunos}"

### Estrutura de dados
**AVALIAÇÃO**
1. [ALUNO](https://github.com/gustavoolden/olden/wiki/Cadastro-de-aluno)
2. NOTA

### Regra de negócio
1. RN1 - Validar se todos campos foram preenchidos {não permitir campo em branco}