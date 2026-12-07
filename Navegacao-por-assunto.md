# Navegação por assunto

Navegar "por assunto" aqui significa: **o usuário primeiro escolhe sobre o que quer saber, e só depois escolhe o item.** A navegação nunca pede que ele saiba o nome exato de um post, certificado ou concurso antes de começar.

## Os assuntos

São seis, fixos, e aparecem iguais na home e no cabeçalho:

| Assunto | Onde leva | Critério de recorte dentro dele |
| --- | --- | --- |
| Sobre | `/about/` | — (página única) |
| Projetos | `/projetos/` | — (lista curada, ordem fixa) |
| Formação | `/portfolio/` | Ano |
| Blog | `/blog/` | Data de publicação |
| Concursos | `/concursos/` | UF (estado ou Nacional) |
| Contato | `mailto:` | — (abre o e-mail) |

## Os dois níveis de navegação

### Nível 1 — Cartões na home e menu no cabeçalho

- **Home (`/`):** `src/components/Cards.astro` mostra os assuntos como cartões com ícone, título e uma frase ("Minha trajetória e valores", "Artigos e aprendizados", ...). É a porta de entrada para quem chega sem saber o que procura.
- **Cabeçalho:** `src/components/Header.astro` repete os mesmos assuntos como menu, em todas as páginas, com o item atual destacado (`active`, decidido pela URL). É a navegação para quem já está dentro do site e quer trocar de assunto sem voltar à home.

Os dois níveis dizem a mesma coisa com formatos diferentes: cartão para descobrir, menu para se deslocar. Se um assunto existisse só em um deles, o usuário teria que aprender dois mapas — por isso a lista é a mesma.

### Nível 2 — O recorte de cada assunto

Depois de escolher o assunto, o usuário faz **uma** escolha de recorte. O critério muda por assunto porque o conteúdo muda:

**Formação — por ano.** A pergunta natural é "o que ele estudou em 2024?", não "qual é o nome do certificado?". Os botões de ano filtram os grupos no navegador (`data-year-filter` / `data-year-group`) e a [barra de progresso](Barra-de-progresso) é recalculada para a lista filtrada.

**Concursos — por UF.** A pergunta natural é "tem concurso aberto no Pará?". Os chips de UF trocam o conjunto inteiro de resultados (nova chamada a `/api/concursos/:uf`) e guardam a escolha na URL (`?uf=pa`), então o link pode ser compartilhado. Dentro da UF, há ainda busca por órgão e ordenação (ordem da fonte, mais vagas, órgão A–Z) — mas isso é refinamento, não um segundo assunto. Ver [Concursos](Concursos).

**Blog — por data.** A lista é cronológica, do mais recente ao mais antigo. Não há recorte por assunto dentro do blog.

**Projetos — sem recorte.** A lista é curada e fixa; cada projeto tem nome, descrição, tecnologia e link para o GitHub.

## O que não existe (de propósito, por enquanto)

- **Tags ou categorias no blog.** O schema dos posts não tem esse campo. Para criar, seria preciso adicionar o campo em `src/content.config.ts`, preencher em todos os posts e criar a interface de filtro — hoje, o caminho para achar um artigo é a data ou a leitura da lista.
- **Busca global no site.** Cada área tem seu próprio filtro (ano, UF, órgão); não há uma busca que atravesse assuntos.
- **Barra de progresso no blog.** A única barra de progresso é a da linha do tempo de Formação. Ver [Barra de progresso](Barra-de-progresso).

Registrar essas ausências aqui evita dois erros: o leitor procurar um recurso que não existe, e um desenvolvedor assumir que ele existe ao mexer no código.

## Regra para criar um assunto novo

Se um sétimo assunto surgir, ele precisa entrar nos **dois** lugares (cartões da home e menu do cabeçalho), ter **um** critério de recorte claro e ter sua página listada em [Rotas e páginas](Rotas-e-paginas) — caso contrário, ele fica invisível em metade do site.
