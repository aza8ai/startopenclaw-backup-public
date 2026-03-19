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

### Antes de presumir segredo ausente, auditar o caminho seguro existente (19/03/2026)
Neste host, a ausência de hardcode não significa ausência de acesso. O padrão correto pode estar no ambiente do root/serviço via 1Password Service Account. Antes de inventar nova integração, auditar o fluxo já montado.

[Workarounds temporários, bugs específicos e configs que podem mudar]
