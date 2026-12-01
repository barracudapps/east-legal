# EAST — Política de privacidad

_Última actualización: 1 de diciembre de 2026_

Esta política explica cómo se tratan los datos personales cuando usted utiliza
la aplicación EAST (Android, iOS, macOS, Windows, Linux) y sus servicios
relacionados. Se aplica a todas las personas que utilizan EAST: los
**Aventureros** (jugadores) y las **Esfinges** (creadores adultos verificados
que publican enigmas).

Hemos intentado que sea breve y concreta. Si algo no le resulta claro,
escríbanos a **contact@barracudapps.com**.

## 1. Quién es responsable de sus datos

El responsable del tratamiento es:

**Barracud'Apps SRL**
Place de l'Université 16/404, 1348 Louvain-la-Neuve, Bélgica
Número de empresa / NIF-IVA: BE0713756187
Contacto (privacidad y soporte): contact@barracudapps.com

Barracud'Apps SRL no ha designado un Delegado de Protección de Datos porque no
está obligada a ello; el contacto de privacidad indicado atiende todas las
solicitudes.

## 2. Qué datos recogemos

| Categoría | Datos | Origen | Afectados |
|---|---|---|---|
| Cuenta | Dirección de correo electrónico, contraseña (almacenada únicamente como hash por Firebase Authentication), identificador técnico, nombre visible, avatar opcional, idioma, país, confirmación de que es mayor de edad (su fecha de nacimiento no se conserva) | Usted | Todos |
| Cuenta de invitado | Un identificador técnico, la confirmación de que es mayor de edad y su país (su fecha de nacimiento no se conserva), si juega sin crear una cuenta | Generado | Invitados |
| Juego | Enigmas iniciados y resueltos, etapa actual, número y hora de los intentos, pistas desbloqueadas, forma de acceso (gratuito, anuncio, pase, compra), victorias, enigmas favoritos, valoraciones que da, su código de invitación y los amigos que se registraron con él | Generados por su uso | Aventureros |
| Respuestas | Las respuestas de texto y los códigos que envía. La aplicación solo envía una huella (hash) de cada respuesta, que nuestra base de datos compara con las huellas almacenadas de las respuestas esperadas; la respuesta que usted escribió no se conserva | Usted | Aventureros |
| **Ubicación precisa** | La posición GPS de su dispositivo, **solo mientras juega una etapa geolocalizada**, para comprobar si ha llegado a la zona objetivo | Su dispositivo, con su permiso | Aventureros que juegan enigmas sobre el terreno |
| Contenidos | Enigmas, etapas, imágenes, descripciones de premios, zonas en el mapa, mensajes al soporte, denuncias de contenidos | Usted | Principalmente Esfinges |
| Documentos de identidad | Fotos de un documento de identidad (anverso y, si es necesario, reverso) y un selfi. **Se eliminan en cuanto un administrador ha tomado una decisión** (véase la sección 2.2) | Usted | Personas que solicitan convertirse en Esfinge |
| Resultado de la verificación de identidad | Estado (pendiente, verificado, rechazado, menor de edad), país y, si lo indica, región, fecha de nacimiento, fechas de la solicitud y de la revisión, administrador que la revisó, nota de revisión | Usted, generados | Personas que solicitan convertirse en Esfinge |
| Pagos y datos fiscales | Nombre del titular e IBAN de su cuenta bancaria, si se han comprobado, saldo y ganancias, solicitudes de pago y transferencias realizadas; y, si se aplica la normativa europea DAC7, los datos que debemos comunicar (nombre, dirección, fecha de nacimiento, número de identificación fiscal, identificador de la cuenta bancaria, ingresos y comisiones por trimestre), que le solicitamos a usted | Usted, generados | Esfinges que reciben pagos |
| Compras | Producto comprado, precio, moneda, país de su cuenta de la tienda, fecha, referencia de la transacción en la tienda y el recibo o token de compra emitido por la tienda, estado de la verificación y del reembolso. Los datos de las tarjetas los gestionan Apple o Google y nunca llegan a nosotros. | Tiendas, su dispositivo | Compradores (Android, iOS, macOS) |
| Registro de ingresos | Asientos contables de cada evento de ingreso (tarifa de publicación, visualización de anuncio, pase, paquete de pistas, pago, reembolso), calculados una vez al mes y vinculados a un enigma y a identificadores de usuario | Generados | Quien genere ingresos |
| Publicidad | Identificador publicitario (solo se usa para anuncios personalizados si usted los ha aceptado y su dispositivo lo permite), identificador de instalación de Unity, dirección IP, información del dispositivo y de la aplicación, interacciones con los anuncios (visualización, reproducción completa, clics), su elección de consentimiento, su identificador técnico de usuario (para confirmar la recompensa de un vídeo visto hasta el final) | Unity Ads (Unity Technologies), su dispositivo | Usuarios de Android e iOS que ven anuncios |
| Datos técnicos y de seguridad | Dirección IP, modelo y sistema operativo del dispositivo, versión de la aplicación, registros técnicos conservados por nuestro proveedor de alojamiento | Su dispositivo, Google | Todos |

**No** vendemos sus datos personales, no elaboramos un historial de sus
desplazamientos y, a la fecha de esta actualización, no utilizamos herramientas
de analítica de terceros en la aplicación. Si eso cambiara, actualizaríamos
antes esta política.

### 2.1 La ubicación en detalle

* EAST solicita el permiso de ubicación **solo "mientras se usa la app"**.
  Nunca solicita la ubicación en segundo plano.
* Su posición solo se lee mientras una etapa geolocalizada está abierta en
  pantalla, y solo se envía a nuestros servidores cuando usted pide validar esa
  etapa. Nuestra base de datos la compara con el objetivo oculto y responde
  "alcanzado" o "todavía no".
* Su posición no se guarda en su perfil ni en su progreso. Solo se conserva la
  posición de su **último** intento de validación para cada enigma, en un
  registro técnico de intentos que sirve para comprobar la etapa y limitar el
  número de intentos; se sustituye en su siguiente intento. El resultado (etapa
  validada, hora del intento) se conserva con su progreso.
* Puede denegar o retirar el permiso en cualquier momento desde los ajustes de
  su dispositivo. Seguirá pudiendo jugar enigmas en línea y etapas de texto.
* Las zonas de los enigmas que se muestran en el mapa son áreas difuminadas
  elegidas por la Esfinge, no la posición de otros jugadores.

### 2.2 Verificación de identidad de las Esfinges

Para proteger a los jugadores, solo los adultos pueden publicar enigmas y
recibir dinero. Cuando elige *Convertirse en Esfinge*, la aplicación le pide
su país (y, opcionalmente, su región), su fecha de nacimiento, fotos de un
documento de identidad (anverso y, si es necesario, reverso) y un selfi.

* Las fotos se suben a nuestro almacenamiento de archivos (Google Cloud
  Storage, en Europa). **Solo los administradores de EAST pueden abrirlas**: el
  acceso está restringido mediante reglas de seguridad y ningún otro usuario
  puede verlas.
* Un administrador comprueba **manualmente** que el documento coincide con el
  selfi y con los datos que usted ha introducido, y que ha alcanzado la mayoría
  de edad en su país. No se utiliza ningún reconocimiento facial automatizado.
* **Las fotos se eliminan en cuanto se toma la decisión** (verificado,
  rechazado o menor de edad). Solo conservamos el resultado: estado, país (y
  región), fecha de nacimiento y fecha de la revisión, para poder acreditar que
  el rol de Esfinge y los posibles pagos correspondieron a un adulto verificado.
* Los documentos de identidad no son "categorías especiales" de datos en el
  sentido del RGPD, pero los tratamos como datos sensibles: nunca se comparten,
  nunca se utilizan para ningún otro fin y se cifran en tránsito y en reposo.
* Si su solicitud es rechazada, se le indicará el motivo y podrá enviar una
  nueva o impugnar la decisión escribiendo a contact@barracudapps.com.

### 2.3 Premios

Cuando gana un enigma, su nombre visible puede mostrarse como ganador. Para
entregarle el premio, le ponemos en contacto con la Esfinge que lo organizó y le
comunicamos únicamente lo necesario para la entrega y que usted acepte
facilitar (por ejemplo, un nombre y una dirección postal o de correo
electrónico). La Esfinge utiliza entonces estos datos como responsable
independiente, con el único fin de entregar el premio.

## 3. Para qué utilizamos sus datos y con qué base jurídica

| Finalidad | Datos | Base jurídica (RGPD) |
|---|---|---|
| Crear y gestionar su cuenta, permitirle jugar, guardar su progreso, comprobar respuestas, revelar pistas | Cuenta, juego, respuestas | Ejecución del contrato (art. 6.1.b) |
| Comprobar una etapa geolocalizada | Ubicación precisa | Ejecución del contrato (art. 6.1.b), con el permiso del dispositivo que usted concede; puede denegarlo en cualquier momento |
| Verificar la identidad de una Esfinge y que es mayor de edad | Documentos de identidad, resultado de la verificación de identidad | Aplicación, a petición suya, de medidas precontractuales antes de celebrar el contrato de Esfinge, y ejecución de dicho contrato (art. 6.1.b); obligación legal de impedir que los menores publiquen contenidos de pago y reciban dinero, y de prevenir el fraude (art. 6.1.c) |
| Publicar y moderar enigmas, gestionar denuncias | Contenidos, cuenta | Ejecución del contrato; interés legítimo en una plataforma segura; obligaciones legales derivadas del Reglamento de Servicios Digitales de la UE (art. 6.1.b, f y c) |
| Vender pases, paquetes de pistas, suscripciones y tarifas de publicación | Compras | Ejecución del contrato (art. 6.1.b) |
| Calcular y abonar la parte de la Esfinge mediante transferencia bancaria, tras comprobar que la cuenta bancaria pertenece a la Esfinge verificada | Registro, pagos, resultado de la verificación de identidad | Ejecución del contrato (art. 6.1.b); obligación legal de prevenir el fraude (art. 6.1.c) |
| Llevar la contabilidad e informar a la administración tributaria (DAC7) | Registro, compras, pagos y datos fiscales | Obligación legal (art. 6.1.c) |
| Mostrar anuncios con recompensa | Publicidad, datos técnicos | Ejecución del contrato para el anuncio que usted elige ver; **consentimiento** para los anuncios personalizados y para almacenar o leer información en su dispositivo cuando sea necesario (art. 6.1.a, normativa ePrivacy). Para los anuncios no personalizados, Unity se basa en sus propios intereses legítimos (véase la sección 4) |
| Cotejar las compras con los informes de Google Play y del App Store antes de abonar cualquier parte a una Esfinge | Compras, registro | Interés legítimo en prevenir el fraude (art. 6.1.f) |
| Proteger el servicio, prevenir trampas y abusos (reglas de seguridad, límites de frecuencia) | Datos técnicos, juego | Interés legítimo (art. 6.1.f) |
| Entregar un premio al ganador | Datos de contacto que usted facilite | Ejecución del contrato (art. 6.1.b) |
| Responder a sus solicitudes | Mensajes al soporte | Interés legítimo; obligación legal para las solicitudes de protección de datos |
| Defender nuestros derechos en caso de litigio | Datos pertinentes | Interés legítimo (art. 6.1.f) |

Cuando nos basamos en el interés legítimo, usted puede oponerse (véase la
sección 7).

## 4. Publicidad y consentimiento

EAST muestra **anuncios con recompensa solo cuando usted decide** ver uno
(para desbloquear gratis un enigma o una pista). Los anuncios los proporciona
**Unity Ads**, un servicio de Unity Technologies (solo en Android e iOS; no
hay anuncios en escritorio).

* **Nuestra propia solicitud de consentimiento.** Antes de su primer vídeo con
  recompensa, EAST le pregunta si acepta los **anuncios personalizados**, es
  decir, anuncios elegidos según sus intereses mediante el identificador
  publicitario de su dispositivo. Puede responder *Aceptar* o *Rechazar*. EAST
  no utiliza el IAB Transparency & Consent Framework ni ninguna otra
  herramienta de consentimiento de terceros.
* **Dónde se guarda su elección.** Su respuesta se almacena **solo en su
  dispositivo** y se transmite al SDK de Unity Ads como señal de
  consentimiento a efectos del RGPD. Mientras no haya respondido, EAST indica
  a Unity que usted **no** ha dado su consentimiento, por lo que solo pueden
  mostrarse anuncios no personalizados. EAST también indica a Unity que sus
  usuarios han superado un control de edad (la aplicación está reservada a
  adultos; véase la sección 8).
* **Si lo rechaza**, seguirá recibiendo vídeos con recompensa, pero no
  personalizados. Unity puede seguir tratando datos limitados (su dirección
  IP, por ejemplo para adaptar el anuncio a su región, un identificador de
  instalación de Unity, información del dispositivo y de la aplicación, y el
  identificador técnico de usuario que EAST transmite para confirmar la
  recompensa) para mostrar anuncios contextuales, limitar la frecuencia con la
  que aparece un mismo anuncio, prevenir el fraude y medir la entrega de los
  anuncios, según se describe en la política de privacidad de Unity. Unity
  realiza estos tratamientos bajo su propia responsabilidad.
* **Puede cambiar su elección en cualquier momento** en **Perfil → Opciones de
  privacidad de anuncios**. La nueva elección se aplica a los anuncios
  siguientes; la retirada de su consentimiento no afecta a la licitud del
  tratamiento realizado con anterioridad.
* **En cada anuncio de Unity** también puede tocar el icono **Data Privacy**
  para consultar los datos que Unity conserva sobre su dispositivo para esta
  aplicación y ejercer sus opciones directamente ante Unity. Para cualquier
  otra solicitud dirigida a Unity (acceso, supresión, oposición), escriba a
  **DPO@unity3d.com** (punto de contacto en la UE: Unity Technologies ApS,
  Niels Hemmingsens Gade 24, 1153 Copenhague, Dinamarca).
* En iOS, EAST no solicita el permiso de App Tracking Transparency; por lo
  tanto, el identificador publicitario de su iPhone o iPad no se pone a
  disposición de Unity.

Uso de los datos por Unity:
[política de privacidad de Unity para jugadores y usuarios de aplicaciones](https://unity.com/legal/game-player-and-app-user-privacy-policy) (en inglés).

## 5. Quién recibe sus datos

Recurrimos a los proveedores de servicios que se indican a continuación. Los
encargados del tratamiento actúan únicamente siguiendo nuestras instrucciones,
en virtud de un contrato de encargo del tratamiento.

| Destinatario | Función | Para qué | Ubicación y garantía de transferencia |
|---|---|---|---|
| Google Ireland Ltd / Google LLC — Firebase (Authentication, Cloud Firestore, Cloud Storage) | Encargado del tratamiento | Alojamiento, base de datos, autenticación, almacenamiento de archivos (incluidas las fotos de los documentos de identidad hasta la revisión) | Base de datos en la región **europe-west1 (Bélgica)**, archivos en Cloud Storage en **Europa (europe-west)**. Posible acceso desde EE. UU.: Marco de Privacidad de Datos UE-EE. UU. (Google LLC está certificada) y cláusulas contractuales tipo |
| Unity Technologies SF (Estados Unidos), cuyo punto de contacto en la UE es Unity Technologies ApS (Copenhague, Dinamarca) — Unity Ads | Responsable independiente | Servir y medir los anuncios con recompensa (personalizados solo con su consentimiento), prevenir el fraude publicitario, confirmar que un vídeo se ha visto hasta el final | Estados Unidos: cláusulas contractuales tipo adoptadas por la Comisión Europea (según la política de privacidad de Unity) |
| Apple Distribution International Ltd, Google Commerce Ltd | Responsables independientes | Compras integradas y suscripciones como vendedor oficial (merchant of record) | Sus propias políticas de privacidad |
| Nuestro banco — [banco por confirmar] | Responsable independiente para sus propias obligaciones bancarias | Ejecución de los pagos a las Esfinges mediante transferencia SEPA (recibe el nombre del titular de la cuenta, el IBAN, el importe y la referencia) | UE (SEPA) |
| Proveedor de teselas de mapa (configurado en la aplicación) | Encargado / destinatario de datos técnicos | Mostrar el mapa (recibe su dirección IP y la zona del mapa solicitada) | Indicado en la pantalla "Acerca de" de la aplicación; se incluirá aquí antes del lanzamiento |
| La Esfinge que organizó un enigma que usted ha ganado | Responsable independiente | Entrega de su premio | Normalmente en la UE; la Esfinge debe cumplir el RGPD |
| Administración tributaria belga (SPF Finances / FOD Financiën) y otras autoridades competentes | Responsables independientes | Declaración DAC7, requerimientos legales | Bélgica / UE |
| Nuestro gestor contable y asesores jurídicos | Sujetos a secreto profesional | Contabilidad, cumplimiento normativo | Bélgica |

Si incorporamos nuevos encargados del tratamiento (por ejemplo, un proveedor de
pagos), actualizaremos previamente esta política.

Información pública: su nombre visible, su avatar y el número de enigmas
resueltos, los enigmas que publica como Esfinge y su nombre como ganador de un
enigma son visibles para los demás usuarios.

## 6. Cuánto tiempo conservamos los datos

| Datos | Conservación |
|---|---|
| Cuenta, perfil, juego | Mientras exista su cuenta. Se eliminan en un plazo de 30 días tras la eliminación de la cuenta |
| Cuentas de invitado inactivas | Se eliminan tras 12 meses sin uso |
| Ubicación precisa | Solo la posición de su último intento por enigma, sustituida en cada nuevo intento |
| Resultado de la verificación de identidad (estado, país, región, fecha de nacimiento, fecha de la revisión) | Mientras exista su cuenta de Esfinge y, después, 5 años desde el fin de la relación para acreditar que los pagos se realizaron a un adulto verificado (práctica de prevención del blanqueo de capitales) — _a validar con un abogado_ |
| Documentos de identidad (fotos del documento, selfi) | Se eliminan en cuanto un administrador ha tomado la decisión sobre su solicitud |
| Datos bancarios (nombre del titular de la cuenta, IBAN) | Mientras sea Esfinge; las transferencias realizadas permanecen en los registros contables indicados a continuación |
| Registro de ingresos, facturas, justificantes de compras y pagos | **10 años** desde el cierre del ejercicio (legislación contable belga). Si se elimina la cuenta, los asientos del registro se conservan, pero anonimizados cuando la ley lo permita |
| Datos DAC7 | Durante el tiempo que exija la normativa DAC7 (entre 5 y 10 años) |
| Enigmas publicados | Mientras estén publicados y hasta 12 meses después de su finalización; después se anonimizan. Los nombres de los ganadores pueden permanecer en el historial público de un enigma salvo que usted nos pida retirarlos |
| Mensajes al soporte y denuncias | 3 años desde el último intercambio |
| Datos de contacto del ganador para un premio (compartidos con la Esfinge del enigma) | Hasta 12 meses después de que el premio se marque como recibido o enviado |
| Registros del servidor y de seguridad | 30 días (hasta 1 año en caso de incidentes de seguridad) |
| Elección de consentimiento publicitario | Almacenada solo en su dispositivo (y transmitida al SDK de Unity Ads) hasta que la modifique o desinstale la aplicación. Datos que conserva Unity: véase la política de privacidad de Unity |

## 7. Sus derechos

En virtud del RGPD, usted tiene derecho a:

* **acceder** a sus datos y recibir una copia;
* **rectificar** los datos inexactos (la mayoría pueden modificarse en la
  aplicación);
* **suprimir** sus datos ("derecho al olvido");
* **limitar** el tratamiento;
* la **portabilidad** de los datos (recibir los datos que nos ha facilitado en
  un formato de lectura mecánica);
* **oponerse** al tratamiento basado en el interés legítimo;
* **retirar su consentimiento** en cualquier momento, sin que ello afecte al
  tratamiento realizado con anterioridad;
* no ser objeto de una decisión basada únicamente en un tratamiento
  automatizado (no tomamos decisiones de ese tipo: las solicitudes para ser
  Esfinge las revisa una persona, véase la sección 2.2).

Envíe su solicitud a **contact@barracudapps.com** desde la dirección de correo
electrónico vinculada a su cuenta. Respondemos en el plazo de un mes
(prorrogable dos meses para solicitudes complejas). Podemos pedirle información
para confirmar su identidad.

### Eliminar su cuenta

Puede eliminar su cuenta en cualquier momento:

* **en la aplicación**: *Perfil → Ajustes → Eliminar mi cuenta*; o
* **por correo electrónico**: escriba a contact@barracudapps.com desde la
  dirección de correo de su cuenta con el asunto "Eliminar mi cuenta".

La eliminación borra su perfil, su progreso, sus borradores de contenido y sus
datos de inicio de sesión. Conservamos, anonimizados cuando es posible, los
registros contables y fiscales que la ley nos obliga a conservar (sección 6).
Si es usted una Esfinge con saldo positivo, primero le abonamos el importe
disponible por encima del mínimo o le preguntamos cómo proceder; los enigmas
activos se finalizan y se informa a sus jugadores.

### Reclamaciones

Puede presentar una reclamación ante la Autoridad belga de Protección de Datos:

**Autorité de protection des données / Gegevensbeschermingsautoriteit (APD/GBA)**
Rue de la Presse 35 / Drukpersstraat 35, 1000 Bruselas, Bélgica
contact@apd-gba.be — www.dataprotectionauthority.be

o ante la autoridad del país de la UE en el que resida o trabaje (en España, la
Agencia Española de Protección de Datos, AEPD). Le agradeceríamos que nos diera
antes la oportunidad de atender su inquietud.

## 8. Menores

* EAST está reservado a **adultos**: para usarlo, con una cuenta o como
  invitado, debe haber alcanzado la mayoría de edad en su país y tener **al
  menos 18 años**.
* La aplicación le pide su fecha de nacimiento una sola vez, al iniciarla por
  primera vez. No la conservamos: solo guardamos que es mayor de edad y su
  país.
* Si no alcanza esa edad, su cuenta se **elimina inmediatamente**.
* **Las Esfinges son adultos** cuya identidad comprueba nuestro equipo a
  partir de un documento de identidad.
* Si cree que un menor nos ha facilitado datos personales, contáctenos en
  contact@barracudapps.com y los eliminaremos.

## 9. Seguridad

Los datos se cifran en tránsito (TLS) y en reposo por nuestro proveedor de
alojamiento. Las respuestas esperadas solo se almacenan como huellas (hashes)
y, al igual que las ubicaciones objetivo, los jugadores nunca pueden leerlas.
Las reglas de seguridad de la base de datos y del almacenamiento de archivos
determinan quién puede leer cada dato: las fotos de los documentos de
identidad solo pueden abrirlas los administradores de EAST y se eliminan tras
la revisión; los datos bancarios solo pueden leerlos su titular y los
administradores de EAST. El acceso a los datos de producción está limitado a
las personas que lo necesitan y protegido mediante autenticación reforzada. En
caso de una violación de datos que pueda suponer un riesgo para
usted, lo notificaremos a la autoridad y, cuando sea obligatorio, a usted.

## 10. Cambios

Podemos actualizar esta política, por ejemplo cuando añadamos una función.
Mostraremos la nueva versión en la aplicación y, en caso de cambios
significativos, le informaremos antes de que se apliquen. La fecha que figura
arriba indica siempre la versión más reciente.

## 11. Contacto

Barracud'Apps SRL — Place de l'Université 16/404, 1348 Louvain-la-Neuve, Bélgica
contact@barracudapps.com
