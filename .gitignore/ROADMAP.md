FRONTEND ROADMAP 2027 (checklist)

Rules: follow the phases IN ORDER. A project is done only when it is on GitHub and deployed. 70% building, 30% learning. About 9-12 months at 2-3 hours per day.

What is needed in 2027
MUST HAVE: HTML (semantic, accessible), modern CSS (Flexbox, Grid, variables, container queries), JavaScript (ES6+, async, DOM), Git/GitHub, TypeScript, React, Next.js (App Router, Server Components), Tailwind CSS, REST APIs and fetch, accessibility, responsive design, deployment, basic testing, performance basics, using AI coding tools wisely.
NICE TO HAVE: Redux Toolkit or Zustand, TanStack Query, shadcn/ui, Framer Motion or GSAP, GraphQL, Storybook, Playwright, Docker basics, Three.js, PWA, Supabase or Firebase, Stripe.
SKIP FOR NOW: Angular, Vue, Svelte, jQuery, Create React App, class components, heavy Bootstrap, learning many CSS frameworks.
PHASE 0 - Setup (2 days)
LEARN
[ ] Install VS Code with extensions: Prettier, ESLint, Live Server (later: Tailwind IntelliSense)
[ ] Create a GitHub account and learn: git init, add, commit, push, pull, branch
[ ] Create a repo called learning-journal and write one line per day about what you learned
[ ] Install Node.js (LTS version) and check that node -v and npm -v work
[ ] Bookmark: MDN, javascript.info, Can I use, CSS-Tricks, React docs (react.dev)
BUILD
[ ] Hello World page - a one-file HTML page pushed to GitHub and published with GitHub Pages
PHASE 1 - HTML and CSS Basics (3 weeks)
LEARN
[ ] How the web works: browser, server, HTTP, DNS, what happens when you type a URL
[ ] HTML: document structure, headings, text, links, images, lists, tables
[ ] Semantic HTML: header, nav, main, section, article, aside, footer
[ ] Forms: inputs, labels, validation attributes, buttons, accessibility of forms
[ ] CSS: selectors, specificity, cascade, inheritance, box model, display, position
[ ] Colors, units (px, rem, em, %, vw, vh), typography, web fonts, backgrounds, borders, shadows
[ ] Pseudo-classes and pseudo-elements (:hover, :focus, ::before, ::after)
[ ] Accessibility basics: alt text, labels, color contrast, focus styles, heading order
BUILD
[ ] Personal profile page - HTML only, semantic structure, no CSS
[ ] Styled resume/CV - one page, print-friendly with @media print
[ ] Recipe page - semantic article, image, ingredients list, steps
[ ] Contact form - accessible labels, required fields, styled states
[ ] Cafe or restaurant landing page - hero, menu, opening hours, footer
[ ] Pixel-perfect clone - copy a simple page you like, match it as closely as possible
[ ] Tribute/survey page - long-form content with a table of contents and anchor links
[ ] Event invitation page - wedding, birthday or conference with a schedule table

Checkpoint: You can build any simple static page from a design without copying code.

PHASE 2 - Modern CSS and Responsive Design (3 weeks)
LEARN
[ ] Flexbox: axes, justify, align, wrap, gap, flex-grow/shrink/basis (spend real time here)
[ ] CSS Grid: template columns/rows, areas, auto-fit and minmax, gap, alignment
[ ] Responsive design: mobile-first, media queries, fluid type with clamp(), responsive images
[ ] CSS variables (custom properties) and theming; dark mode with prefers-color-scheme
[ ] Modern CSS: container queries, :has(), :is(), native nesting, aspect-ratio, logical properties
[ ] Transitions, transforms, keyframe animations, respecting prefers-reduced-motion
[ ] BEM naming or another consistent methodology
[ ] Tailwind CSS: utility classes, responsive and state variants (learn it after plain CSS feels easy)
BUILD
[ ] Responsive navbar - with hamburger menu and smooth open/close
[ ] Pricing cards - three tiers, highlighted popular plan, hover effects
[ ] Photo gallery - CSS Grid, masonry-style layout, hover captions
[ ] Blog layout - Grid areas: header, sidebar, content, footer; collapses on mobile
[ ] Product landing page - sections, sticky header, subtle scroll animations
[ ] Dark/light theme page - CSS variables only, no JS yet
[ ] Dashboard layout - sidebar, top bar, cards, using Grid and container queries
[ ] CSS-only loaders and buttons - 10 small animated components in one page
[ ] Frontend Mentor challenges - complete 3 newbie-level challenges, matching the design
[ ] Portfolio v1 - responsive, 4 sections, will be improved later
[ ] Tailwind rebuild - rebuild your landing page with Tailwind and compare the code

Checkpoint: Every page you build looks correct on a 360px phone, a tablet, and a wide desktop.

PHASE 3 - JavaScript Fundamentals (6 weeks (the most important phase, do not rush))

Note: Tip: first 3 weeks, do the basics and the first 6 projects. Then learn async JS and do the API projects.

LEARN
[ ] Variables (let, const), data types, operators, truthy/falsy, type coercion
[ ] Conditions, loops, switch, ternary, logical operators
[ ] Functions: declarations, expressions, arrow functions, parameters, return, scope
[ ] Arrays and methods: map, filter, reduce, find, some, every, sort, slice, splice
[ ] Objects: properties, methods, destructuring, spread/rest, optional chaining, Object.entries
[ ] Strings, Math, Date; template literals
[ ] DOM: selecting, creating, updating, removing elements; event handling and event delegation
[ ] Async JavaScript: callbacks, promises, async/await, fetch, working with JSON and APIs
[ ] Error handling: try/catch, handling failed requests and loading states
[ ] ES modules: import and export
[ ] localStorage and sessionStorage
[ ] Debugging with console, breakpoints and the Network tab
BUILD
[ ] Counter app - increment, decrement, reset, step input
[ ] Calculator - full operations, keyboard support
[ ] To-do list - add, edit, delete, filter, localStorage
[ ] Quiz app - questions from an array, score, results screen
[ ] Stopwatch and countdown - start, pause, reset, laps
[ ] Pomodoro timer - work/break cycles with notification sound
[ ] Weather app - free API, search by city, loading and error states
[ ] Movie search app - TMDB API, search, results grid, details modal
[ ] Memory card game - flip logic, moves counter, timer, best score
[ ] Expense tracker - income/expense list, totals, category filter
[ ] Form validator - real-time validation with clear error messages
[ ] Tic-tac-toe - with win detection, then add a simple computer opponent
[ ] Typing speed test - WPM and accuracy, random quotes from an API
[ ] Image slider - carousel with arrows, dots, autoplay, swipe
[ ] Password generator - length, character options, copy to clipboard
[ ] Currency converter - live exchange-rate API
[ ] Notes app - create, search, tag, pin notes; persists in localStorage
[ ] Wordle clone - keyboard input, validation, colors, daily word
[ ] GitHub profile finder - search users, show repos and stats via the GitHub API
[ ] Random quote and joke generator - API, copy and share buttons
[ ] Dark/light mode toggle - remembers choice, respects system preference

Checkpoint: You can build a small app from a blank file without a tutorial.

PHASE 4 - Tools and Workflow (2 weeks)
LEARN
[ ] Terminal basics: cd, ls, mkdir, rm, cat, running scripts
[ ] npm: install, scripts, dependencies vs devDependencies, package.json, semantic versioning
[ ] Vite: create a project, dev server, build, environment variables (.env)
[ ] ESLint and Prettier setup, format on save
[ ] Git workflow: branches, pull requests, merge conflicts, good commit messages, .gitignore
[ ] Browser DevTools: Elements, Console, Network, Performance, Lighthouse, device mode
[ ] Deploy to Netlify, Vercel or GitHub Pages; custom domain basics
[ ] Basic GitHub Actions: run lint on every push (optional but impressive)
BUILD
[ ] Vite migration - move your weather app to Vite with modules and an .env file for the API key
[ ] Deploy 5 projects - each with a README, screenshot and live link
[ ] Pull request practice - create a branch, make a change, open a PR to your own repo, merge it
[ ] Portfolio README - your GitHub profile page with a short bio and your best projects
PHASE 5 - Advanced JavaScript and Web APIs (3 weeks)
LEARN
[ ] Closures, this, call/apply/bind, prototypes and classes
[ ] The event loop, microtasks vs macrotasks, why async code runs in the order it does
[ ] Debounce and throttle; AbortController to cancel requests
[ ] Intersection Observer, ResizeObserver, History API, URL and URLSearchParams
[ ] IndexedDB basics, Clipboard API, Geolocation, Drag and Drop API
[ ] Design patterns you will meet again: observer, module, factory, pub/sub
[ ] Immutability and pure functions (this prepares you for React and Redux)
BUILD
[ ] Infinite scroll gallery - Intersection Observer with an images API
[ ] Debounced live search - cancels old requests with AbortController
[ ] Mini SPA router - hash or History API routing with 3 pages, no framework
[ ] Offline notes app - IndexedDB storage, works without internet
[ ] Drag-and-drop kanban - vanilla JS, saved to localStorage
[ ] Tiny state manager - build a mini store with subscribe/dispatch (like Redux in 40 lines)
[ ] Markdown previewer - live preview, saves draft, export
[ ] Chrome extension - simple one, e.g. tab notes or a custom new-tab page

Checkpoint: You can explain closures, the event loop, and promises out loud without notes.

PHASE 6 - TypeScript (3 weeks)

Note: 2027 note: most frontend jobs list TypeScript. We learn it before React so you write typed React from day one.

LEARN
[ ] Why TypeScript: catching bugs early and better editor help; set up with Vite
[ ] Basic types, type inference, arrays, tuples, enums vs union types
[ ] Interfaces vs type aliases, optional and readonly properties
[ ] Functions: typing parameters and return values, generics
[ ] Union, intersection, literal types, type narrowing, discriminated unions
[ ] Utility types: Partial, Pick, Omit, Record, ReturnType
[ ] Typing API responses; runtime validation with Zod
[ ] tsconfig essentials and strict mode
BUILD
[ ] Typed utility library - 10 helper functions with full types and tests
[ ] Typed API client - a fetch wrapper with generics and Zod validation
[ ] Typed to-do app - convert your vanilla JS to-do to TypeScript
[ ] Typed state store - convert your mini state manager with generics
[ ] Typed quiz engine - questions as discriminated union types (multiple choice, true/false, text)

Checkpoint: You turn on strict mode and can fix the errors yourself.

PHASE 7 - React (with TypeScript) (8 weeks)
LEARN
[ ] Thinking in components, JSX, props, children, composition
[ ] State with useState; lifting state up; controlled inputs; forms
[ ] useEffect: how it works, cleanup, dependencies, and when you do NOT need it
[ ] useRef, useMemo, useCallback (and when not to use them), useReducer
[ ] Context API; custom hooks; component patterns (compound components, render props)
[ ] Lists and keys, conditional rendering, error boundaries, Suspense basics
[ ] React Router (or learn routing inside Next.js later): nested routes, params, protected routes
[ ] Data fetching with TanStack Query: caching, loading and error states, mutations
[ ] Global state: Zustand first, then Redux Toolkit if you need it
[ ] Forms with React Hook Form and Zod validation
[ ] Styling: Tailwind with shadcn/ui or CSS Modules
[ ] New React features: what is new in React 19 (Actions, use, useOptimistic) and Server Components overview
[ ] Performance: re-render causes, React DevTools Profiler, code splitting with lazy
BUILD
[ ] To-do app - rebuild it in React + TS with filters and local persistence
[ ] Movie app - search, details page, favorites, routing, TanStack Query
[ ] E-commerce front end - product list, filters, cart, checkout UI, persistent cart
[ ] Notes/blog app - routing, markdown, tags, search
[ ] Analytics dashboard - charts with Recharts, date filters, loading skeletons
[ ] Kanban board - Trello clone with drag and drop (dnd-kit)
[ ] Chat UI - message list, typing indicator, auto scroll, mock backend
[ ] Social feed - infinite scroll, likes, comments, optimistic updates
[ ] Recipe finder - public API, categories, favorites, shopping list
[ ] Expense tracker v2 - Context or Zustand, charts, export CSV
[ ] Multi-step form wizard - React Hook Form + Zod, progress bar, save draft
[ ] Custom hooks library - useLocalStorage, useDebounce, useFetch, useMediaQuery, useOnClickOutside
[ ] UI component library - accessible Button, Modal, Tabs, Accordion, Toast, Dropdown; use keyboard only to test
[ ] Habit tracker - streaks, calendar heatmap, reminders UI
[ ] Music player UI - playlist, progress bar, volume, keyboard shortcuts
[ ] Job board UI - search and filters synced to the URL
[ ] Weather dashboard v2 - multi-city, charts, units toggle, caching with TanStack Query

Checkpoint: You can start a React + TS project, structure folders, and fetch and display data with loading and error states.

PHASE 8 - Next.js (6 weeks)
LEARN
[ ] App Router: layouts, pages, nested routes, loading and error files, dynamic routes
[ ] Server Components vs Client Components; when to use "use client"
[ ] Data fetching on the server, caching and revalidation, streaming with Suspense
[ ] Server Actions and Route Handlers (API routes)
[ ] Rendering strategies: static (SSG), dynamic (SSR), ISR; choosing the right one
[ ] Metadata API, next/image, next/font, Open Graph images
[ ] Middleware, redirects, environment variables, edge vs node runtime basics
[ ] Deploying to Vercel; understanding build output and logs
BUILD
[ ] Blog with MDX - static generation, tags, RSS feed, sitemap
[ ] Link-in-bio page - public profile pages by username (dynamic routes)
[ ] Job board - server-side filtering with search params, bookmarks
[ ] URL shortener - database, redirects, click counter
[ ] Booking app - calendar slots, form with server actions, confirmation email (mock)
[ ] E-commerce store - Stripe test mode, database, cart, order history
[ ] Portfolio v2 - your final personal site: Next.js, TypeScript, Tailwind, blog, contact form

Checkpoint: You can explain what runs on the server and what runs in the browser in your app.

PHASE 9 - Data, Auth and Full-stack Skills (4 weeks)
LEARN
[ ] REST principles, status codes, headers, CORS; reading API documentation
[ ] Authentication: sessions vs JWT, OAuth login (Google/GitHub) with Auth.js or Clerk
[ ] Authorization: roles, protected pages and routes
[ ] A backend-as-a-service: Supabase (Postgres) or Firebase; basic SQL (select, insert, join)
[ ] ORM basics with Prisma or Drizzle (optional)
[ ] File uploads, image storage, real-time subscriptions
[ ] Web security basics: XSS, CSRF, never putting secrets in frontend code, input validation
[ ] Basic API design so you can talk to backend developers
BUILD
[ ] Auth starter - login, signup, logout, protected dashboard, reusable for future projects
[ ] SaaS dashboard - auth, roles (admin/user), CRUD, charts, settings page
[ ] Real-time chat - Supabase realtime, rooms, presence indicator
[ ] Photo-sharing app - image uploads, likes, follow system
[ ] Project management tool - teams, tasks, comments, drag and drop, notifications
[ ] Public API consumer - build an app on a public REST API and write a small API wrapper of your own

Checkpoint: You can ship an app with login, a database, and deployment without a tutorial.

PHASE 10 - Quality: Testing, Accessibility, Performance, SEO (3 weeks)
LEARN
[ ] Testing basics: Vitest or Jest, React Testing Library, what to test and what not to
[ ] End-to-end testing with Playwright: one happy-path test per project
[ ] Accessibility: WCAG basics, keyboard navigation, ARIA only when needed, screen reader test (NVDA or VoiceOver), axe DevTools
[ ] Performance: Core Web Vitals (LCP, INP, CLS), image optimization, lazy loading, bundle analysis
[ ] SEO basics: metadata, semantic structure, sitemap, structured data
[ ] Code review habits: readable names, small components, consistent folder structure
BUILD
[ ] Add tests - unit tests for your hooks and components in 2 projects
[ ] E2E test - Playwright test: login, create item, delete item
[ ] Accessibility audit - fix every axe issue in your portfolio and pass a keyboard-only run
[ ] Performance sprint - get Lighthouse 90+ on mobile for your portfolio and one app
[ ] Case study write-up - write about a real improvement you made: before/after numbers

Checkpoint: Your portfolio scores 90+ in Lighthouse (performance, accessibility, SEO, best practices).

PHASE 11 - AI Features in Frontend Apps (2 weeks)
LEARN
[ ] How LLM APIs work at a high level: messages, tokens, context, temperature, structured output
[ ] Calling an LLM API from a server route (never from the browser, never expose API keys)
[ ] Streaming responses and showing them progressively in the UI
[ ] UX patterns for AI: loading states, errors, retries, editing and regenerating, showing sources
[ ] Validating AI output with Zod; handling bad or unexpected output
[ ] Using AI coding tools well: write clear prompts, give context, review diffs, write tests for generated code
BUILD
[ ] AI chat app - Next.js route handler, streaming tokens, message history, stop button
[ ] Study assistant - user pastes notes, gets summary and quiz in structured JSON, rendered as UI
[ ] Alt-text generator - upload an image, get accessible description, editable result
[ ] Smart form - form that suggests fixes for the user's input, with human approval before saving

Checkpoint: You can build a streaming AI feature safely, with the key kept on the server.

PHASE 12 - Hero Level (ongoing) (months 10 to 12 and beyond)
LEARN
[ ] Animation: Framer Motion or GSAP; scroll-driven animation
[ ] Design sense: spacing, typography, color systems, reading Figma files and designer handoff
[ ] Front-end system design: state, caching, performance, folder architecture, design systems
[ ] Open source: read other people's code, fix small issues, send your first pull request
[ ] Soft skills: reading requirements, asking good questions, estimating work, communicating progress
[ ] Interview prep: JS questions, React questions, CSS questions, build-a-component tasks, basic algorithms (arrays, strings, hash maps)
[ ] Freelancing basics: finding clients, contracts, pricing, delivering and invoicing
BUILD
[ ] Capstone 1: SaaS app - e.g. project management, invoicing or habit app: auth, payments, dashboard, tests, deployed
[ ] Capstone 2: marketplace - products or services, search and filters, cart, orders, reviews
[ ] Capstone 3: real-time collaborative app - shared whiteboard, document or planning board
[ ] Design system - published components with docs (Storybook) and an npm package
[ ] Client project - build a real website for a small business, family member or local association
[ ] Open-source contribution - at least 1 merged pull request in a public project
[ ] Technical blog - write 5 articles explaining what you built and learned
PORTFOLIO CHECKLIST
[ ] Personal site (Next.js): about, projects, blog, contact, resume download
[ ] 5 to 6 strong projects only (quality over quantity): 1 SaaS-style app, 1 e-commerce, 1 real-time, 1 AI feature, 1 design system or component library
[ ] Each project: live demo, GitHub repo, clean README, screenshots, tech stack, one paragraph about a problem solved
[ ] GitHub profile README, pinned repos, consistent commits
[ ] LinkedIn updated, plus a short English intro text or video
[ ] Resume: one page, projects first, links work
JOB-READY CHECKLIST
[ ] I can build a responsive layout from a Figma design in a few hours
[ ] I can explain closures, promises, the event loop, and how this works
[ ] I can build a React + TypeScript app with routing, forms, API data, loading and error states
[ ] I can explain Server vs Client Components and when to use each in Next.js
[ ] I can add authentication and a database to an app and deploy it
[ ] I write tests for important logic and can read a failing test
[ ] I can check accessibility and performance and fix common problems
[ ] I use Git with branches and pull requests every day
[ ] I can use AI tools to go faster and I can still explain every line of my code
[ ] I applied to 5+ jobs or internships a week for 4 weeks and track them in a spreadsheet
FREE RESOURCES

MDN Web Docs, javascript.info, freeCodeCamp, The Odin Project, Frontend Mentor, react.dev, TypeScript Handbook, Next.js Learn, web.dev, Scrimba.