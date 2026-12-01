# EAST — Política de privacidad

_Última actualización: 1 de diciembre de 2026_

Esta política explica cómo se tratan los datos personales cuando usted utiliza
la aplicación EAST (Android, iOS, macOS, Windows, Linux) y sus servicios
relacionados. Se aplica a todas las personas que utilizan EAST: los
**Aventureros** (jugadores) y las **Esfinges** (creadores adultos verificados
que publican enigmas).

Hemos intentado que sea breve y concreta. Si algo no le resulta claro,
escríbanos a **privacy@barracudapps.com**.

## 1. Quién es responsable de sus datos

El responsable del tratamiento es:

**Barracud'Apps SRL**
Place de l'Université 16/404, 1348 Louvain-la-Neuve, Bélgica
Número de empresa / NIF-IVA: BE0713756187
Contacto de privacidad: privacy@barracudapps.com — Soporte: support@barracudapps.com

Barracud'Apps SRL no ha designado un Delegado de Protección de Datos porque no
está obligada a ello; el contacto de privacidad indicado atiende todas las
solicitudes.

## 2. Qué datos recogemos

| Categoría | Datos | Origen | Afectados |
|---|---|---|---|
| Cuenta | Dirección de correo electrónico, contraseña (almacenada únicamente como hash por Firebase Authentication), identificador técnico, nombre visible, avatar opcional, idioma, país, confirmación de edad (y, por debajo de la edad de consentimiento digital, confirmación del consentimiento parental) | Usted | Todos |
| Cuenta de invitado | Solo un identificador técnico, si juega sin crear una cuenta | Generado | Invitados |
| Juego | Enigmas iniciados y resueltos, etapa actual, número y hora de los intentos, pistas desbloqueadas, forma de acceso (gratuito, anuncio, pase, compra), victorias, enigmas favoritos, valoraciones que da, su código de invitación y los amigos que se registraron con él | Generados por su uso | Aventureros |
| Respuestas | Las respuestas de texto y los códigos que envía. La aplicación solo envía una huella (hash) de cada respuesta, que nuestra base de datos compara con las huellas almacenadas de las respuestas esperadas; la respuesta que usted escribió no se conserva | Usted | Aventureros |
| **Ubicación precisa** | La posición GPS de su dispositivo, **solo mientras juega una etapa geolocalizada**, para comprobar si ha llegado a la zona objetivo | Su dispositivo, con su permiso | Aventureros que juegan enigmas sobre el terreno |
| Contenidos | Enigmas, etapas, imágenes, descripciones de premios, zonas en el mapa, mensajes al soporte, denuncias de contenidos | Usted | Principalmente Esfinges |
| Documentos de identidad | Fotos de un documento de identidad (anverso y, si es necesario, reverso) y un selfi. **Se eliminan en cuanto un administrador ha tomado una decisión** (véase la sección 2.2) | Usted | Personas que solicitan convertirse en Esfinge |
| Resultado de la verificación de identidad | Estado (pendiente, verificado, rechazado, menor de edad), país y, si lo indica, región, fecha de nacimiento, fechas de la solicitud y de la revisión, administrador que la revisó, nota de revisión | Usted, generados | Personas que solicitan convertirse en Esfinge |
| Pagos y datos fiscales | Nombre del titular e IBAN de su cuenta bancaria, si se han comprobado, saldo y ganancias, solicitudes de pago y transferencias realizadas; y, si se aplica la normativa europea DAC7, los datos que debemos comunicar (nombre, dirección, fecha de nacimiento, número de identificación fiscal, identificador de la cuenta bancaria, ingresos y comisiones por trimestre), que le solicitamos a usted | Usted, generados | Esfinges que reciben pagos |
| Compras | Producto comprado, precio, moneda, país de su cuenta de la tienda, fecha, referencia de la transacción en la tienda y el recibo o token de compra emitido por la tienda, estado de la verificación y del reembolso. Los datos de las tarjetas los gestionan Apple o Google y nunca llegan a nosotros. | Tiendas, su dispositivo | Compradores (Android, iOS, macOS) |
| Registro de ingresos | Asientos contables de cada evento de ingreso (tarifa de publicación, visualización de anuncio, pase, paquete de pistas, pago, reembolso), calculados una vez al mes y vinculados a un enigma y a identificadores de usuario | Generados | Quien genere ingresos |
| Publicidad | Identificador publicitario (si lo permiten su dispositivo y sus elecciones), dirección IP, información del dispositivo y de la aplicación, interacciones con los anuncios, sus elecciones de consentimiento | Google AdMob | Usuarios de Android e iOS que ven anuncios |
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
  nueva o impugnar la decisión escribiendo a support@barracudapps.com.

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
| Mostrar anuncios con recompensa | Publicidad, datos técnicos | Ejecución del contrato para el anuncio que usted elige ver; **consentimiento** para los anuncios personalizados y para almacenar o leer información en su dispositivo cuando sea necesario (art. 6.1.a, normativa ePrivacy) |
| Cotejar las compras con los informes de Google Play y del App Store antes de abonar cualquier parte a una Esfinge | Compras, registro | Interés legítimo en prevenir el fraude (art. 6.1.f) |
| Proteger el servicio, prevenir trampas y abusos (reglas de seguridad, límites de frecuencia) | Datos técnicos, juego | Interés legítimo (art. 6.1.f) |
| Entregar un premio al ganador | Datos de contacto que usted facilite | Ejecución del contrato (art. 6.1.b) |
| Responder a sus solicitudes | Mensajes al soporte | Interés legítimo; obligación legal para las solicitudes de protección de datos |
| Defender nuestros derechos en caso de litigio | Datos pertinentes | Interés legítimo (art. 6.1.f) |

Cuando nos basamos en el interés legítimo, usted puede oponerse (véase la
sección 7).

## 4. Publicidad y consentimiento

EAST muestra **anuncios con recompensa solo cuando usted decide** ver uno (para
desbloquear gratis un enigma o una pista). Los anuncios los proporciona Google
AdMob (solo en Android e iOS; no hay anuncios en escritorio).

* En el Espacio Económico Europeo, el Reino Unido y Suiza, EAST utiliza la
  **User Messaging Platform (UMP)** de Google, una herramienta de
  consentimiento registrada en el IAB Transparency & Consent Framework, antes de
  cargar cualquier anuncio. Puede aceptar, rechazar o elegir por finalidad y por
  proveedor, y cambiar de opinión en cualquier momento desde
  **Ajustes → Privacidad → Opciones de publicidad**.
* Si lo rechaza, Google puede seguir mostrando **anuncios no personalizados**,
  que utilizan datos limitados (p. ej., la ubicación aproximada derivada de la
  IP, el contexto de la aplicación) y pueden requerir igualmente almacenamiento
  local para limitar la frecuencia y prevenir el fraude, según describe Google.
* En iOS, EAST no solicita el permiso de App Tracking Transparency salvo que sea
  necesario; sin él, no se comparte el identificador publicitario.
* Los usuarios que hayan declarado tener menos de la edad de consentimiento
  digital de su país solo reciben anuncios no personalizados, y sus solicitudes
  de anuncios se marcan en consecuencia.

Uso de los datos por Google: [Cómo utiliza Google la información de sitios web o
aplicaciones que utilizan sus servicios](https://policies.google.com/technologies/partner-sites).

## 5. Quién recibe sus datos

Recurrimos a los proveedores de servicios que se indican a continuación. Los
encargados del tratamiento actúan únicamente siguiendo nuestras instrucciones,
en virtud de un contrato de encargo del tratamiento.

| Destinatario | Función | Para qué | Ubicación y garantía de transferencia |
|---|---|---|---|
| Google Ireland Ltd / Google LLC — Firebase (Authentication, Cloud Firestore, Cloud Storage) | Encargado del tratamiento | Alojamiento, base de datos, autenticación, almacenamiento de archivos (incluidas las fotos de los documentos de identidad hasta la revisión) | Base de datos en la región **europe-west1 (Bélgica)**, archivos en Cloud Storage en **Europa (europe-west)**. Posible acceso desde EE. UU.: Marco de Privacidad de Datos UE-EE. UU. (Google LLC está certificada) y cláusulas contractuales tipo |
| Google — AdMob | Responsable independiente para los anuncios personalizados conforme a las condiciones de Google; encargado para algunas operaciones | Anuncios con recompensa, gestión del consentimiento (UMP) | UE y EE. UU.: Marco de Privacidad de Datos y cláusulas contractuales tipo |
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
| Elecciones de consentimiento publicitario | Almacenadas en su dispositivo hasta que las modifique o reinstale la aplicación |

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

Envíe su solicitud a **privacy@barracudapps.com** desde la dirección de correo
electrónico vinculada a su cuenta. Respondemos en el plazo de un mes
(prorrogable dos meses para solicitudes complejas). Podemos pedirle información
para confirmar su identidad.

### Eliminar su cuenta

Puede eliminar su cuenta en cualquier momento:

* **en la aplicación**: *Perfil → Ajustes → Eliminar mi cuenta*; o
* **por correo electrónico**: escriba a privacy@barracudapps.com desde la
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

* Los Aventureros deben tener **al menos 13 años**.
* Si tiene menos de la edad de consentimiento digital de su país, necesita el
  consentimiento de su madre, padre o tutor legal para crear una cuenta. Esta
  edad es, por ejemplo, de 13 años en Bélgica y Portugal, 14 en Italia y
  España, 15 en Francia y 16 en Alemania, los Países Bajos, Luxemburgo e
  Irlanda. La aplicación le pregunta su edad al registrarse y, cuando es
  necesario, la confirmación del consentimiento parental.
* Los usuarios por debajo de esa edad solo reciben anuncios no personalizados.
* **Las Esfinges deben ser mayores de edad** según la ley de su país
  (comprobado por nuestro equipo a partir de un documento de identidad). Los
  menores nunca pueden publicar enigmas ni recibir pagos.
* Si cree que un menor de 13 años nos ha facilitado datos personales,
  contáctenos y los eliminaremos.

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
privacy@barracudapps.com
