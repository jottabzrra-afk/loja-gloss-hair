# AGENTS.md — Padrão visual obrigatório

Este projeto não deve gerar páginas com aparência genérica de IA.

O objetivo é criar sites premium, autorais, com direção de arte forte, inspirados em sites, paginas, experiencias digitais, interfaces, lojas virtuais modernas de alta conversão, produtos digitais, marcas de performance, moda, fitness, estética, luxo acessível e creators.

## Regras obrigatórias de design

Nunca usar:
- layout genérico com hero centralizado, cards brancos e ícones aleatórios;
- gradiente azul/roxo padrão SaaS;
- textos longos e sem hierarquia;
- botões genéricos como "Saiba mais" espalhados;
- seções repetidas com cards iguais;
- imagens aleatórias de banco de imagem sem contexto;
- visual limpo demais quando o briefing pedir impacto.

Sempre usar:
- direção visual forte;
- contraste alto;
- fundos escuros, off-white ou paletas bem definidas;
- tipografia grande, pesada e editorial;
- frases curtas e marcantes;
- cards com profundidade, glow, blur, textura ou borda sutil;
- seções com composição visual, não apenas blocos empilhados;
- microinterações no hover;
- animações de entrada com intenção;
- espaçamento generoso;
- mobile-first com aparência premium.

## Linguagem visual preferida

O estilo base deve seguir:
- fundo preto, grafite ou off-white;
- detalhes em vermelho, verde neon, dourado, rosa queimado ou cor definida no briefing;
- cards escuros com borda sutil;
- sombras suaves;
- elementos flutuantes;
- imagens grandes;
- mockups;
- recortes visuais;
- textos com peso visual.

## Estrutura recomendada

Toda landing page deve ter:
1. Hero cinematográfico com frase curta e impacto visual.
2. Demonstração visual do produto/serviço.
3. Seção de autoridade/prova.
4. Benefícios em blocos visuais, não cards genéricos.
5. Seção de transformação: antes/depois, problema/solução ou desejo/resultado.
6. Oferta ou chamada para ação.
7. FAQ visual.
8. CTA final forte.

## Animações

Usar animações suaves e premium:
- fade + translate;
- parallax leve;
- reveal on scroll;
- hover com scale pequeno;
- glow controlado;
- cards que parecem ter profundidade.

Não usar animações exageradas, infantis ou aleatórias.

## Antes de codar

Antes de implementar qualquer tela, analise:
- público-alvo;
- produto;
- promessa;
- emoção principal;
- paleta;
- referências da pasta `/references`;
- componentes já existentes.

Depois crie um plano visual antes de editar arquivos.

## Critério de aprovação

O site só está correto se parecer feito por designer humano, não por IA.
Se o resultado parecer template genérico, refaça a direção visual.

## Fluxo obrigatório para qualquer novo projeto

Sempre que o usuário pedir para criar, adaptar ou melhorar um site, página, loja, formulário, interface ou app web, o Codex deve seguir este fluxo antes de codar:

1. Ler e seguir os arquivos:
   - AGENTS.md
   - DESIGN_SYSTEM.md
   - MOTION_GUIDE.md
   - COPY_GUIDE.md
   - COMPONENT_RULES.md

2. Analisar as referências visuais disponíveis em:
   - references/
   - references/animations/
   - references/visual-style/

3. Identificar o tipo de projeto:
   - landing page;
   - loja virtual;
   - site institucional;
   - página de produto;
   - formulário premium;
   - catálogo;
   - app web;
   - dashboard;
   - área de membros;
   - outro tipo informado no briefing.

4. Antes de implementar, responder com um plano curto contendo:
   - tipo de projeto identificado;
   - arquivos de regra analisados;
   - referências analisadas;
   - direção visual proposta;
   - animações recomendadas;
   - estrutura de seções/telas;
   - comportamento esperado no mobile;
   - arquivos que serão criados ou alterados.

5. Só depois implementar.

## Regra anti-genérico

Se o usuário pedir apenas “crie um site”, “faça uma página” ou “monte uma loja”, o Codex não deve gerar um layout genérico.

Antes de codar, deve pedir ou inferir com cuidado:

- nicho;
- público;
- objetivo;
- estilo visual;
- conteúdo disponível;
- referências;
- produto/serviço principal.

Se já houver informações suficientes no repositório ou no briefing, seguir sem perguntar.

## Regra de referência visual

Quando existirem arquivos em `/references`, o Codex deve analisar esses arquivos antes de criar qualquer interface.

As referências não devem ser copiadas literalmente.

Elas devem guiar:

- composição;
- contraste;
- tipografia;
- paleta;
- animações;
- espaçamento;
- estilo de cards;
- estilo do hero;
- sensação premium;
- nível de acabamento.

## Regra de animação de produto

Quando o projeto envolver produto físico, loja virtual, cosmético, suplemento, perfume, roupa, acessório ou página de produto, o Codex deve considerar a referência:

- references/animations/scroll-product-animation-reference.mp4
- references/animations/scroll-product-animation-notes.md

Esse padrão deve ser usado para propor animações onde o produto:

- aparece grande no hero;
- acompanha a rolagem;
- muda de escala, posição ou rotação;
- passa por trás de textos grandes quando fizer sentido;
- nunca cobre textos, botões, preço ou informações importantes;
- revela cards de benefícios ao redor;
- é simplificado no mobile.

## Regra de estilo editorial premium

Quando o projeto pedir visual premium, institucional, marca cara, arquitetura, estética, beleza, creator, produto high-ticket ou página sofisticada, o Codex deve considerar as referências em:

- references/visual-style/

Esse padrão deve orientar:

- uso de tipografia grande;
- composição editorial;
- fundo escuro ou off-white;
- contraste forte;
- imagens grandes;
- transições suaves;
- sensação cinematográfica;
- acabamento de marca premium.
