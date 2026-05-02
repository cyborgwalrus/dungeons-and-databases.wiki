# Analysis and reflection

## Student name

Matias Björklund

---

## Future Work

I like the state that the API ended up in. The API and database design was iterated on extensively, trying to make it intuitive to use and maximize cacheability.

Hypermedia links were added late in development to the API, and the client could have been made much simpler had it been designed from the ground up to take advantage of the hypermedia links.

The current deployment has too many different configurations that need to work in multiple environments. Local development with hot reload has one Docker Compose configuration, the integration test in CI/CD pipeline has another Docker Compose configuration, and the cloud deployment has yet another completely separate Render-specific configuration.

Due to Render cloud free tier's limitations, the backend, frontend and Adminer are all running as web services, which forces them open to the internet and blocks private communication between the services. It took a lot of trial and error to smuggle the API calls from the frontend to the backend through the backend web service's HTTPS port, adding latency to the API calls due the additional network hops through the Render cloud's HTTPS load balancer. If we had picked a different free cloud provider, we could have made the backend service private by keeping only the frontend accessible directly, and possibly simplified the deployment by using a single Docker Compose configuration for both local and cloud deployments.

---

## Lessons learnt

I would have picked a different project. A browser game seemed like a fun idea at the time, but the gameplay requirements ended up being a major source of codebase changes and rewrites. Something as small as being able to drag and drop items between the inventory and the equipment screen added over 500 lines of code to the frontend Javascript and CSS stylesheets. Eventually even the AI agents were having trouble keeping the frontend from breaking or regressing when additional UI changes were made.

I have designed and implemented a CRUD API before, having been the leader of the team that designed and created the backend for the [Refhandler](https://github.com/ouspg/refhandler) project during the software project course last fall, which is why I felt that I wasn't losing much by leveraging AI agents. On the contrary, offloading the implementation grunt work left me more time and energy to focus on the higher-level design, architecture and deployment. Full-stack applications have many highly interconnected components, causing even simple changes to amplify across the whole codebase, documentation and tests. These kinds of interconnections are exactly what AI agents are good at, allowing them to quickly and reliably make the necessary changes by translating the one-to-one mappings between codebase components, tests and documentation. For example, gameplay requirements ended up making our API so large that the OpenAPI specification file was over the 1000 lines long, making it unrealistic to create or maintain by hand, while an AI agent could "translate" the codebase into the OpenAPI specification in one prompt and keep it up to date with the codebase changes.

The use of AI agents kept our development process agile, allowing us to quickly iterate on project components without being slowed down by the need to write boilerplate code or manually rewrite large sections of the codebase when gameplay changes forced major redesigns to the API and database design. A single prompt could implement a feature or make architecture-level changes, write the unit tests and hook it up into the frontend, savings days of development time. For example, we could replace our entire database model and schema validation system late in development, and quickly pivot from manual test runs and local deployment with an API gateway container to completely automated CI/CD pipeline and Render cloud deployment.

Changing the web framework from Flask to FastAPI during the planning phase could have been a better choice because we had some existing experience of FastAPI from the Refhandler project, and FastAPI's built-in OpenAPI specification generation would have replaced the need for a massive OpenAPI specification file.

---

## Comments about the project

Initial version of the API was clunky, returning many needlessly nested objects, and the database didn't have a clear split between home screen only tables and tables that are updated every turn in combat. This made the API difficult to cache, forcing a major redesign of both the database and the API.

Render cloud's lack of Docker Compose support made the deployment process more difficult because it split cloud and local deployments into two separate configurations. On the other hand, AI agents were useful when we first moved to Render, being able to convert the existing Docker Compose file into a Render blueprint almost one-to-one.

Using Nginx in the frontend container was an easy way to serve the static files at first, but once additional routing to the backend dashboard and Adminer was added, the configuration became complex, error-prone and difficult to maintain. The problem became worse when we moved to Render cloud because the Nginx configuration had to be split into two separate configurations, one for localhost routing and one for Render cloud routing.

---

## Comments about the course

The project and exercise side of the course were good, theory portion could be improved by splitting the massive stack of lecture slides into smaller, more focused lectures. The project-heavy nature of the course was informative as whole, but the project requirements and scope were dauting at first.

The Wiki writing felt unnecessary and overlapped too much with the code documentation requirements, doubling the writing workload because everything had to documented in two places in two different formats.