# Analysis and reflection

## Student name
Hla Poe

---
## Future Work


I wasn't one designing the architecture but I think we managed to minimize the RESTful API from the initial design suggested by AI. For example we have fewer database models maximizing the current API endpoints. API also uses the cacheability which improves performance because less calls to API.

Hypermedia links are also implemented which acts as a navigation system. In my understanding it improves flexibility of the system since API doesn't have to know the structure of the system. It can follow the links provided.

One thing that needs improvement is the communication between frontend and backend container. The deployment is done on Render, which doesn't allow internal communication in free tier. We had to make external communication configuration between backend and frontend containers. This made the application lot slower. 

Configurations on localhost and render are not aligned. We focused more on the render side trying to make sure everything worked on that side rather than local. We had alot trouble figuring out the render configurations and decided not the mess the configurations anymore.


---

## Lessons learnt


I would code the project from the scratch and not vibecode. Vibecoding is fun until you need to fix the code itself. It adds alot of additional code and complexity to the system. It also hinders the learning alot. We also set high goals because the project is basicly vibecoded.

I still feel I managed to learn the main goals of the course. I coded most of the exercises by myself. Last coding tasks were pretty hard for myself so I had to ask a little help from AI.


---

## Comments about the project


Easy part of the project vibecoding. We managed to build features pretty quickly without any problems. This also made pivoting from structure to another easy. Hard part was fixing the vibecoded code. AI has a tendency to add additional stuff and complexity to the code. Trying to trim and figure out what code to keep was a nightmare. Fortunately, Matias was mainly keeping this nighmare away from me. 

Leveraging AI in pivoting and keeping up with the API documentation was also smart and easy. If one had to keep up with the openapi documentation, it would be impossible.

---

## Comments about the course

I think exercises were good and learned alot. The project itself, myself didn't learn much but still managed to build something.

---
