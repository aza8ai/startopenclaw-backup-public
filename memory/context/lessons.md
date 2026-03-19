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
Tokens, senhas e credenciais devem ser acessados exclusivamente via 1Password neste ambiente. Novos segredos serão cadastrados manualmente pelo CEO no 1Password; a Vitória deve apenas consultar e usar pelo fluxo seguro já definido, sem improvisar rotas alternativas.

### Antes de presumir falha no 1Password, conferir o fluxo já validado (19/03/2026)
Se o acesso via 1Password já tiver sido validado neste host, isso deve ser tratado como caminho padrão. Antes de concluir que há bloqueio, ausência de segredo ou necessidade de nova abordagem, conferir a memória e reutilizar primeiro o fluxo seguro já comprovado.

[Workarounds temporários, bugs específicos e configs que podem mudar]
