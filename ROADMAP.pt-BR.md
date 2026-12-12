# Roadmap

[English](ROADMAP.md)

Os temas que eu quero estudar, por área e nível. Eu faço os de Tailwind e React primeiro, depois Next.js, e o design vai em paralelo. 3D e animação fica por último, depois de React e Next.js. As anotações só existem depois que eu estudo cada tema, então não tem link aqui. Quando eu termino um, marco aqui e coloco a anotação na tabela do README.

As perguntas embaixo de cada tema são o que eu quero conseguir responder com as minhas palavras.

## Tailwind CSS

### Nível 1: básico

- [x] Classes utilitárias
  - O que uma classe utilitária substitui comparado com escrever CSS na mão?
  - Como funcionam as escalas de espaçamento e tamanho, tipo p-4, w-1/2 e text-lg?
  - Onde eu procuro uma classe que não conheço?
- [x] Layout com flex e grid
  - Quando o flex é melhor e quando o grid é melhor?
  - O que as classes justify e items controlam?
  - Qual a diferença entre gap, margin e padding?
- [x] Prefixos responsivos e estados
  - Por que o Tailwind estiliza mobile first?
  - Quais breakpoints um projeto usa e onde eles são definidos?
  - Como eu combino um prefixo responsivo com um estado, tipo md:hover:?
- [x] Config e design tokens
  - O que o arquivo de config guarda?
  - Como eu adiciono a cor de uma marca e uso ela numa classe?
  - Por que os design tokens deixam o site consistente?

### Nível 2: intermediário

- [x] Reaproveitando estilos em componentes
  - Quando vale a pena extrair uma lista de classes que se repete?
  - Como as props de um componente mudam as classes aplicadas?
  - Como eu mantenho listas de classes longas legíveis?
- [x] Dark mode e temas
  - Como o dark mode é ativado, pela configuração do sistema ou por um botão?
  - Como as variáveis de cor ajudam com vários temas?
  - Como eu testo os dois modos rápido?

### Nível 3: avançado

- [ ] Animações e transições
  - O que as classes transition, duration e ease controlam?
  - Como eu defino uma animação própria na config?
  - Quais animações pesam no celular?
  - Relacionado: animação guiada por scroll com GSAP tá em [3D e animação](#3d-e-animação).
- [ ] Plugins e utilitárias customizadas
  - Quais plugins oficiais existem e o que eles adicionam?
  - Quando uma utilitária customizada é melhor que um componente?
  - Como eu mantenho o mesmo conjunto de tokens em vários sites de clientes?

## React

### Nível 1: básico

- [ ] Componentes, props e estado
  - Qual a diferença entre props e estado?
  - O que faz um componente renderizar de novo?
  - Como eu acho qual componente desenha uma parte da tela?
- [ ] Eventos, listas e renderização condicional
  - Como um handler de evento atualiza o estado?
  - Por que os itens de uma lista precisam de key?
  - Como as telas de carregando, vazio e erro costumam ser escritas?
- [ ] Efeitos e busca de dados
  - O que é um efeito e quando ele roda?
  - Como os estados de carregando, sucesso e erro se encaixam?
  - Onde ficam as variáveis de ambiente e as URLs da API?
- [ ] Rotas e formulários
  - Como o app decide qual página mostrar?
  - Como um input controlado de formulário se liga ao estado?
  - Onde a validação do formulário é feita, e onde ela também deveria ser feita no back end?

### Nível 2: intermediário

- [ ] Revisando React gerado por IA
  - O componente tá fazendo coisa demais?
  - O estado tá no lugar certo?
  - Erros, estados de carregamento e o token de login são tratados com segurança?
  - O que entra no meu checklist de revisão de frontend?
  - Funciona no celular e numa conexão lenta?
  - Como eu confirmo que o site continua funcionando depois de uma edição?
- [ ] Context e estado compartilhado
  - Quando o context basta e quando eu preciso de uma biblioteca de estado?
  - O que causa renders extras quando o context muda?
  - Como o estado de login chega em todas as páginas?
- [ ] Hooks customizados
  - Por que os projetos extraem lógica pra hooks?
  - Quais são as regras dos hooks?
  - Como eu rastreio o que um hook retorna?

### Nível 3: avançado

- [ ] Performance e re-renders
  - Como eu vejo quais componentes renderizam de novo?
  - Quando memoização e lazy loading ajudam?
  - Quais erros deixam listas lentas?
- [ ] Testando o frontend
  - Qual a diferença entre teste de componente e teste end-to-end?
  - Quais fluxos de um site de cliente merecem teste primeiro?
  - Como um agente pode rodar esses testes a cada mudança?

## Next.js

### Nível 1: básico

- [ ] Modos de renderização
  - O que o navegador recebe em cada modo?
  - Por que um app React renderizado só no cliente sofre com os buscadores?
  - Qual modo serve pra uma landing page e qual serve pra um dashboard?
- [ ] Rotas e layouts
  - Como as pastas viram URLs?
  - O que é um layout e o que ele compartilha entre as páginas?
  - Como as rotas dinâmicas são escritas?

### Nível 2: intermediário

- [ ] Metadata e SEO
  - Onde a metadata de uma página é definida?
  - Como eu gero um sitemap e um arquivo robots?
  - Como eu confiro o resultado no navegador e no Search Console?
- [ ] Imagens, fontes e performance
  - O que o componente de imagem faz por mim?
  - Como as fontes são carregadas pra evitar salto de layout?
  - Como eu meço o resultado?
- [ ] Chamando o meu back end
  - Como eu configuro a URL da API pra cada ambiente?
  - O que é CORS e por que ele bloqueia requisições?
  - Onde o token de login deve ficar guardado?

### Nível 3: avançado

- [ ] Cache e revalidação
  - Quais dados são cacheados por padrão?
  - Como eu atualizo uma página depois que o dono edita o conteúdo?
  - Como eu depuro uma página que mostra dados antigos?

## Design

### Nível 1: básico

- [ ] Hierarquia, espaçamento e tipografia
  - O que chama o olho primeiro nessa página e isso é o certo?
  - Quanto espaço entre os elementos parece consistente?
  - Quais tamanhos e pesos de fonte formam uma escala clara?
- [ ] Cor e marca
  - De quantas cores um site realmente precisa?
  - Como eu escolho pares de texto e fundo com contraste suficiente?
  - Como eu registro a paleta pra uma ferramenta de IA seguir?

### Nível 2: intermediário

- [ ] Padrões de layout pra sites de negócios locais
  - O que o visitante deve ver primeiro na página de uma barbearia?
  - Onde ficam serviços, preços, galeria, mapa e agendamento?
  - O que deixa um layout de celular fácil de usar com uma mão?
- [ ] Noções de acessibilidade
  - Qual taxa de contraste eu busco?
  - Como eu testo a navegação pelo teclado?
  - O que todo campo de formulário precisa ter?
- [ ] Briefing de design pra trabalhar com IA
  - Quais detalhes deixam o briefing específico, tipo paleta, tipografia, referências e tom?
  - Como eu descrevo o negócio e os clientes dele?
  - Como eu registro as decisões entre uma sessão e outra?
- [ ] Evitando a cara genérica de IA
  - Quais layouts e frases entregam que o site foi gerado?
  - Como fotos reais, textos reais e uma paleta restrita mudam o resultado?
  - Como eu passo referências?

### Nível 3: avançado

- [ ] Princípios de motion design
  - Quais ações merecem uma animação?
  - Quanto tempo uma transição deve durar?
  - Como eu respeito a configuração de movimento reduzido?
  - Relacionado: como fazer animação com scroll sem travar tá em [3D e animação](#3d-e-animação).

## 3D e animação

### Nível 3: avançado

- [ ] 3D na web
  - O que fazem a cena, a câmera, a malha e a luz?
  - O que o React Three Fiber acrescenta ao Three.js?
  - Como eu carrego um modelo 3D sem deixar a página pesada?
- [ ] Animação guiada por scroll com GSAP
  - Quando o CSS já basta?
  - Como funciona a animação guiada por scroll?
  - Como eu evito animações que travam?
- [ ] Orçamento de performance pra 3D
  - Como eu carrego o 3D só quando precisa?
  - Quais tamanhos são aceitáveis na página de um cliente?
  - Qual é o fallback quando o aparelho não consegue renderizar a cena?
