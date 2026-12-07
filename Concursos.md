# Concursos

A página `/concursos/` responde "quais concursos estão abertos?" com dados atualizados, sem que ninguém precise atualizar o site à mão.

## O fluxo, em ordem

1. **O usuário escolhe a UF.** Os chips mostram Nacional + 27 UFs. A UF inicial é o Pará (`pa`), salvo se a URL trouxer `?uf=` — nesse caso, vale a UF da URL, se for válida.
2. **O navegador pede à API.** `GET /api/concursos/:uf` (`src/pages/api/concursos/[uf].ts`). UF inválida devolve 400.
3. **A API busca a origem.** `fetchConcursos` (`src/lib/concursos.ts`) baixa a página correspondente em `concursosnobrasil.com` (`/concursos/` para Nacional, `/concursos/:uf` para os estados) e extrai as linhas da tabela: órgão, título e vagas.
4. **O resultado volta com cache.** A resposta traz `Cache-Control: public, s-maxage=3600, stale-while-revalidate=86400`, e o servidor ainda guarda o resultado em memória por 1 hora (`CACHE_TTL_MS`). Na prática: a origem é consultada no máximo uma vez por hora por UF.
5. **A página renderiza e permite refinar.** Busca por órgão (filtra órgão e título, no navegador, sem nova chamada) e ordenação por ordem da fonte, mais vagas ou órgão (A–Z). O contador mostra "X de Y" quando há filtro ativo.

## O que a página mostra

- **Resumo:** total de concursos, soma de vagas (com `+` quando algum edital traz "Várias vagas" em vez de número) e data/hora da atualização.
- **Lista:** órgão, título do edital, número de vagas e link para a fonte, em nova aba.
- **Estados:** carregamento (esqueleto), lista vazia ("Nenhum concurso aberto encontrado no momento") e erro com botão "Tentar novamente".

## Limites honestos

- **Os dados são da fonte, não do site.** Se `concursosnobrasil.com` mudar o HTML da tabela, o scraping (`ROW_RE` e os seletores em `src/lib/concursos.ts`) pode parar de extrair linhas — a página passa a mostrar erro ou lista vazia. Nesse caso, o conserto é ali, não na página.
- **"Atualizado em" é a hora da consulta**, não a data do edital. Um concurso pode ter fechado entre a consulta e a leitura: o link da fonte é a verdade final.
- **A soma de vagas é aproximada** quando há editais com "Várias vagas" (somados como `+`, sem número exato).
- **A origem é consultada com um User-Agent de navegador** e timeout de 20 s; se ela negar ou demorar, a API devolve 502.
