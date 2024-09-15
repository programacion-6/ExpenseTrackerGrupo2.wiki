### Roles

Lead - José Luis Terán

DevOps - Salet Gutierrez

Developers: 
- Gabriela Garcia
- Salet Gutierrez
- Alex Paca
- José Luis Terán

***

### DOR

- Each US must have its unique ID.
- Each US must have its descriptive and short or summarized title.
- Each US must have its acceptance criteria.
- US must have functionality.
- Approval of the whole team.

***

### DOD

- User Stories must not have any associated bugs.
- User Stories must be approved by two reviewers.
- Each U.S. related to an endpoint should be documented by the developer working on.
- Unit tests?? TBD

***

### Workflow - Gitflow
 
En cuanto a la política de ramas en el desarrollo del proyecto:

**Main:** Es la rama principal del proyecto y contiene el código de producción. Nunca se trabaja directamente en esta rama, excepto para hotfixes (correcciones urgentes).

**Develop:** Es la rama de desarrollo principal. Tampoco se trabaja directamente en ella. Todas las ramas de feature se crean a partir de esta rama. 

**Feature:** Son ramas donde se trabaja normalmente en las nuevas características. Se crean a partir de la rama develop.

**Hotfix:** Se usan para corregir errores críticos en la producción. Se crean desde main y se fusionan tanto con main como con develop para implementar el hotfix en producción y mantenerlo disponible para nuevos desarrollos.

***

Las ramas principales son:

**Main:** Contiene el código de producción y se fusiona con el código de desarrollo a través de Develop.

**Develop:** Contiene código de preproducción y recibe las integraciones de las features cuando están completadas.


Durante el ciclo de desarrollo se utilizan varios tipos de ramas:

**Feature:** Para cada tarea se crea una nueva rama que parte de develop.

**Hotfix:** Rama para corregir incidencias críticas en producción, parte de main.

***

**GIT FLOW APP**

![image](https://github.com/user-attachments/assets/da4a6411-381a-4e34-99fc-1e33f26f7e3c)


***

**LINKS**
- [Metodologia](https://docs.google.com/document/d/10qlJdG6Cl6jkuuCy3UOTq9M3eFkJzDfJ7K8IH_a32wg/edit?usp=sharing)
