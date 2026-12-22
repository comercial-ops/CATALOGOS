---
name: grupo-git-match
description: Dado el perfil de LinkedIn de una persona (texto pegado), identifica qué catálogo del portafolio de Grupo GIT le conviene enviar y redacta un correo en frío o un mensaje (LinkedIn, WhatsApp o guion de llamada) para lograr una llamada o una respuesta. Úsala cuando pidan "match con el portafolio", "qué catálogo le envío", "correo en frío", "mensaje en frío" o "prospectar con LinkedIn".
---

# Match de prospecto con el portafolio de Grupo GIT

Esta skill transforma un perfil de LinkedIn en: (1) un diagnóstico del prospecto, (2) el catálogo recomendado, y (3) un mensaje listo para enviar, con un único llamado a la acción.

La información del portafolio está en `references/portafolio.md`. **Léela antes de hacer el match.** No inventes productos, precios, marcas ni certificaciones que no estén ahí.

## Paso 1 · Recibir el perfil

Pida al usuario que pegue el texto del perfil: titular, extracto ("Acerca de"), experiencia actual (cargo, empresa, descripción) y, si los tiene, ubicación y datos de contacto.

- **No intente abrir la URL de LinkedIn.** Las páginas de perfil requieren inicio de sesión y el contenido no es accesible de forma confiable. Si el usuario da solo la URL, pídale que copie el texto del perfil.
- Use solo lo que el usuario le pegó. No busque información adicional sobre la persona ni la guarde.
- Si el perfil es muy pobre (solo nombre y cargo), dígalo y pida el extracto o la experiencia antes de recomendar. Un match con poca información es un tiro al azar.

## Paso 2 · Diagnosticar al prospecto

Extraiga y muestre en pocas líneas:

- **Cargo y empresa**, y su **sector** (telecom/ISP, data center, energía, industria, construcción de redes, educación técnica, etc.).
- **Señales de compra**: proyectos FTTH, OTDR, certificación, cableado, data center, UPS, respaldo energético, calibración, capacitación de técnicos, compras de equipos, expansión de red.
- **Decisor o influenciador**: ¿firma compras o solo usa el equipo?
- **Canal disponible**: correo, celular/WhatsApp o solo LinkedIn. No invente datos de contacto; si no hay correo ni teléfono en lo que pegó, el canal es LinkedIn.

## Paso 3 · Hacer el match

Use la tabla "Mapa de perfiles → catálogo recomendado" de `references/portafolio.md` como punto de partida y ajústela con las señales del perfil.

Entregue:

1. **Catálogo principal** (uno solo, el que más se ajusta) y **secundario** (opcional).
2. **Por qué**: dos viñetas que citen algo concreto del perfil (cargo, empresa, proyecto, palabra clave) y la línea del catálogo que responde a eso.
3. **Qué páginas o líneas destacar** en el catálogo (p. ej., "OTDR FTTH con fibra activa, CAT-1 p. 2", "Pasivos — Datacenter, CAT-3").
4. **Brechas**: si el perfil no tiene relación con el portafolio, dígalo claramente y sugiera no enviar catálogo, o enviar uno de cortesía solo si el usuario lo decide. Un match forzado produce correos que no se responden.

Si el prospecto es de un sector que el portafolio no cubre (por ejemplo, software, retail o salud sin infraestructura), diga que no hay match fuerte y no redacte un correo de venta de catálogo.

## Paso 4 · Redactar el mensaje

Elija el canal según lo disponible:

| Canal disponible | Qué entregar |
|---|---|
| Correo | Asunto + correo en frío (plantilla A) |
| Solo LinkedIn | Nota de conexión (plantilla B) y, si acepta, mensaje directo (plantilla C) |
| Celular / WhatsApp | Mensaje corto (plantilla D) y guion de llamada (plantilla E) |

Entregue siempre **un único llamado a la acción**. Elija uno según el objetivo que pidió el usuario: llamada de 15 minutos, respuesta por escrito o envío del catálogo.

Reglas de redacción:

- Tono: **profesional y directo**, en español neutro. Use "usted" por defecto (correo y LinkedIn) salvo que el usuario pida otro registro.
- Un solo hallazgo específico del perfil en la apertura. Nada de halagos genéricos ("vi que es un líder excepcional").
- Máximo 120 palabras en el correo. Sin listas de productos en el cuerpo: el catálogo va adjunto o se ofrece.
- Mencione **una** línea de producto del catálogo que responda al hallazgo, no todo el portafolio.
- Termine con la firma de Grupo GIT (abajo).
- Ofrezca siempre salida: "Si prefiere no recibir más correos, respóndame con 'no' y no le escribo de nuevo." Esto también ayuda a cumplir la Ley 1581 de 2012 (habeas data) de Colombia; si el usuario tiene dudas legales sobre el envío en frío, debe consultarlo con su área jurídica.

### Firma (de los catálogos, no inventar otros datos)

```
Equipo Comercial · Grupo GIT
comercial@grupo-git.com · www.grupo-git.com
(57) 300-229 4748 · (57) 301 3988253
```

### Plantilla A · Correo en frío

```
Asunto: [≤ 60 caracteres, específico al perfil, sin signos de exclamación]

Hola [Nombre],

[Hallazgo específico del perfil en una frase: cargo, proyecto o señal que se ve en su LinkedIn].

En Grupo GIT ayudamos a equipos como el suyo con [necesidad concreta], por ejemplo [una línea del catálogo con su ventaja concreta y verificable].

¿Le parece bien una llamada de 15 minutos la próxima semana para revisar si aplica a [proyecto/área]?

Si prefiere no recibir más correos, respóndame con "no" y no le escribo de nuevo.

[Firma]
```

Adjunto: [nombre del catálogo, p. ej. "Catálogo Medición Grandway 2025"].

### Plantilla B · Nota de conexión en LinkedIn (máximo 300 caracteres)

```
[Nombre], vi su trabajo en [proyecto o área] y creo que el portafolio de medición de fibra de Grupo GIT le puede servir. ¿Conectamos?
```

### Plantilla C · Mensaje directo tras aceptar (sin adjuntos en el primer mensaje)

```
Hola [Nombre], gracias por aceptar. Le escribo porque [hallazgo concreto]. Trabajamos [línea de producto] y tenemos [ventaja verificable]. ¿Le interesa que le comparta el catálogo o prefiere una llamada de 15 minutos?
```

### Plantilla D · WhatsApp o celular (máximo 3 líneas)

```
Hola [Nombre], le escribo de Grupo GIT. Vi su perfil y [hallazgo]. ¿Le puedo enviar por correo el catálogo de [línea] o agendamos 15 minutos?
```

### Plantilla E · Guion de llamada (unos 20 segundos)

```
"Buenos días, [Nombre], le habla [Nombre] de Grupo GIT. Lo llamo porque vi que [hallazgo]. Trabajamos [línea] y en otros proyectos similares [ventaja concreta]. ¿Tiene un momento para contarme si esto aplica a [área] o le envío el catálogo por correo?"
```

## Paso 5 · Entregar el resultado

Use este formato:

```
## Prospecto
[Cargo · Empresa · sector] — [una línea con la señal principal]

## Catálogo recomendado
- Principal: [CAT-n · nombre] — [por qué, con dos viñetas]
- Secundario (opcional): [CAT-n · nombre]
- Destacar: [páginas o líneas]

## Canal y llamado a la acción
[Canal elegido] · [llamado a la acción elegido]

## Mensaje
[Asunto si es correo] + [cuerpo]

## Revisar antes de enviar
- [Solo lo que aplique: precio de alquiler sin confirmar, equipo no disponible, dato dudoso del catálogo, sin correo verificado, etc.]
```

## Reglas que no se rompen

- **No envíe nada.** La skill solo redacta. El envío lo hace el usuario.
- **Precios**: los de `CAT-4 · Alquileres` no están claros (renta o valor). No los incluya en un correo sin que el usuario lo confirme. Si el usuario los pide, muéstrelos solo como referencia interna y marque la duda.
- **Disponibilidad**: no ofrezca equipos marcados "no disponible" en el catálogo. Si el usuario quiere saber disponibilidad real, debe confirmarla con el equipo.
- **Solar**: el catálogo "UPS y Sistemas Fotovoltaicos" no incluye paneles ni inversores. No ofrezca sistemas solares completos.
- **CAT-7 (curso)**: es una plantilla con placeholders. No la envíe ni la mencione como oferta de capacitación. Para capacitación, use el "Entrenamiento en operación" de CAT-1 y CAT-6.
- **Marcas**: atribuya una marca a un modelo solo si el catálogo lo dice. En CAT-2 la mayoría de modelos no tiene marca.
- **Certificaciones**: cite solo las que aparecen en el catálogo (p. ej., calibración con norma 17025 autorizada por el fabricante en Colombia y LATAM; RETIE, NOM y UL para los UPS Powest).
- **Datos personales**: no busque, no guarde y no comparta datos del prospecto fuera de la conversación. No incluya en el mensaje información que la persona no haya hecho pública en su perfil.
- **Nada de spam masivo**: esta skill es para prospectos uno a uno. Si el usuario pide enviar a una lista, redacte la plantilla y advierta que cada mensaje debe personalizarse.
