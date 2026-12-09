# Tailwind básico

Anotações de um vídeo de 1 hora, escritas como respostas pra perguntas.

---

## Classes utilitárias

### O que é o Tailwind e qual a diferença pro CSS normal?

O Tailwind me dá **classes utilitárias**, então eu estilizo direto no HTML e não preciso de um arquivo CSS separado. Isso deixa o estilo bem mais rápido. Essa abordagem se chama **utility-first**.

### Escalas de espaçamento e tamanho

Tem duas escalas pra lembrar. Os números são pro espaçamento, e cada unidade vale 0,25rem. Os tamanhos de camiseta (`sm`, `md`, `lg`, `xl`) servem pra texto, sombra, largura máxima e breakpoints.

### Padding ou margin?

**Padding** é o espaço dentro do elemento, entre o conteúdo e a borda. **Margin** é o espaço fora, entre a borda e os elementos em volta.

Só com `p` ou `m`, o espaço vale pros quatro lados. A letra `x` quer dizer horizontal e `y` quer dizer vertical, então `px-4` é padding horizontal e `py-2` é padding vertical.

### Dá pra usar o CDN num site de verdade?

O CDN é bom pra protótipo e pra teste, mas é pesado e não é pra produção. Num deploy de verdade, o build olha os meus arquivos e deixa só as classes que eu realmente usei, então o CSS final fica pequeno.

### Meu objetivo

Quero entender como o Tailwind funciona pra conseguir ler e editar. Não preciso decorar todas as classes.

---

## Layout com flex e grid

### Flex ou grid?

O **flex** funciona em uma direção, uma linha ou uma coluna. O **grid** funciona em duas direções ao mesmo tempo, tipo uma tabela.

### Como eu centralizo uma coisa na tela?

Dá pra fazer com flex ou grid. No flex eu uso as duas classes de centralizar, uma pra cada direção (`justify-center` e `items-center`). No grid tem um atalho, o `place-items-center`.

O container também precisa de uma altura, tipo `min-h-screen`, porque sem isso não tem espaço pra centralizar na vertical.

Ainda não lembro o nome exato de todas as classes.

---

## Prefixos responsivos e estados

### Como eu mudo a cor no hover?

Não lembro a sintaxe exata, mas a ideia é simples. Uma classe é uma propriedade e um valor, e uma **variante** vai na frente com dois pontos. O `hover:` é a variante de hover, e a mesma ideia vale pra `focus:`, `md:` e outras.

### Como funciona o design responsivo?

Eu não escrevo media query. O prefixo faz isso por mim. O Tailwind é **mobile first**: uma classe sem prefixo vale pra todos os tamanhos de tela, e um prefixo tipo `md:` vale daquele tamanho pra cima.

Pra ter 1 coluna no celular e 3 no desktop, eu defino as colunas do celular primeiro e sobrescrevo com um prefixo pras telas maiores.

---

## Config e design tokens

### E se eu precisar de um valor que não existe?

Pra um valor que eu só uso uma vez, eu coloco entre colchetes. Pra uma coisa que eu quero reaproveitar, eu crio no tema com `@theme` no CSS, e aí ela funciona como uma classe normal.

No Tailwind v3 isso era feito no `tailwind.config.js`, então tutorial mais velho mostra assim.

---

## Reaproveitando estilos em componentes

### O HTML não fica poluído de classe?

Fica, acabo com muita classe em cada elemento. Num framework dá pra resolver com **componentes**, aí as classes ficam escritas uma vez só.

Eu não ligo muito, porque estilo tem menos lógica que código de back end. Pra mim também é mais fácil que o CSS normal, que me tomava um monte de linha.

---

## Dark mode e temas

### Como funciona o dark mode?

Eu não sabia essa, então fui pesquisar. É uma variante chamada `dark:`, e ela vai na frente da classe igual as outras variantes.

Por padrão ela segue a configuração de dark mode do sistema do usuário. Se eu quiser um botão manual, preciso configurar.
