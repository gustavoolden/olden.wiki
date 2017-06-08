### Nome
Agendar avaliação

### Descrição
Permite que os professores agendem suas avaliações

### Atores
1. Professor

### Pré-condições
2. Ter executado CDU [Cadastro de turmas](https://github.com/gustavoolden/olden/wiki/Cadastro-de-turmas)

### Fluxo principal
1. Usuário acessa o link "Agendar avaliação"
2. Sistema abre a tela de agendamento
3. Usuário seleciona a turma, o dia e preenche o assunto da prova
4. Usuário clica no botão "Agendar"
5. Sistemas validar as regras de negócio (RN1)
6. Sistema exibe mensagem "Avaliação agendada com sucesso"

### Fluxos alternativos
**Alternativa ao passo 7**
1. Turma tem mais já tem uma prova para o mesmo dia
2. Sistema valida RN1
3. Sistema exibe mensagem "Essa turma já tem uma avaliação marcada pra esse dia"

### Estrutura de dados
**AVALIAÇÂO**
1. ASSUNTO
2. DATA
3. [DISCIPLINA](https://github.com/gustavoolden/olden/wiki/Cadastro-de-disciplina)
4. [TURMA](https://github.com/gustavoolden/olden/wiki/Cadastro-de-turmas)

### Regra de negócio
1. RN1 - Validar as provas da turma {não permite mais de uma prova no mesmo dia}