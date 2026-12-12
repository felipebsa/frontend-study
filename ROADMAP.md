# Roadmap

[Português](ROADMAP.pt-BR.md)

The topics I want to study, by area and level. I do the Tailwind and React topics first, then Next.js, and design goes in parallel. 3D and animation comes last, after React and Next.js. The notes do not exist until I study each topic, so there are no links here. When I finish one, I tick it and add the note to the table in the README.

The questions under each topic are what I want to be able to answer in my own words.

## Tailwind CSS

### Level 1: basics

- [x] Utility classes
  - What does a utility class replace compared with writing CSS by hand?
  - How do the spacing and size scales work, for example p-4, w-1/2 and text-lg?
  - Where do I look up a class I do not recognize?
- [x] Layout with flex and grid
  - When is flex the better choice and when is grid?
  - What do the justify and items classes control?
  - How do gap, margin and padding differ?
- [x] Responsive prefixes and states
  - Why does Tailwind style mobile first?
  - Which breakpoints does a project use and where are they defined?
  - How do I combine a responsive prefix with a state, for example md:hover:?
- [x] Config and design tokens
  - What does the config file hold?
  - How do I add a brand color and use it in a class?
  - Why do design tokens keep a site consistent?

### Level 2: intermediate

- [x] Reusing styles in components
  - When is a repeated class list worth extracting?
  - How do component props change the classes that are applied?
  - How do I keep long class lists readable?
- [x] Dark mode and theming
  - How is dark mode switched on, by system setting or by a toggle?
  - How do color variables help with several themes?
  - How do I test both modes quickly?

### Level 3: advanced

- [ ] Animations and transitions
  - What do the transition, duration and ease classes control?
  - How do I define a custom animation in the config?
  - Which animations are heavy on phones?
  - Related: scroll-driven animation with GSAP is under [3D and animation](#3d-and-animation).
- [ ] Plugins and custom utilities
  - Which official plugins exist and what do they add?
  - When is a custom utility better than a component?
  - How do I keep one set of tokens across several client sites?

## React

### Level 1: basics

- [ ] Components, props and state
  - What is the difference between props and state?
  - What makes a component render again?
  - How do I find which component draws a given part of the screen?
- [ ] Events, lists and conditional rendering
  - How does an event handler update state?
  - Why do list items need a key?
  - How are loading, empty and error screens usually written?
- [ ] Effects and data fetching
  - What is an effect and when does it run?
  - How do loading, success and error states fit together?
  - Where do environment variables and API URLs live?
- [ ] Routing and forms
  - How does the app decide which page to show?
  - How is a controlled form input connected to state?
  - Where is form validation done, and where should it also be done on the back end?

### Level 2: intermediate

- [ ] Reviewing AI-generated React
  - Is the component doing too many things?
  - Is state kept in the right place?
  - Are errors, loading states and the login token handled safely?
  - What is on my checklist for reviewing frontend code?
  - Does it work on a phone and on a slow connection?
  - How do I confirm the site still works after an edit?
- [ ] Context and shared state
  - When is context enough and when do I need a state library?
  - What causes extra renders when context changes?
  - How does the login state reach every page?
- [ ] Custom hooks
  - Why do projects extract logic into hooks?
  - What are the rules of hooks?
  - How do I trace what a hook returns?

### Level 3: advanced

- [ ] Performance and re-renders
  - How do I see which components re-render?
  - When do memoization and lazy loading help?
  - Which mistakes make lists slow?
- [ ] Testing the frontend
  - What is the difference between a component test and an end-to-end test?
  - Which flows of a client site deserve a test first?
  - How can an agent run these tests on every change?

## Next.js

### Level 1: basics

- [ ] Rendering modes
  - What does the browser receive in each mode?
  - Why does a plain client-rendered React app struggle with search engines?
  - Which mode fits a landing page and which fits a dashboard?
- [ ] Routing and layouts
  - How do folders map to URLs?
  - What is a layout and what does it share between pages?
  - How are dynamic routes written?

### Level 2: intermediate

- [ ] Metadata and SEO
  - Where is metadata defined for a page?
  - How do I generate a sitemap and a robots file?
  - How do I check the result in the browser and in Search Console?
- [ ] Images, fonts and performance
  - What does the image component do for me?
  - How are fonts loaded to avoid layout shifts?
  - How do I measure the result?
- [ ] Calling my back end
  - How do I configure the API URL for each environment?
  - What is CORS and why does it block requests?
  - Where should the login token be stored?

### Level 3: advanced

- [ ] Caching and revalidation
  - Which data is cached by default?
  - How do I refresh a page after the owner edits content?
  - How do I debug a page that shows old data?

## Design

### Level 1: basics

- [ ] Hierarchy, spacing and typography
  - What draws the eye first on this page and is that the right thing?
  - How much space between elements looks consistent?
  - Which font sizes and weights make a clear scale?
- [ ] Color and brand
  - How many colors does a site really need?
  - How do I pick text and background pairs with enough contrast?
  - How do I record the palette so an AI tool follows it?

### Level 2: intermediate

- [ ] Layout patterns for local business sites
  - What should a visitor see first on a barbershop page?
  - Where do services, prices, gallery, map and booking go?
  - What makes a phone layout easy to use with one hand?
- [ ] Accessibility basics
  - Which contrast ratio do I aim for?
  - How do I test keyboard navigation?
  - What must every form field have?
- [ ] Design briefing for AI-assisted work
  - Which details make a briefing specific, such as palette, typography, references and tone?
  - How do I describe the business and its customers?
  - How do I record decisions between sessions?
- [ ] Avoiding the generic AI look
  - Which layouts and phrases give away a generated site?
  - How do real photos, real text and a restricted palette change the result?
  - How do I give references?

### Level 3: advanced

- [ ] Motion design principles
  - Which actions deserve an animation?
  - How long should a transition last?
  - How do I respect the reduced motion setting?
  - Related: building scroll animation and keeping it smooth is under [3D and animation](#3d-and-animation).

## 3D and animation

### Level 3: advanced

- [ ] 3D on the web
  - What do the scene, camera, mesh and light do?
  - What does React Three Fiber add to Three.js?
  - How do I load a 3D model and keep the page light?
- [ ] Scroll-driven animation with GSAP
  - When is CSS enough?
  - How does scroll-driven animation work?
  - How do I avoid animations that stutter?
- [ ] Performance budget for 3D
  - How do I load the 3D only when it is needed?
  - What sizes are acceptable on a client's page?
  - What is the fallback when the device cannot render the scene?
