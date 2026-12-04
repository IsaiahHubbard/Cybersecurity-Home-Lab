> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# Cortex login issue — final visible screenshots (December 4, 2026)

The Cortex web UI was reached in Kali and through Windows SSH forwarding. Its first access screen asked to update the database, followed by a `Create administrator account` form with login `ihadmin`. On clicking Create, the user initially reported no response. Firefox Developer Tools showed `POST https://10.10.30.50/api/user` requests with the `Transferred` column marked `Blocked`. Later, the application showed a login page, but the login button also failed to complete, with `POST /api/login` requests marked `Blocked`.

### Visual evidence

![Cortex administrator form](../screenshots/evidence-20261204-134514.webp)
![First network inspection](../screenshots/evidence-20261204-134725.webp)
![Blocked POST user requests](../screenshots/evidence-20261204-134839.webp)
![Cortex login page](../screenshots/evidence-20261204-134931.webp)
![Login request inspection](../screenshots/evidence-20261204-135018.webp)
![Blocked login requests](../screenshots/evidence-20261204-135126.webp)

### What is and is not established

- **Established:** The browser rendered both forms and generated POST requests. Firefox displayed **Blocked** for multiple XHRs.
- **Not established:** Whether DevTools specifically, a browser add-on, certificate policy, an authentication/API error or another blocking mechanism caused it. The screenshots do not prove a successful admin login.
- **Next diagnostic when needed:** Open Firefox Console, hover/click the blocked request for its blocking reason, test with request blocking disabled and extensions off on an authorized browser, then inspect recent Cortex logs using `sudo docker compose logs --since 5m cortex` from the Cortex project folder. Avoid exposing request payloads or cookies.
- **Do not reset Elasticsearch or redeploy the entire stack based only on a blocked browser request.**
