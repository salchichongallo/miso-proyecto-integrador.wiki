# Ramas
|Nombre rama | Propósito |
|------------|-----------|
| main |Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios realizados al código. |
| hotfix | Solucionar cambios en caliente provenientes de incidentes o bugs que surjan en producción, usualmente se crean ramas hotfix a partir de la rama main. |
| release | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.|
| develop | Rama de integración de las features/funcionalidades desarrolladas, esta rama se integra a la main luego de completar las features. |
| feature | Ramas temporales para desarrollar nuevas características (Historias de usuario), representa una funcionalidad aisladas, se crean a partir de las ramas de desarrollo. |

# Flujo
<img width="887" height="761" alt="image" src="https://github.com/user-attachments/assets/60247365-e08d-4924-8112-52823a58924a" />

# Acuerdos
| Acción | Quién | Cuando | Dónde | 
|------------|-----------|---------|-------|
| Actualizar rama principal con los últimos cambios |Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios realizados al código previamente en las ramas features y mezclados a la rama desarrollo. | Al finalizar el desarrollo de una funcionalidad en la rama feature y luego de mezclarlas en la rama desarrollo.| Rama main local.|
| Solucionar conflictos. |Integrante del equipo de desarrollo. | Al actualizar los cambios desde repositorio remoto y recibir una notificación de conflicto en el repositorio local.| Rama main local.|
|Creación de ramas HU a partir de rama desarrollo|Integrante del equipo de desarrollo.|Cuando se asigna una historia de usuario|rama HU|
|Actualización constante con develop|Integrante del equipo de desarrollo|Antes de iniciar una feature (rama HU) y al finalizarla, por buena cultura del equipo y buenas prácticas siempre actualizarse con develop (git pull origin develop) |rama HU|