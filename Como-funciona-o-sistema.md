# Como funciona o sistema

O `jg` é um site estático com ilhas dinâmicas: a maior parte das páginas é gerada em build (Astro), e só duas partes buscam dados em tempo de execução — Concursos e o painel Admin. Todo o resto é conteúdo fixo em arquivos do repositório.

## O raciocínio, em 4 passos

O sistema foi pensado como um funil. Cada passo responde a uma pergunta e só então abre a próxima — nunca se mostra tudo de uma vez.

### Passo 1 — Qual é o assunto?

A página inicial (`/`) e o cabeçalho, presente em todas as páginas, oferecem os mesmos assuntos:

| Assunto | Rota | Pergunta que ele responde |
| --- | --- | --- |
| Sobre | `/about/` | Quem é o Jeiel? |
| Projetos | `/projetos/` | O que ele construiu? |
| Formação | `/portfolio/` | O que ele estudou? |
| Blog | `/blog/` | O que ele escreveu? |
| Concursos | `/concursos/` | Quais concursos estão abertos? |
| Contato | `mailto:jeielmirand@bombeiros.pa.gov.br` | Como falar com ele? |

Na home, esses assuntos aparecem como cartões (`src/components/Cards.astro`); no cabeçalho, como menu (`src/components/Header.astro`), com o item da página atual marcado. O link ativo é decidido pela URL: o caminho atual é comparado com cada link, então o usuário sempre sabe onde está.

### Passo 2 — Qual é o recorte dentro do assunto?

Cada assunto tem **um único critério de recorte**, escolhido pelo que faz sentido para aquele conteúdo:

- **Formação:** o ano. 24 certificados agrupados por ano, do mais recente ao mais antigo, com botões de filtro por ano.
- **Concursos:** a UF. Um chip por estado + Nacional; a UF inicial é o Pará (`pa`), ou a que vier em `?uf=`.
- **Blog:** a data. Os posts são listados do mais recente ao mais antigo. **Não há filtro por assunto, tag ou categoria no blog** — o schema dos posts (`src/content.config.ts`) só tem título, descrição, data, imagem e autor.
- **Projetos:** nenhum recorte. É uma lista curada, em ordem fixa, definida em código.

Por que um critério só por área? Porque o segundo passo precisa ser óbvio: se o usuário já escolheu o assunto, a próxima decisão deve ter poucas opções e um significado claro (ano, estado, data). Misturar vários critérios no mesmo passo criaria dúvida em vez de orientação.

### Passo 3 — Qual é o item?

Com o recorte escolhido, o sistema mostra a lista e o usuário abre um item:

- **Formação:** o certificado abre em um diálogo, com o documento (PDF ou imagem) e o link para abrir em nova aba.
- **Concursos:** o edital abre no site da fonte, em nova aba.
- **Blog:** o artigo abre na página `/blog/:slug/`, com título, data, autor, botão de compartilhar e cartão de doação via PIX.
- **Projetos:** o repositório abre no GitHub, em nova aba.

### Passo 4 — Voltar sem se perder

Não há beco sem saída: o cabeçalho está em todas as páginas, o link ativo mostra o assunto atual, e o caminho inverso é sempre o mesmo — item → lista do assunto → home. Em Formação, a [barra de progresso](Barra-de-progresso) cumpre um papel extra aqui: ela mostra onde o usuário está dentro da linha do tempo, então voltar (ou continuar descendo) é uma decisão informada, não um chute.

## O que é estático e o que é dinâmico

| Parte | Quando o dado nasce | Onde vive |
| --- | --- | --- |
| Páginas, blog, projetos, formação | Em build (`astro build`) | Arquivos em `src/` e `public/` |
| Concursos | A cada acesso (com cache de 1 h) | Scraping de `concursosnobrasil.com` via `/api/concursos/:uf` |
| Admin / publicação | A cada publicação | API do GitHub, em `src/content/blog/` |
| Tema claro/escuro | No navegador | `localStorage` (`jg-theme`), com fallback para o tema do sistema |

Consequência prática desse desenho: se a fonte de concursos cair, só a página de Concursos mostra erro — o resto do site continua no ar, porque não depende de nenhum dado externo em tempo de execução. A única exceção parcial é a animação da barra de progresso, que carrega o GSAP via CDN; sem o CDN, a página continua completa e legível, só sem animação. Ver [Barra de progresso](Barra-de-progresso).

## Fluxo de publicação (resumo)

O editor em `/admin/` não publica direto no site: ele grava um arquivo Markdown em `src/content/blog/` através da API do GitHub, e o deploy (Vercel) regenera o site. Detalhes em [Admin e publicação](Admin-e-publicacao).
