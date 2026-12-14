# Tarotify — Arquitetura e direção visual

## Arquitetura

Página estática de uma única rota, servida diretamente a partir de arquivos HTML, CSS e JavaScript nativos. Não há servidor de aplicação, banco de dados, autenticação, APIs, anúncios ou dependências de runtime. Os ícones são SVG inline e os metadados de compartilhamento apontam para ativos locais em `public/`.

- `index.html`: conteúdo semântico, SEO básico, Open Graph, acessibilidade e CTAs externos.
- `styles.css`: tokens de cor, composição responsiva mobile-first, estados de foco e animações leves.
- `script.js`: apenas microinterações não essenciais, com respeito a `prefers-reduced-motion`.
- `public/manus-routes.json`: manifesto da rota pública `/`.
- `public/favicon.svg` e `public/icon.png`: marca reduzida para aba, compartilhamento e identificação do projeto.
- `public/og-image.png`: imagem social de compartilhamento criada para a página.

## Direção visual

### Design Movement

Editorial místico contemporâneo: uma página de links com composição de altar digital, combinando luxo discreto, tipografia de convite e detalhes celestes com uma leitura rápida de bio link.

### Core Principles

1. **Clareza antes do mistério:** o visitante entende em poucos segundos quem é Victor, o que é a Tarotify e qual ação pode tomar.
2. **Luxo silencioso:** dourado pontual, bordas finas e textura escura substituem efeitos chamativos.
3. **Acolhimento com precisão:** microcopy humano, alto contraste e estados de foco tornam o contato seguro e acessível.
4. **Conversão sem pressão:** o agendamento é o eixo visual, enquanto WhatsApp e Instagram funcionam como portas secundárias.

### Color Philosophy

O roxo profundo e o preto criam silêncio e profundidade para que o dourado pareça uma luz encontrada, não uma decoração excessiva. O vinho aquece a composição e introduz a dimensão emocional das consultas. O bege claro é reservado para leitura e chamadas de ação, equilibrando o universo noturno com acolhimento.

### Layout Paradigm

Uma coluna vertical centrada, com ritmos alternados: selo e palavra-marca no topo, manifesto curto, uma pilha de três cartões-ação, depois dois módulos editoriais com pequenas quebras de alinhamento. A página funciona como uma sequência de portas, não como um painel cheio de controles.

### Signature Elements

- **Selo lunar:** um pequeno emblema circular inspirado em fases da lua e no verso de uma carta, usado no topo e no favicon.
- **Linha de constelação:** pontilhados e estrelas mínimas conectam seções sem competir com o texto.
- **Cartão de consulta:** borda dourada sutil, brilho interno e etiqueta de preço que tornam o primeiro CTA imediatamente reconhecível.

### Interaction Philosophy

As interações são discretas e táteis: hover e focus elevam levemente os cartões, o brilho acompanha a superfície e a seta aparece como confirmação de caminho. Nenhuma informação essencial depende de animação ou de toque preciso.

### Animation

A entrada usa apenas opacidade e deslocamento vertical suave, em sequência curta. Cartões respondem com uma elevação de 3px e deslocamento de brilho no hover. `prefers-reduced-motion: reduce` desativa transições e keyframes sem retirar estados de foco ou contraste.

### Typography System

`Cormorant Garamond` é a voz editorial de títulos, slogan e frases de atmosfera. `DM Sans` é usada para corpo, navegação e botões, oferecendo leitura nítida em telas pequenas. O nome da marca usa serif display em caixa alta com espaçamento amplo; os CTAs usam sans semibold e verbos diretos.

### Brand Essence

Uma porta digital para quem procura clareza emocional e direção através do Tarot e do Baralho Cigano, com atendimento individual, online e respeitoso. **Íntima, lúcida, transformadora.**

### Brand Voice

A voz fala com calma, presença e responsabilidade — sem promessas absolutas, urgência artificial ou jargão esotérico excessivo.

- Exemplo de CTA: “Agende sua consulta”
- Exemplo de atmosfera: “Desvende seus caminhos. Transforme seus ciclos.”

### Wordmark & Logo

O lockup combina o wordmark `TAROTIFY` em serif editorial com um selo lunar circular e uma pequena estrela de quatro pontas. O código usa uma marca reduzida provisória, construída em SVG e pronta para ser substituída pelo arquivo original quando ele for disponibilizado.

### Signature Brand Color

**Dourado Tarotify — `#C6A36C`**: um ouro envelhecido e não metálico, usado como fio condutor entre clareza, ritual e sofisticação.
