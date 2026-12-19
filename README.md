# Xiangting Yan

I'm a Computer Science and Engineering senior at **The Ohio State University**, specializing in Information and Computation Assurance. I graduate in **May 2027** and am looking for security engineering and threat detection roles, with a focus on cloud and AI systems.

## CSE 3901 Final Project — Split the Bill

*The Ohio State University · Fall 2026 · Team project · Private repository*

Our team built a **Ruby on Rails** app for tracking trips and splitting shared expenses. I worked on authentication, access control and input validation.

- **Authentication and permissions** — I set up Devise and built trip and participant management. Only trip members can view a trip, and only its creator can edit it or manage members.
- **Access testing** — I checked those permissions with three accounts representing the creator, a participant and a nonmember.
- **Expense validation** — I fixed a bug that showed a green check for zero or negative shares even though the server rejected them.

## How I investigate software behavior

- **Application testing · [AutoVR-PC](https://github.com/JacksonCSE168/autovr-pc)** — Can two buttons that share a callback be tested independently? I used Frida to trigger Unity events on Windows and verified four workflows by checking the resulting application state.
- **Threat detection · Dragos Industrial Cybersecurity CTF** — In a simulated incident, I identified a Windows scheduled task associated with an outbound HTTP POST at 03:17. I also used Wireshark to trace SMB authentication and inspect BACnet/IP traffic.
- **Model reliability · NTRUS AI** — During my software engineering internship, I investigated unexpected language model outputs by examining neuron activation patterns. I also optimized a tokenization pipeline that processed billions of tokens.

## More projects

| Project | What I worked on | Stack |
| --- | --- | --- |
| [Robot Rental Management System](https://github.com/JacksonCSE168/Robot-Rental-Management-System) | Rental and return workflows, delivery scheduling and SQL reports on equipment usage | Java, SQLite |
| [OSU Hackathon](https://github.com/JacksonCSE168/OSU-hackathon) | Front end and database integration for a student networking prototype built with a team in 24 hours | TypeScript, Bun, PostgreSQL |

**Cloud and systems** · In my Ohio State labs, I configured a Linux VM on Google Cloud, connected over SSH and ran Hadoop and Spark in Docker.

[Connect on LinkedIn](https://www.linkedin.com/in/xiangting-yan-569258417)
