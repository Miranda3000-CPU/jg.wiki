# Barra de progresso

## Primeiro, o fato mais importante

**Existe uma única barra de progresso no site, e ela está só em Formação (`/portfolio/`).** Ela não mede leitura de artigo, download ou carregamento de página. Ela mostra **quanto da linha do tempo de formação já passou pela tela** enquanto o usuário rola a página.

O blog não tem barra de progresso de leitura. Se um dia ela existir, esta página deverá ser atualizada — hoje, afirmar o contrário seria inventar um recurso.

## O que o usuário vê

Em `/portfolio/`, à esquerda da lista de certificados, há uma linha vertical fina (o trilho, cinza) e, sobre ela, uma linha em gradiente azul → ciano (o progresso). Ao rolar a página para baixo, o gradiente "desce" preenchendo o trilho, do topo até o fim da linha do tempo. Ao rolar para cima, ele recua.

Ela é puramente visual: tem `aria-hidden="true"`, não é clicável e não muda o conteúdo. Quem usa leitor de tela ou prefere movimento reduzido não perde nenhuma informação.

## Como funciona, passo a passo

Todo o mecanismo vive em `src/pages/portfolio.astro`.

### 1. A estrutura: trilho + preenchimento

Dois elementos sobrepostos dentro de `.learning-timeline`:

```html
<span class="timeline-rail" aria-hidden="true"></span>
<span class="timeline-progress" id="timeline-progress" aria-hidden="true"></span>
```

- `.timeline-rail`: a linha de fundo, sempre visível, com a altura total da linha do tempo.
- `.timeline-progress`: a mesma linha, com gradiente, mas com `transform: scaleY(0)` e `transform-origin: top` — ou seja, começa com altura zero, "crescendo" de cima para baixo.

### 2. A animação é ligada à rolagem, não ao tempo

O script carrega o GSAP e o ScrollTrigger via CDN (`cdn.jsdelivr.net`, versão 3.15.1) e registra:

```js
gsap.fromTo(
	progress,
	{ scaleY: 0 },
	{
		scaleY: 1,
		ease: 'none',
		scrollTrigger: {
			trigger: '#learning-timeline',
			start: 'top 70%',
			end: 'bottom 85%',
			scrub: 0.5,
		},
	},
);
```

Lendo essa configuração como raciocínio:

1. **`trigger: '#learning-timeline'`** — o progresso é medido em relação à linha do tempo inteira, não à janela.
2. **`start: 'top 70%'`** — o preenchimento começa quando o topo da linha do tempo chega a 70% da altura da janela (ou seja, quando ela entra de fato na área de leitura).
3. **`end: 'bottom 85%'`** — termina quando o fim da linha do tempo chega a 85% da janela.
4. **`scrub: 0.5`** — o preenchimento acompanha a rolagem com um pequeno atraso de 0,5 s, em vez de pular. É isso que dá a sensação de "barra que desce junto com a página" em vez de um salto.
5. **`ease: 'none'`** — o preenchimento é linear: metade da rolagem = metade da barra. Sem aceleração, porque a barra deve representar posição, não animar por conta própria.

O mesmo carregamento do GSAP anima também a entrada de cada certificado (`autoAlpha` + deslocamento de 28 px, uma vez, quando o item entra na tela). São dois efeitos do mesmo mecanismo, mas com propósitos diferentes: a entrada destaca o item; a barra orienta o percurso.

### 3. O filtro por ano recalcula a barra

Os botões de ano escondem/mostram grupos (`group.hidden = ...`) e chamam `refreshTimeline()`, que executa `ScrollTrigger.refresh()`. Sem isso, a barra continuaria medindo a altura antiga da linha do tempo — cheia de grupos escondidos — e terminaria antes (ou depois) do conteúdo visível. A regra é: **toda vez que a lista muda de tamanho, a régua precisa ser medida de novo.**

### 4. Quando a animação não acontece — e está tudo bem

| Situação | O que acontece |
| --- | --- |
| `prefers-reduced-motion: reduce` ativo | O script nem carrega o GSAP; a barra fica em `scaleY(0)` e os certificados aparecem sem animação de entrada |
| CDN do GSAP indisponível ou bloqueado | O `catch` registra um aviso no console e o conteúdo segue acessível; a barra simplesmente não se preenche |
| JavaScript desativado | A página é renderizada no servidor; certificados, filtros (sem JS, os botões não filtram) e documentos continuam no HTML |

Em nenhum caso a barra é necessária para usar a página. Ela é orientação, não navegação.

## Para mexer nisso

- **Mudar o comportamento:** edite o `scrollTrigger` em `src/pages/portfolio.astro` (o `start`/`end` definem onde a barra começa e termina; o `scrub` define a suavidade).
- **Mudar a aparência:** edite `.timeline-rail` e `.timeline-progress` no `<style>` da mesma página.
- **Adicionar barra em outro lugar (ex.: leitura do blog):** seria um recurso novo, não uma configuração — precisaria de um elemento de progresso por página de artigo, medido pela rolagem do `<article>`, e da atualização desta wiki e do README.
