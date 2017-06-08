### Nome
Consultar agenda das avaliações

### Descrição
Permite a consulta das avaliações

### Atores
1. Aluno
2. Professor

### Pré-condições
1. Ter executado CDU [Cadastro de turmas](https://github.com/gustavoolden/olden/wiki/Cadastro-de-turmas)
2. Ter executado CDU [Cadastro de disciplina](https://github.com/gustavoolden/olden/wiki/Cadastro-de-disciplina)

### Fluxo principal
1. Usuário acessa o link "Agenda"
2. Sistema mostra um calendário com os destaque para dias que tem avaliação

### Fluxos alternativos
**Alternativa ao passo 2**
1. Usário clica no dia do calendário
2. Sistema mostra detalhes da avaliação do dia (Assunto, Disciplina)

### Estrutura de dados
**AVALIAÇÃO**
1. ASSUNTO
2. DATA
3. [TURMA](https://github.com/gustavoolden/olden/wiki/Cadastro-de-turmas)
4. [DISCIPLINA](https://github.com/gustavoolden/olden/wiki/Cadastro-de-disciplina)