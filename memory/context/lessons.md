# Lições Aprendidas

> Erros, padrões e aprendizados do dia a dia com a Vitória.
> 🔒 Estratégicas = permanentes | ⏳ Táticas = expiram em 30 dias

## 🔒 Estratégicas

### Construir por capítulo evita improviso (18/03/2026)
Seguir materiais do curso capítulo por capítulo, com auditoria, plano, execução e validação, reduz delírio, retrabalho e desalinhamento.

### Não confiar em memória implícita (18/03/2026)
Se algo importa, precisa ser escrito. O que não está em arquivo se perde com o tempo ou com a compactação.

## ⏳ Táticas

### Sufixos de anexos do OpenClaw são identificadores técnicos (19/03/2026)
Quando arquivos chegam como anexo, o OpenClaw pode adicionar um sufixo único ao nome (ex.: `people---uuid.md`). Esse sufixo serve para evitar conflito e sobrescrita. Na prática, para leitura humana e organização do curso, o que importa é o nome lógico do arquivo, não o identificador técnico.

### 1Password é a rota exclusiva para segredos (19/03/2026)
Tokens, senhas e credenciais devem entrar exclusivamente pelo 1Password neste ambiente. O CEO cadastra manualmente cada segredo no 1Password; a Vitória consulta esse segredo no momento do uso, executa a ação necessária e não salva cópia solta no workspace, nem cria rota paralela.

Fluxo seguro definido:
1. o CEO cria ou salva o token/senha no 1Password
2. a Vitória busca o segredo no 1Password quando precisar usar
3. a Vitória usa o segredo apenas na hora da execução
4. a Vitória não salva esse segredo em arquivo do projeto
5. a Vitória não inventa outro caminho

Exemplo GitHub:
- token fica no 1Password
- a Vitória lê o token
- usa no `git push`
- e não salva o token no projeto

### Antes de presumir falha no 1Password, conferir o fluxo já validado (19/03/2026)
Se o acesso via 1Password já tiver sido validado neste host, isso deve ser tratado como caminho padrão. Antes de concluir que há bloqueio, ausência de segredo ou necessidade de nova abordagem, conferir a memória e reutilizar primeiro o fluxo seguro já comprovado.

### Guardar ponto de retorno quando fizer uma limpeza grande (20/03/2026)
Sempre que fizer uma limpeza grande de curso/arquitetura por reset de Git, a Vitória deve registrar claramente o branch de segurança criado. Se no futuro o CEO estiver com dificuldade e quiser recuperar o que foi feito, lembrar explicitamente que existe o branch `backup-pre-course-reset` como ponto de retorno.

[Workarounds temporários, bugs específicos e configs que podem mudar]
