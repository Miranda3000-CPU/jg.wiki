# Admin e publicação

O painel em `/admin/` é como os artigos chegam ao blog sem editar arquivos no computador: login, editor no navegador, publicação via GitHub.

## Quem pode entrar

Duas contas individuais, definidas por variáveis de ambiente — **nunca no repositório**:

| Variável | Uso |
| --- | --- |
| `CMS_SECRET` | Segredo aleatório forte que assina as sessões (HMAC SHA-256) |
| `CMS_USERS_JSON` | Lista JSON com `username`, `name` e `password` de cada conta |
| `GITHUB_TOKEN` | Token com escrita no repositório, usado para salvar os posts |
| `GITHUB_OWNER` / `GITHUB_REPO` / `GITHUB_BRANCH` | Onde salvar (padrões: `Miranda3000-CPU` / `jg` / `master`) |

Regras aplicadas em `src/lib/auth.ts`: senha com no mínimo 12 caracteres, nome restrito a `Jeiel Miranda` ou `Giovanna Miranda`, comparação de senha em tempo constante. A sessão dura **7 dias** e vive no cookie `cms_auth` (`httpOnly`, `sameSite=lax`, `secure` em produção). A variável antiga `CMS_PASSWORD` não existe mais.

## O fluxo de publicação

1. **Login** (`POST /api/login`): usuário e senha → sessão. Erro de credencial espera 600 ms antes de responder, para não facilitar tentativa automatizada.
2. **Editor** (`/admin/`): título, slug, descrição, data, imagem e conteúdo, com botões de formatação (negrito, itálico, títulos, listas, citações) e pré-visualização.
3. **Rascunho local:** enquanto edita, o conteúdo é salvo automaticamente no `localStorage` do navegador. O rascunho **não** vai ao GitHub — se o navegador for limpo, ele se perde; ao reabrir, o painel pergunta se deseja restaurá-lo.
4. **Publicação** (`POST /api/publish`): exige sessão válida. O servidor monta o Markdown (frontmatter + conteúdo) com `src/lib/posts.ts`, define o **autor como o usuário autenticado** (não há campo de autor no formulário) e grava o arquivo em `src/content/blog/:slug.md` através da API de Conteúdo do GitHub.
5. **Deploy:** o push no repositório dispara o deploy na Vercel, que regenera o site com o novo artigo.

O slug é gerado do título (`slugify`: minúsculas, sem acentos, hífens, até 80 caracteres) e validado por `SLUG_RE`; a data, por `DATE_RE` (`AAAA-MM-DD`). Publicar um slug existente atualiza o post; um slug novo cria o arquivo.

## O que o painel não faz

- Não edita páginas que não sejam posts do blog (Sobre, Projetos, Formação, Concursos são código).
- Não apaga posts pela interface — a remoção é feita direto no repositório.
- Não publica sem sessão: sem o cookie válido, `/api/publish` devolve não autorizado.
