# Assurance

A case-management application for insurance staff. The React dashboard organizes member records and dossiers. Its Spring Boot API accepts new cases, records approval or refusal, and retrieves the associated PDF.

## Follow a case through the code

| Area | Implementation |
| --- | --- |
| Member records and case queues | The dashboard includes member forms, lists, and views for cases at different stages. [React views](FrontEnd/src/views/dashboard/) |
| Case decisions | The controller handles submissions, status changes and document retrieval. [Dossier controller](Backend/src/main/java/com/project/democrud/UserController/HandleCont.java) |
| Persistence and tests | Spring Data JPA connects the backend to MySQL. The controller tests use JUnit and Mockito. [Maven configuration](Backend/pom.xml) · [Backend tests](Backend/src/test/java/com/project/democrud/) |

Each application has its own container build. [Backend Dockerfile](Backend/Dockerfile) · [Frontend Dockerfile](FrontEnd/Dockerfile)

<details>
<summary>Interface screenshots</summary>

![Assurance interface, view 1](https://github.com/ikhlas1936/Assurance/assets/129891260/7383d069-cb44-425b-9ad6-3b37fe2ad595)

![Assurance interface, view 2](https://github.com/ikhlas1936/Assurance/assets/129891260/ca25264a-3eb6-4bfa-8bf7-df28ef880f7c)

![Assurance interface, view 3](https://github.com/ikhlas1936/Assurance/assets/129891260/f9561e0b-fb6b-4130-8bb8-7e251665e4c8)

![Assurance interface, view 4](https://github.com/ikhlas1936/Assurance/assets/129891260/378b99b9-1e43-4543-83f5-bfb03af6a52e)

![Assurance interface, view 5](https://github.com/ikhlas1936/Assurance/assets/129891260/fe7f449f-d4df-471c-b0a6-426db6b81419)

![Assurance interface, view 6](https://github.com/ikhlas1936/Assurance/assets/129891260/28829154-b70b-4026-96b1-9187f5436f69)

![Assurance interface, view 7](https://github.com/ikhlas1936/Assurance/assets/129891260/ee3d9229-59af-493b-8d91-e23e02f6e9a8)

</details>
