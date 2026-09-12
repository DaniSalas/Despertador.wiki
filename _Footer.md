**Despertador Android**
Aplicación de despertador desarrollada en Kotlin, diseñada para evitar olvidos en días festivos o vacaciones.
Permite crear múltiples alarmas, elegir sonidos personalizados y configurar los días en los que cada alarma debe sonar… y también los días en los que NO debe sonar.

⭐ Características principales

Alarmas ilimitadas

Selección de días de la semana

Días excluidos por alarma (festivos, vacaciones, días especiales)

Sonidos y música personalizada

Interfaz clara y sencilla

Evita olvidarte de reactivar la alarma después de un festivo

🎯 Objetivo

Resolver el problema habitual de las apps de alarma tradicionales:

“Desactivo la alarma porque mañana es festivo… y me olvido de volver a activarla.”

Con esta app puedes programar todos tus festivos y vacaciones sin tocar la configuración semanal.

🟦 2. Instalación
Instalación del proyecto
Requisitos
Android Studio (versión reciente)

SDK de Android configurado

Kotlin habilitado

Pasos
Clona el repositorio:

Codi
git clone https://github.com/DaniSalas/Despertador.git
Abre el proyecto en Android Studio.

Espera a que Gradle sincronice.

Ejecuta la app en un dispositivo físico o emulador.

🟦 3. Uso de la aplicación
Pantalla principal
La pantalla principal muestra la lista de alarmas creadas.
Desde aquí puedes:

Activar o desactivar alarmas

Editarlas

Crear nuevas alarmas

Ver rápidamente qué días están excluidos

Crear una alarma
Pulsa el botón “+”

Selecciona la hora

Elige los días de la semana

Configura los días excluidos

Selecciona el sonido

Guarda la alarma

🟦 4. Gestión de alarmas
Alarmas ilimitadas
Puedes crear tantas alarmas como necesites:

Trabajo

Fines de semana

Gimnasio

Recordatorios

Rutinas diarias

Activación y desactivación
Cada alarma se puede activar o desactivar sin perder su configuración.

Edición
Puedes modificar cualquier parámetro en cualquier momento.

🟦 5. Días excluidos
¿Qué son los días excluidos?
Son días en los que esa alarma no debe sonar, aunque esté programada para ese día de la semana.

Ejemplos:

Festivos nacionales

Vacaciones

Puentes

Días libres

Cambios de turno

Eventos especiales

¿Por qué es útil?
Evita tener que desactivar la alarma manualmente y reduce el riesgo de olvidarte de volver a activarla.

Cómo configurarlos
En la edición de la alarma, abre “Días excluidos”

Selecciona los días en el calendario

Guarda los cambios

🟦 6. Sonidos y música
Selección de sonido
Puedes elegir:

Tonos del sistema

Canciones del dispositivo

Sonidos personalizados

Recomendaciones
Usa sonidos fuertes para días laborales

Usa música suave para fines de semana

Evita tonos demasiado cortos

🟦 7. Arquitectura interna
(Si quieres, puedo adaptarlo exactamente a tu código. Aquí tienes una versión estándar.)

Tecnologías utilizadas
Kotlin

Android Studio

ViewModel / LiveData

RecyclerView

AlarmManager / WorkManager

Notificaciones del sistema

Estructura del proyecto
/ui → Actividades y fragmentos

/viewmodel → Lógica de presentación

/model → Datos de alarmas

/repository → Gestión de almacenamiento

/utils → Funciones auxiliares

Funcionamiento de las alarmas
Se programan con AlarmManager

Se gestionan mediante PendingIntent

Los días excluidos se comprueban antes de disparar la alarma

Las notificaciones se lanzan con NotificationManager

🟦 8. FAQ
¿Qué pasa si excluyo un día que ya ha pasado?
Nada. La app simplemente lo ignora.

¿Puedo excluir días repetidos cada año?
Sí, puedes añadirlos manualmente.
Si quieres, puedo ayudarte a implementar exclusiones recurrentes.

¿Qué pasa si tengo dos alarmas a la misma hora?
Ambas sonarán, salvo que alguna tenga ese día excluido.

¿La app funciona sin conexión?
Sí, completamente.