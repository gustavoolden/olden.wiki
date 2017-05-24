### Nome
Cadastro de responsável

### Descrição
Efetuar cadastro de responsáveis no sistema

### Atores
1. Secretaria

### Pré-condições
2. Ter executado CDU [Cadastro de disciplina](https://github.com/gustavoolden/olden/wiki/Cadastro-de-disciplina)

### Fluxo principal
1. Usuário acessa o link "Cadastro de turmas"
2. Sistema mostra consulta de turmas já cadastradas (Nome,Curso,Ano,Disciplina)
3. Usuário clica no botão cadastrar
4. Sistema abre a tela de cadastro (conforme protótipo em anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistemas validar as regras de negócio (RN1)
8. Sistema exibe mensagem "Informação salva com sucesso"

### Fluxos alternativos
**Alternativa ao passo 7**
1. Usuário não preenche o nome da turma
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da turma deve ter 5 caracteres"

### Estrutura de dados
**TURMA**
1. NOME
2. ANO
3. SALA
4. [DISCIPLINA](https://github.com/gustavoolden/olden/wiki/Cadastro-de-disciplina)

### Regra de negócio
1. RN1 - Validar nome da turma {tamanho mínimo, não permitir duplicado}