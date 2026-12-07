# Rotas e páginas

Fonte: `src/pages/` (rotas) e `src/components/` (navegação). O site é servido em `https://jeielmiranda.com.br` com o adapter da Vercel.

## Páginas públicas

| Rota | Arquivo | Conteúdo |
| --- | --- | --- |
| `/` | `src/pages/index.astro` | Hero + cartões de navegação por assunto + cruz pixel art |
| `/about/` | `src/pages/about.astro` | Biografia |
| `/projetos/` | `src/pages/projetos.astro` | Lista curada de projetos (nome, descrição, tecnologia, link) |
| `/portfolio/` | `src/pages/portfolio.astro` | Linha do tempo de formação por ano + [barra de progresso](Barra-de-progresso) + visualização de certificados em diálogo |
| `/blog/` | `src/pages/blog/index.astro` | Artigos do mais recente ao mais antigo |
| `/blog/:slug/` | `src/pages/blog/[...slug].astro` + `src/layouts/BlogPost.astro` | Artigo, com compartilhar e cartão PIX |
| `/concursos/` | `src/pages/concursos.astro` | Concursos por UF, com busca e ordenação |
| `/curriculo/` | `src/pages/curriculo.astro` | Redireciona (301) para `/portfolio/` |
| `/pix/` | `src/pages/pix.astro` | Doação via PIX |
| `/rss.xml` | `src/pages/rss.xml.js` | Feed RSS do blog |
| `/admin/` | `src/pages/admin.astro` | Painel de publicação (restrito) |

Arquivos estáticos em `public/` (imagens, fontes, certificados em PDF, `llms.txt`, `llms-full.txt`, `ai.md`, `robots.txt`) são servidos no mesmo domínio, no caminho correspondente.

## APIs

Todas com `prerender = false` (rodam no servidor, não em build).

| Rota | Arquivo | O que faz |
| --- | --- | --- |
| `GET /api/concursos/:uf` | `src/pages/api/concursos/[uf].ts` | Devolve os concursos da UF (ou `nacional`); valida a UF (400 se inválida), cache HTTP de 1 h |
| `POST /api/login` | `src/pages/api/login.ts` | Autentica e cria o cookie de sessão |
| `POST /api/logout` | `src/pages/api/logout.ts` | Encerra a sessão |
| `GET /api/session` | `src/pages/api/session.ts` | Diz quem está autenticado |
| `GET /api/posts` | `src/pages/api/posts.ts` | Lista os arquivos de posts no GitHub |
| `GET /api/posts/:slug` | `src/pages/api/posts/[slug].ts` | Lê um post |
| `POST /api/publish` | `src/pages/api/publish.ts` | Cria/atualiza um post no GitHub (exige sessão) |

Detalhes de autenticação e publicação em [Admin e publicação](Admin-e-publicacao); detalhes de concursos em [Concursos](Concursos).

## Layout e navegação

- `src/layouts/Layout.astro` — estrutura base (cabeçalho + conteúdo + rodapé) das páginas comuns.
- `src/layouts/BlogPost.astro` — estrutura dos artigos.
- `src/components/Header.astro` — menu principal e indicador da página atual.
- `src/components/Cards.astro` — cartões de assunto da home.
- `src/components/BaseHead.astro` — metadados, SEO, tema claro/escuro e dados estruturados.
