## 2024-12-29 - @cupoftwee, @gabrielmtn, & @HardwarePunk - Playtest & Update Notes
@cupoftwee fixed some issues w/ the background css & improved doomsday clock click handling pre-session & redeployed. Session went smoothly, noted feedback of needing scene leading character tracking in the dashboard (IE visual indicator for scene lead player character that GM can click through). 

@cupoftwee & @HardwarePunk reviewed backend architecture approach, decided on ditching Bun in favor of Flask; Bun's primary benefit of a unified stack was absolutely negated by our shared desire to do a kubernetes-based approach to deployment & dev-ops (cheap for frontend to call a microservice's API in the same cluster), and Python/Flask much more proven tech and more useful for us both professionally. 

Plan for this week is to try and spin up a rough proof of concept for the api service that can handle auth & persisting storage, which should unblock development of main mvp features. @HardwarePunk also will be setting up an email server in order to facilitate email-based auth flows. @cupoftwee secured domains for the mail service. @cupoftwee will try and do a high-fantasy theme &|| theme switching basic proof of concept in the demo dashboard for upcoming game, Hobbes Heist.


## 2024-12-21 - @cupoftwee, @gabrielmtn, & @HardwarePunk - GM Dashboard Prototype & Playtest Session
Participants worked together over Discord call to review features and make fastest version of GM Dashboard that still provided value. @cupoftwee took care of scaffolding out app structure & dashboard layout engine, @gabrielmtn developed all individual dashboard widgets in typescript/react/shadcn/ui, @HardwarePunk served as product stakeholder as the GM in residence. Over 2.5hrs, we managed to create a fairly effective dashboard.

Dashboard link: [ficklefatesvtt-demo.netlify.app](https://ficklefatesvtt-demo.netlify.app/)
Dashboard source: [Fickle-Fates-Gaming-Club/fickle-fates-dashboard-demo | Github.com](https://github.com/Fickle-Fates-Gaming-Club/fickle-fates-dashboard-demo/)


## 2024-12-11 - @cupoftwee & @gabrielmtn - Onboarding & Frontend Architecture Review
General agreement for proposed frontend approach; reviewed mvp features to ensure necessity. Followup meeting before holidays to prototype client-only GM dashboard. Homework: We both need to play around w/ bun


## 2024-12-10 - @cupoftwee & @HardwarePunk - Onboarding & Network Architecture Review
@HardwarePunk advises to split API & frontend for best long-term scaling & performance; @cupoftwee wanted to keep application simple to start, but agreed that we should end up where @HardwarePunk suggested. Agreed course of action is to scaffold out running locally w/ bun first, then containerize app in parallel with development & design efforts. To start, Bun will be only local dependency, eventually will need to run kubernetes/k3 locally in order to more accurately test between frontend, backend, and data cluster. 

*Tomorrow - Onboarding of @gabrielmtn & Frontend Architecture Review* - Plan is to scaffold out repo w/ Bun.sh & tailwindcss, get basic serverside react rendering + tailwind handling so @gabrielmtn can go off and build frontend, have him tell me what data he needs, I build out mock APIs using faker.js, then connect to data layer.
