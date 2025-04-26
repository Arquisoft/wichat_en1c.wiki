# Decision records
This page contains a record of the different decisions the team has made. The system followed is [ADR](https://adr.github.io/).

## ADR-1. DBMS tech
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
The application needs to persist data and there are several comercial technologies that could be used. We should evaluate each of them and find the most appropriate one for our application.
The research was performed in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/9).

### Decision
We decided on using **MongoDB**.

### Consequences

- ✅ It's already built in the template.
- ✅ Flexible schema.
- ✅ Better performance.
- ✅ Built-in support for JSON.
- ✅ Trying out a new technology.
- ❌ No SQL.
- ❌ No ACID tx.
- ❌ There are unexperienced team members in this tech.
- ❌ No tables, fk, etc. We need to adapt.

## ADR-2. Frontend tech
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
The application must have a web UI for the users to be able to use it. There are several frameworks in the industry which facilitate the development. We should evaluate each of them and find the most appropriate one for our application.
The research was performed in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/13).

### Decision
We decided on using **React**.

### Consequences (Pros / Cons)

- ✅ Industry-standard.
- ✅ Part of the initial template.
- ✅ Eases the frontend development considerably.
- ✅ Several great documentation sources and guides.
- ✅ Some members have experience with this technology.
- ✅ Has reusable components.
- ✅ JSX is pretty similar to HTML in which we are experienced.
- ❌ Long list of dependencies.
- ❌ Frequest updates.
- ❌ Step learning-curve.
- ❌ Requires learning JSX.

## ADR-3. Backend tech
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
The application must have a backend to support the internal infraestructure and there are several products in the industry which could be used. We should evaluate each of them and find the most appropriate one for our application.
The research was performed in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/12).

### Decision
We decided on using **Node.js**.

### Consequences

- ✅ JavaScript, unified language.
- ✅ Part of the initial template.
- ✅ Industry standard.
- ✅ Plenty of good documentation sources and guides.
- ✅ Some members have experience with this technology. One of them with plenty
- ✅ Could support TypeScript.
- ❌ No type-checking.
- ❌ Slow for CPU intensive tasks.
- ❌ Difficult `async` for beginners. New to some.
- ❌ Callback programming model. New to some.

## ADR-4. Deployment tech
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
The application must have deplyment tool to allow continuous automated deployment. For this task there exist several products. We should evaluate each of them and find the most appropriate one for our application.
The research was performed in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/14).

### Decision
We decided on using **Docker**.

### Consequences

- ✅ Text-based configuration.
- ✅ Industry standard.
- ✅ Part of the initial template.
- ✅ Plenty of good documentation sources and guides.
- ✅ Great desktop app which aims to facilitate local deployments.
- ✅ Some members have experience with this technology.
- ✅ Makes microservices arquitecture easy.
- ✅ Isolated containers.
- ❌ No real support for Windows, works above WSL.
- ❌ Slows down development.
- ❌ Security concerns.
- ❌ Less performant than a bare-metal deployment.

## ADR-5. Arquitectural pattern
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
There are several arquitectural patterns we could use to build the system. We should research a few and decide on the main one we will use.
The research was performed in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/17).

### Decision
We decided on using **non-pure microservices**.

### Consequences

- ✅ Isolated reusable components.
- ✅ Part of the initial template.
- ✅ Reduces incompatibilities.
- ✅ Every internal service can be easily exposed to the public through a gateway.
- ✅ Allows easy modularity.
- ✅ Prompts good design patterns.
- ✅ "Non-pure" gives us lots of flexibility.
- ❌ Introduces communication overhead.
- ❌ We are new to this arquitecture.

## ADR-6. Choosing Wikidata Query Method
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
The application needs to retrieve structured knowledge from Wikidata to generate quiz questions. Wikidata provides multiple ways to access its data, including the Wikidata API. The research was performed in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/6).

### Decision
We decided to use **SPARQL** via the Wikidata Query Service as our primary method for fetching data.

### Consequences

- ✅ Official API for WikiData.
- ✅ Flexibility and strong querying system.
- ✅ Supports complex relationships and filtering for better question generation.
- ❌ Not as simple as SQL queries.
- ❌ New language to learn.
- ❌ Querying requires optimization to avoid performance issues with large datasets.

## ADR-7. Web server framework
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
Our backend technology is **Node.js** as per [ADR-3](#adr-3-backend-tech). We should now evaluate the **different web server frameworks** available for the backend to select the most appropriate one for out application.
During the revision of the [research issue](https://github.com/Arquisoft/wichat_en1c/issues/12) in this [meeting](https://github.com/Arquisoft/wichat_en1c/wiki/Meeting-minutes#2nd---1022025), the framework to use was debated and decided upon.

### Decision
We decided on using **Express.js**.

### Consequences

- ✅ Industry standard.
- ✅ Mature with an active community.
- ✅ Easy to learn and develop.
- ✅ Performant.
- ✅ Powerful middleware.
- ✅ Plenty of modules.
- ✅ Highly flexible.
- ❌ Some team members have never used tech.
- ❌ Lacks structure and convention. Very flexible.
- ❌ Minimal, few features out-the-box.
- ❌ Powerful but complex middleware.

## ADR-8. Commit/PR/Branching strategy and naming convention
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
Since we are multiple people working on the project having a uniform commit/pr/branch format will highly increase the readability of the git history.
Also there exist several methodologies for creating branches.

We should decide upon a common **commit/PR/branch format** convention and which **branching method** we will use.

The research made for this decision is in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/4).

### Decision
- Adopting **Conventional Commits** as the format of all the commits/PRs going forward.  
  `<category>(<subsystem>): <brief summary>`
- Branching by **features**.  
  `<category>/[subsystem]/<concise-name>`

### Consequences

#### Conventional Commits

- ✅ Easy format.
- ✅ Great integration with editors/IDEs.
- ✅ Required format for some automated CD tools.
- ✅ Ensures concise, formatted and informative commits.
- ✅ Promotes shorter, more cohesive commits.
- ❌ Having to learn it.
- ❌ Thinking time before each commit.
- ❌ Choosing categories.

#### Feature branching

- ✅ Lightweight.
- ✅ Great for our use case.
- ✅ Easy development of features in parallel.
- ✅ Generally easy code reviews.
- ✅ Cohesive changes within a branch.
- ✅ Great middle point between release and task branching.
- ❌ Problems for multiple people working on a big feature.
- ❌ Creates a few branches.
- ❌ Requires establishing branching format guidelines.

## ADR-9. Database connection technology
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
Since some of the services need to interact with the database ([ADR-1](#adr-1-dbms-tech)), we need to use a driver for Node.js ([ADR-3](#adr-3-backend-tech)) which will help us do that.
There are several alternatives: 
- MongoDB's official driver
- Mongoose
- Prisma

### Decision
We decided to use **Mongoose**.

### Consequences

- ✅ Relatively simple *(low learning curve)*.
- ✅ Allows defining "in-code" schemas. Which helps with IDE typings.
- ✅ Powerful: middleware, virtual, methods.
- ✅ Flexible. More than Prisma.
- ✅ Great support. Supports MongoDB in single instance, Prisma did not.
- ✅ Less complex schema system than Prisma.
- ❌ Documentation a bit confusing and dense.
- ❌ Schemas are a bit cumbersome.
- ❌ Prisma has better typings.

## ADR-10. Proxy technology
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
The gateway needs to forward requests from the Internet to the other microservices and the responses from the microservices to the clients.
We have several options:
- Implement our own.
- Use `http-proxy`.
- Use `http-proxy-middleware`.

### Decision
We decided to use **`http-proxy-middleware`**.

### Consequences

- ✅ Mature.
- ✅ Easy.
- ✅ Provides standarized proxy responses.
- ✅ Simple/Concise configuration.
- ✅ Provides an EventEmitter.
- ✅ Secure out-of-the-box.
- ✅ It's just middleware, great compatibility with Express and other middlewares.
- ✅ Very configurable.
- ❌ We don't have the whole control.
- ❌ It's a wrapper for another package, double dependency.
- ❌ Uses HttpServer instead of Express under-the-hood.

## ADR-11. Web-client technology
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
We need a HTTP client for Node.js ([ADR-3](#adr-3-backend-tech)) to make HTTP requests.
There are several options:
- Native `fetch`.
- `axios`.
- `superagent`.

### Decision
We chose `axios` as our HTTP client.

### Consequences

- ✅ Mature.
- ✅ Easy.
- ✅ Throws errors when requests fail.
- ✅ Part of the initial skeleton.
- ✅ Very configurable.
- ✅ More features than others.
- ❌ External library.
- ❌ A bit heavy in size.

## ADR-12. Logger tech
- [ ] ❓ Proposed
- [x] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
We need a logger for extended observability( error tracking and debugging, performance monitoring etc.) for our application.
There are several options:
- `winston`.
- `morgan`.
- `Pino`.

The research was performed in this [issue](https://github.com/Arquisoft/wichat_en1c/issues/112).

### Decision
We decided on using **Pino**.

### Consequences

- ✅ Supports Express
- ✅ Lightweight
- ✅ Minimal CPU and memory usage
- ✅ Child log support
- ✅ One of the fastest loggers
- ✅ observability
- ❌ External tools
- ❌ We have limited Customization for log levels
- ❌ relies on separate modules

---

## ADR-x. Template
- [ ] ❓ Proposed
- [ ] 🟢 Accepted
- [ ] 🔴 Rejected
- [ ] 🌱 Superseded by <ADR>
- [ ] 📛 Deprecated <reason>

### Context
What is the issue that we're seeing that is motivating this decision or change?

### Decision
What is the change that we're proposing and/or doing?

### Consequences

- ✅ Pro.
- ❌ Con.
