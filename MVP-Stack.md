# DevOps / Deployment
### CI/CD - [GitHub Actions](https://github.com/features/actions)
**Why?** Git-based deployments bake deploy control into standard development cycle, removes overhead/friction. GH Actions are a great way to bake in git-based webhooks into a dev cycle without adding additional services into the architecture. That being said, their risks are:
A) Its a convenient Microsoft product, best believe its not here for our benefit despite what marketing may want us to think
B) Actions can run slow, particularly in the free tier
C) Scaling up can be costly

*Relevant Links*
* [k3s-action | Github Actions](https://github.com/marketplace/actions/actions-k3s)
 
**Fallback:** [CircleCI](https://circleci.com/) - Gold standard in CI/CD offerings. Slightly more setup and management, if we hit scale and/or GH Actions are a giant PITA, this is a good fallback.

### Hosting - [Hetzner](https://www.hetzner.com/) 
**Why?** Cheap and available hosting with no big-cloud lock-in. Essentially, learning the underlying tech, not the marketing features.

**Fallback:** [Digital Ocean](https://www.digitalocean.com/) - If Hetzner is too much of a PITA, we should try DO as a more convenient fallback that will cost a bit more, but provides Big corp cloud platform features without big corp cloud lock-in.

### Containerization - [k3s](https://k3s.io/)
**Why?** Same API as kubernetes, but remarkably less expensive and lighter-weight. Gives us access to fantastic tools for container orchestration management, its FOSS, and hey, hetzner guide to make sure its still cheap: https://github.com/vitobotta/hetzner-k3s

**Fallback:** [Docker](https://www.docker.com/) - It works, proven tech, just not as cool or as useful as kubernetes.

**Relevant Links**
* [Stateful Sets | Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) - Allows for unique & persistent network identity, useful for spinning up dev vs staging vs prod

---
# Backend
### Data Layer: [SQLite](https://www.sqlite.org/)
**Why?** Easy, portable, peformant. Great tooling & integrations. Gets out of our way and gets the job done w/ minimal dependencies and overhead.

**Relevant Links**
* [Running SQLite on Kubernetes: Surprisingly Not Bad | Harvest.io](https://www.getharvest.com/blog/running-sqlite-on-kubernetes-surprisingly-not-bad) - Blog reviewing approach to running rails & sqlite on kubernetes, talks about persistent storage w/ containers being solved via Stateful Sets & experiences

**Fallback:** [PostgreSQL](https://www.postgresql.org/) - Powerful and robust, industry standard. If we need to scale up and roll our own search functionality, would help. But in early stages of things, adds way more overhead than sqlite.

### Backend Language & Web Framework: [Typescript / Bun](https://bun.sh/)
**Why?** Types are arguably far more useful when doing backend work, and staying in the same language as the frontend makes it easier to do full-stack work. Bun gives us first-class typescript support for frontend and backend, and a nice performance boost compared to Node. Bun simplifies our entire stack, especially as it handles [React SSR](https://bun.sh/guides/ecosystem/ssr-react) just as easily as it handles [interacting with SQLite](https://bun.sh/docs/api/sqlite) or making [an endpoint with Express](https://bun.sh/guides/ecosystem/express). It is newer tech, however, and its still in the early stages of its life (its between v1 and v2).

**Fallback:** [Python / Flask](https://flask.palletsprojects.com/en/stable/) - We're not planning for a seriously robust backend, so we mostly need something that will get out of our way and work with the rest of the stack while providing useful experience. Python 100% hits that mark. If Bun is too unstable/unreliable, we pivot to Python/Flask and keep it moving.


---
# Frontend

### Build System: [Bun.sh](https://bun.sh/)
**Why?** Bun lets us compile TS & easily write a plugin for compiling tailwind. We shouldn't need more than that to start.

**Fallback:** Vite or SWC - Pick a frontend asset compiler written in rust and keep it moving

### Component Language: [Typescript](https://www.typescriptlang.org/)
**Why?** TS is something we all could use to learn & practice. JS's typing system [doesn't make much sense](https://www.destroyallsoftware.com/talks/wat) and can be a hazard, particularly when combined with components that expect a typing system or a backend that needs to operate reliably. TS forces us to slow down and think about the data we're passing around and do so responsibly. 

**Fallback** - None, proven tech we're here to learn.

### Component Library: [React.js](https://react.dev/)
**Why?** Because its [by far](https://2023.stateofjs.com/en-US/libraries/) the most common way to do component isolation on the web, and offers many a job opportunity to those that can do it well. Its not always the nicest library to play with, but at least for this decade, its what we got. 

**Fallback** - None, proven tech we're here to learn.

### State Management: [Redux](https://redux.js.org/)
**Why?** The most commonly-used centralized state management system out there. Its rock-solid, has been around for almost as long as react, and has great tooling to go around with it. There are other centralized state stores we could learn, but Redux is likely the one you'll be asked about in your next job interview.

**Fallback** [Zustand](https://github.com/pmndrs/zustand) - Its like redux, but much simpler and less overhead, but way less used. Also has good TS support. We may switch to zustand if redux & redux toolkit gets too annoying/slows us down too much. 

### Styling Language: PostCSS
**Why?** It allows us to customize CSS to be whatever we want and is a requirement for Tailwind CSS. PostCSS is also a much more palatable target for frontend compiler tooling, and many such as [Parcel](https://parceljs.org/blog/parcel-css/) & [Vite](https://vite.dev/guide/features#postcss) have built-in PostCSS support vs needing additional dependencies & configuration. 

**Fallback** - None, proven tech we're here to learn.

### Styling Library: [Tailwind CSS](https://tailwindcss.com/)
**Why?** We need to move fast, and Tailwind lets us do just that. Its also [increasingly popular](TBD STATE OF CSS LINK HERE)

**Fallback** - None, proven tech we're here to learn.

### UI Framework: [shadcn/ui](https://ui.shadcn.com/)
**Why?** Fast, robust, pretty dang complete and looks good out of the box. Lets us theme using PostCSS/Tailwind, add interaction via [RadixUI](https://www.radix-ui.com/) & [Headless UI](https://headlessui.com/)

**Fallback** - [Tailwind UI](https://tailwindui.com/) - We have a paid copy we can use laying around as a fallback


