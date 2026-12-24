---
title: Política de privacidad del diario de presión arterial
lang: es
---

# Política de privacidad de Blood Pressure Diary & Report

*Esta es una traducción. Si difiere de la [versión en inglés](../privacy), prevalece la versión en inglés.*

Fecha de entrada en vigor: 2026-12-24

Esta política explica cómo Blood Pressure Diary & Report (que aparece como «Mi Presión» en tu pantalla de inicio, la «App»), creada por Stanislau Malchanau («nosotros»), trata tu información. En resumen: **no recopilamos, no vendemos ni compartimos tus datos personales. Tus mediciones se quedan en tu iPhone, y en la app Salud de Apple si la conectas. Ningún número de presión arterial o de pulso se nos envía jamás a nosotros, a nuestro servicio de análisis ni a nadie más. La App no mide la presión arterial, no es un dispositivo médico y no da consejos médicos.**

## 1. Datos que guarda la App

La App guarda en tu dispositivo:

- tus mediciones: los números de la sistólica y la diastólica, el pulso, la fecha, la hora y la zona horaria, el brazo, tu posición, si el tensiómetro mostró un pulso irregular y de dónde vino la medición (escrita, leída de la pantalla de tu tensiómetro o tomada de Salud, con el nombre de la app que la escribió allí);
- lo que añades a una sesión: mañana, día o noche, antes o después de un medicamento, una nota;
- tus planes de medición (por ejemplo, 7 días, mañana y noche) y cuánto llevas de ellos;
- lo que indicas en Ajustes: a qué hora te levantas y te acuestas, tu brazo y tu posición habituales, la meta que te dio tu médico, los nombres de tus medicamentos, tus recordatorios, la escala de referencia, el tamaño del texto, el sonido y la vibración, el bloqueo con Face ID;
- tu nombre, solo si lo escribes para el encabezado del informe;
- tus respuestas a las preguntas del primer inicio.

Las mediciones eliminadas esperan 30 días en «Eliminadas» para que puedas recuperarlas.

Muchas leyes consideran estos registros datos de salud. Nunca salen de tu dispositivo, salvo hacia los lugares que tú eliges: la app Salud (sección 2) y un archivo que envías (sección 8). No tenemos servidores que reciban tus mediciones, no tenemos acceso a ellas y la App nunca las envía a un servicio de IA en línea.

## 2. La app Salud de Apple

Conectar Salud es opcional: el diario funciona sin ella. Si lo permites, la App:

- escribe en Salud la presión arterial y el pulso de cada medición que añades en la App;
- lee de Salud la presión arterial y el pulso, para que las mediciones de la app de tu tensiómetro (por ejemplo, OMRON connect o Withings) entren en el diario; puede activarse en segundo plano cuando llega una medición nueva;
- lee tus pasos y tu sueño, solo si pides compararlos con tus mediciones en la página Observaciones;
- lee si el Apple Watch te ha enviado una notificación sobre una posible hipertensión, para poder ofrecerte una semana de mediciones en casa que mostrar a tu médico.

Lo que la App lee de Salud se queda en tu iPhone. Los datos de salud nunca se usan para publicidad ni marketing, nunca se venden, nunca se envían a nuestro servicio de análisis de uso (sección 6), la App nunca los guarda en iCloud (sección 3) y nunca se comparten con nadie. Salud guarda y sincroniza sus propios datos conforme a la Política de privacidad de Apple (https://www.apple.com/legal/privacy/). Puedes cambiar en cualquier momento lo que la App puede leer y escribir en Ajustes de iOS («Configuración» en Latinoamérica) > Privacidad y seguridad > Salud > Mi Presión, o en la app Salud.

## 3. iCloud

Si has iniciado sesión en iCloud, la App puede sincronizar aquellos de sus ajustes que no dicen nada sobre tu presión arterial (como las horas de levantarte y acostarte, el modo de los recordatorios y tu brazo habitual) mediante CloudKit de Apple, en la base de datos privada de tu propia cuenta de iCloud, para que estén también en otro iPhone. La App nunca guarda en iCloud tus mediciones, tus notas, tus medicamentos ni la meta de tu médico; en un iPhone nuevo, las mediciones vuelven desde Salud, que las lleva por sí misma de un dispositivo tuyo a otro. No podemos ver ni leer tus datos de iCloud. Cuando cambia un ajuste, el servicio de notificaciones push de Apple puede activar la App para que recoja el cambio; esa notificación no lleva ningún dato tuyo. La copia de seguridad en iCloud de tu propio iPhone también puede incluir los datos de la App, según las condiciones de Apple.

## 4. Notificaciones, widgets y Actividades en vivo

Los recordatorios para medir se programan en tu iPhone, y solo si permites las notificaciones. No contienen números. Los widgets leen los datos de la App en tu dispositivo; en la pantalla bloqueada ocultan los números hasta que se desbloquea el iPhone.

Si activas la Actividad en vivo para las mañanas y las noches de tu plan de medición, aparece en la pantalla bloqueada a esa hora aunque la App no esté abierta. Para ello, la App envía a nuestro pequeño servidor de retransmisión el token push de Apple para iniciar la Actividad en vivo, las horas que elegiste y tu zona horaria. No se envía la presión arterial, el pulso, el nombre, el correo, la cuenta ni ningún identificador del dispositivo. A esa hora, el servidor pide al servicio push de Apple que inicie la Actividad en vivo en tu iPhone. El servidor conserva el token y el horario solo mientras esta Actividad en vivo está activada y los elimina cuando la desactivas. El servidor funciona en Cloudflare Workers; como cualquier servicio de internet, Cloudflare ve la dirección IP de una solicitud mientras la entrega y puede conservar por poco tiempo registros técnicos por seguridad y fiabilidad, conforme a su propia política de privacidad (https://www.cloudflare.com/privacypolicy/); nosotros no guardamos esa dirección. Si desactivas las Actividades en vivo de la App en los ajustes de iOS, no se envía nada.

Si sales de la App durante la pausa entre dos mediciones, una cuenta atrás se queda en la pantalla bloqueada. Para actualizarla y quitarla a tiempo, la App envía al mismo servidor el token push de esa cuenta atrás, la frase de la jirafa y la hora en que termina; el servidor los elimina justo después. Los números que acabas de anotar no salen de tu iPhone. Si desactivas los recordatorios en la App, se desactivan las dos Actividades en vivo.

## 5. Compras

Apple vende y procesa las suscripciones a través del App Store. No recibimos tus datos de pago. Apple indica a la App si tu suscripción está activa, qué plan elegiste y su precio, si la renovación está activada y si hay una oferta disponible para tu cuenta de Apple. Apple también indica a nuestro servidor de retransmisión cuándo una suscripción se renueva, se cancela, termina o se reembolsa; lo usamos solo como estadística. La sección 6 explica qué parte de ello va a nuestro servicio de análisis de uso.

## 6. Análisis de uso e informes de fallos

Para saber qué funciones ayudan y dónde estorba la App, la App envía señales de uso anónimas a TelemetryDeck, un servicio de análisis de TelemetryDeck GmbH (Augsburgo, Alemania) con servidores en la UE. Aparte del motor de código abierto Godot, que dibuja el mundo de la jirafa y no envía nada, su código es el único de la App que no procede de Apple ni de nosotros.

Una señal nombra una acción en la App: por ejemplo, que se completó un paso del primer inicio, qué te molestó en otras apps de diario (de una lista, como «anuncios» o «registros perdidos»), qué plan de medición se empezó, si se activaron los recordatorios y Salud, que se añadió una medición en la App (solo cómo: escrita o leída de la pantalla del tensiómetro), que se abrió un panel o se compartió un informe, que se mostró la pantalla de suscripción o una oferta, que se eligió un plan o que una suscripción empezó, se renovó, se restauró, terminó o se reembolsó, que la App pidió una valoración o, como un código de error breve, que algo no funcionó, por ejemplo que el App Store no respondió. Va acompañada de una marca de tiempo redondeada a la hora y de datos técnicos generales: las versiones de la App y de iOS, el modelo del dispositivo, el idioma, la región y la zona horaria, y ajustes de pantalla y accesibilidad como el modo oscuro o el tamaño del texto. Cuando una suscripción empieza o se renueva, su señal incluye además el plan, su precio convertido a dólares estadounidenses, la moneda y el país de tu App Store, para que podamos ver qué planes elige la gente.

Una señal nunca contiene tu presión arterial, tu pulso, los promedios, la meta de tu médico, tus medicamentos, tus notas, por qué llevas el diario, nada que la App lea de Salud, tu nombre, tu correo electrónico, tu cuenta de Apple ni tu ubicación. Tu instalación solo se identifica con un identificador aleatorio al que la App añade una sal y aplica una función hash antes de enviarlo, de modo que las señales no pueden vincularse contigo ni seguirse entre apps. TelemetryDeck no guarda direcciones IP y no usa cookies. Miramos estas señales solo como estadísticas para mejorar la App; no las vendemos, no las compartimos con anunciantes ni las usamos para rastrearte. La App no contiene código de publicidad ni de rastreo y no te rastrea en otras apps ni sitios web.

Aparte, si decides compartir análisis con los desarrolladores de apps en Ajustes de iOS («Configuración» en Latinoamérica) > Privacidad y seguridad > Análisis y mejoras, Apple puede facilitarnos estadísticas de uso e informes de fallos agregados y anónimos. No te identifican.

## 7. Game Center

Si has iniciado sesión en Game Center, los logros por llevar el diario con regularidad y por terminar planes de medición se comunican a Game Center de Apple con tu cuenta de Game Center y se tratan conforme a la Política de privacidad de Apple. Un logro solo dice que se alcanzó un hito; no se envía la presión arterial ni el pulso, y no hay tablas de clasificación. No recibimos tu identidad de Game Center.

## 8. La cámara, Face ID y los archivos que envías

- **Cámara.** Si decides leer los números de la pantalla de tu tensiómetro, la imagen se procesa en tu iPhone, solo en la memoria. Nunca se guarda, nunca se añade a Fotos y nunca se envía a ningún sitio.
- **Face ID o Touch ID.** Si bloqueas el diario, es iOS quien comprueba tu identidad y solo le dice a la App sí o no. La App nunca recibe los datos de tu rostro ni de tu huella.
- **El informe.** El PDF para tu médico y la tabla CSV se crean en tu dispositivo y van solo a donde tú los envíes con el menú de compartir. Contienen las mediciones, las horas, los detalles, las notas, los medicamentos y la meta del periodo que elijas, y tu nombre si lo escribiste, así que compártelos solo con personas de confianza.

## 9. Información de salud

La App es un diario para los números de tu propio tensiómetro y un informe para tu médico. **El iPhone no mide la presión arterial, y la App tampoco.** La App no pone a tus mediciones etiquetas como «alta» o «etapa 1». Los promedios son simple aritmética. La página sobre cómo leen los médicos los números de casa muestra escalas de referencia publicadas (la Asociación Americana del Corazón, la Sociedad Europea de Cardiología, la Sociedad Japonesa de Hipertensión), y Observaciones describe lo que se ve en tus registros junto a investigaciones publicadas; ambas son información general, no un juicio sobre ti. La App no es un dispositivo médico, no diagnostica, trata ni previene ninguna afección y no da consejos médicos. Habla siempre con un médico sobre tu presión arterial y tus medicamentos.

## 10. Lo que la App no hace

La App no lee tu ubicación, tus contactos, tu fototeca ni tu micrófono, y no tiene cuenta, inicio de sesión, publicidad, chat ni muro público.

## 11. Menores

La App no está dirigida a menores de 13 años y no recopila a sabiendas información personal de nadie, incluidos los menores de 13 años (o de la edad equivalente en tu país). Todo lo que una persona introduce se queda en su dispositivo y en su propia app Salud.

## 12. Conservación y eliminación de datos

Los datos se conservan mientras tú los guardes. Puedes eliminar una medición en la App en cualquier momento; espera 30 días en «Eliminadas» y después desaparece de la App. Una medición que la App escribió en Salud se elimina allí en el mismo momento (y se vuelve a escribir si la recuperas); una medición de otra app se puede ocultar en el diario y eliminar en la app Salud. Puedes eliminar todo lo que guarda la App eliminando la App, y sus ajustes en iCloud en Ajustes de iOS («Configuración» en Latinoamérica) > [tu nombre] > iCloud > Almacenamiento > Mi Presión. Como no tenemos ninguna copia, no nos queda nada más que eliminar. Las señales de uso son anónimas y no pueden asociarse contigo, y nuestro servidor de retransmisión no conserva ningún horario de la Actividad en vivo una vez que la desactivas, así que no existe en ninguno de los dos casos un registro personal que consultar o eliminar.

## 13. Tus derechos

Según dónde vivas (por ejemplo, en virtud del RGPD en la UE, el UK GDPR, la CCPA/CPRA en California, la ley My Health My Data de Washington, la APPI en Japón, la PIPA en Corea o la LGPD en Brasil), puedes tener derecho a acceder a tus datos personales, corregirlos, eliminarlos o portarlos, y a oponerte a su tratamiento o limitarlo. Como no tenemos tus datos, puedes ejercer estos derechos directamente en tu dispositivo, en Salud y en iCloud como se describe arriba; el archivo CSV y la exportación propia de Salud te dan tus mediciones. También puedes escribirnos con cualquier solicitud o pregunta, y puedes presentar una reclamación ante la autoridad de protección de datos de tu país.

No vendemos ni compartimos información personal según la definición de la CCPA/CPRA, y no vendemos datos de salud de los consumidores.

## 14. Cambios

Si esta política cambia, actualizaremos la fecha de entrada en vigor de arriba y, si los cambios son importantes, te lo diremos en la App.

## 15. Contacto

Stanislau Malchanau, Bielorrusia
Correo electrónico: 7tam.official@gmail.com
