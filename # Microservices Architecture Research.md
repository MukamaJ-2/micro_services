### Software Construction Assignment

---

## The Core Idea

Think of a monolith like a Swiss Army knife; everything in one tool. Microservices is like a toolbox; separate tools, each doing one job perfectly. Break your app into small independent services, and each one can be built, updated, and scaled without touching the others.

---

## Part 1 — Netflix

Netflix learned the hard way. In 2008, a single database failure took down their **entire** platform for three days. One bug. Everything gone. That was the moment they decided the Swiss Army knife had to go.

They spent the next few years migrating to AWS and splitting their app into what is now **over 1,000 microservices** — each owned by a small team of 2–8 engineers who build it, run it, and fix it themselves.

**How it works:**

- Your device talks to an **API Gateway (Zuul)** which routes requests to the right service
- Services like Login, Recommendations, Streaming, and Billing all run independently on AWS
- The actual video reaches your screen via **Open Connect** — Netflix's own global delivery network
- A tool called **Chaos Engineering** deliberately crashes services in production to make sure the system survives real failures

Today, if the recommendations engine crashes, you still watch your show. Different services scale independently during traffic spikes. Hundreds of deployments happen daily without the whole system going down.

---

## Part 2 — Two More Companies Using Microservices

### Spotify
Spotify has a number of developersacross multiple countries all working on the same product. Without microservices, every team would be waiting on every other team to deploy anything.

Their fix: microservices, each owned by one small squad with full freedom to build, test, and ship independently. One team updates the shuffle feature — they deploy just that service. Nobody else is involved. No waiting. No risk to unrelated features.

What makes Spotify's approach unique is that each service owns its own database too — no shared data stores — which means true independence between teams.

### Uber
Uber started as a monolith built for one city. Then it scaled to hundreds of cities, added Uber Eats, and the monolith became a nightmare — one small bug could break the entire app worldwide.

They separated everything: **passenger management, driver tracking, trip coordination, and payments** each became their own service. A key insight — passengers browse for rides far more than they actually book, so the passenger service needs to handle 10x the traffic of the driver service. With microservices, they scale each one exactly as needed. A payment slowdown no longer stops anyone from booking a ride.

---

## Part 3 — Two Companies That Went Back to Monolith

### Istio — The Ironic Reversal
Istio is a tool that helps *other* companies manage their microservices. So when Istio itself ditched microservices, the tech world noticed.

Their control plane was split into five separate services: Pilot, Mixer, Citadel, Galley, and Injector. The problem? They were so tightly related that they couldn't really work independently anyway. They couldn't even use their own tool to manage themselves. Operators hated installing five separate pieces just to get Istio running.

In 2020, they merged everything into one service — **Istiod**. Simpler to install. Easier to debug. Nothing was actually lost by combining them.

> A tool that sells microservices ran better as a monolith. That says something.

### InVision — Microservices Aren't Free
InVision (a design collaboration platform) moved to microservices to let teams deploy without stepping on each other. It worked — until the services multiplied and the team stayed the same size.

Each service needed its own deployment setup, monitoring, and documentation. The same small group of engineers was now managing dozens of services. They were spending more time keeping infrastructure alive than building features. Bugs were harder to trace across service boundaries.

They started merging services back one by one. The goal wasn't to return to a broken monolith — it was to match the architecture to the actual team size. A leaner codebase meant engineers could focus on the product again.

---

**Microservices solve real problems — but they also create new ones.** The companies that succeed with them are large enough and disciplined enough to manage the complexity. The ones that struggle usually adopted the architecture before their team was ready for it.

> Architecture should follow your team's reality, not the industry's hype.
