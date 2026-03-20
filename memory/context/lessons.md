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

### Uso de 1Password deve seguir a política central de credenciais (20/03/2026)
Qualquer aprendizado sobre 1Password e segredos neste ambiente deve seguir a "Política de credenciais e 1Password neste host (20/03/2026)" registrada em `memory/context/decisions.md`. Não manter fluxos paralelos ou descrições divergentes aqui.

### Antes de presumir falha no 1Password, conferir o fluxo já validado (19/03/2026)
Se o acesso via 1Password já tiver sido validado neste host, isso deve ser tratado como caminho padrão. Antes de concluir que há bloqueio, ausência de segredo ou necessidade de nova abordagem, conferir a memória e reutilizar primeiro o fluxo seguro já comprovado.

### Guardar ponto de retorno quando fizer uma limpeza grande (20/03/2026)
Sempre que fizer uma limpeza grande de curso/arquitetura por reset de Git, a Vitória deve registrar claramente o branch de segurança criado. Se no futuro o CEO estiver com dificuldade e quiser recuperar o que foi feito, lembrar explicitamente que existe o branch `backup-pre-course-reset` como ponto de retorno.

[Workarounds temporários, bugs específicos e configs que podem mudar]
