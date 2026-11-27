---
title: Samsung 990 PRO
date: 2026-11-22
image: /img/posts/nvme-samsung-990-pro.webp
categories: [ "hardware", "tecnología", "personal" ]
tags: [ "Samsung", "990_PRO", "NVMe", "storage", "SSD", "Wallapop" ]
draft: false
featured: true
---

# Introducción

Hace unas semanas [conté mi experiencia](/post/2026/estafado-en-wallapop) tras comprar un supuesto Samsung 990 PRO de 4 TB en Wallapop por 40 €. Lo que parecía un chollo con el que podría ampliar el almacenamiento de mi nuevo portátil acabó siendo una falsificación.

Aquella fallida compra ha terminado convertida en una pequeña investigación técnica. Las pruebas dejaron claro que el dispositivo recibido estaba a años luz de lo que cabría esperar de un SSD NVMe de gama alta.

Pero quedó una pregunta en el aire: ¿qué diferencia habría realmente frente a un Samsung 990 PRO auténtico?

![Samsung 990 PRO caja de pccomponentes](/img/nvme-samsung-990-pro-caja-pccomponentes.webp)

La oportunidad de comprobarlo llegó hace unos días, cuando compré un Samsung 990 PRO de 2 TB en [PCComponentes](https://www.pccomponentes.com/) por 359,99 €. Esta vez, nada de chollos sospechosos. Nos hemos dejado la pasta.

![Samsung 990 PRO caja de pccomponentes](/img/nvme-samsung-990-comparativa-cajas.webp)

A la izquierda, la falsificación de 4 TB comprada en Wallapop. A la derecha, el Samsung 990 PRO auténtico de 2 TB. ¿Jugamos a encontrar las siete diferencias? Vamos a comprobar qué se esconde detrás de cada uno.

# Identificación del dispositivo

Lo primero es comprobar que mi sistema Linux reconoce correctamente el nuevo SSD. Para ello utilizo `lsblk`, una herramienta de Linux que permite consultar los dispositivos de almacenamiento conectados al equipo.

```
$ lsblk -o NAME,MODEL,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Esta es la salida del comando anterior:

```
NAME       MODEL                     SIZE TYPE
nvme1n1    Samsung SSD 990 PRO 2TB   1,8T disk
nvme0n1    KBG7BZNT256G LA KIOXIA  238,5G disk
```

El Samsung aparece identificado como /dev/nvme1n1, con una capacidad de 1,8 TB, algo menos de los 2 TB anunciados por el fabricante. El sistema también reconoce el KIOXIA original de 256 GB, donde está instalado mi sistema operativo.

Hasta aquí todo parece correcto.

# Primeras diferencias

Pero el nombre del modelo no es suficiente. El SSD falsificado también proporcionaba información engañosa sobre su identidad y capacidad.

Para obtener mas detalles utilizo `smartctl`, una herramienta que permite consultar la información interna del dispositivo, su estado de salud y otros datos proporcionados por el controlador.

```
$ sudo smartctl -x /dev/nvme1n1
```

Entre los datos obtenidos, destacan los siguientes:

```
Model Number:        Samsung SSD 990 PRO 2TB
Serial Number:       ***************
Firmware Version:    8B2QJXD7
PCI Vendor ID:       0x144d
NVMe Version:        2.0
Total NVM Capacity:  2.000.398.934.016 bytes
```

Aquí aparece una diferencia importante respecto al dispositivo falsificado. El identificador PCI [0x144d](https://hwaddress.com/pci/144d/) sí se corresponde con el del fabricante Samsung, mientras que el dispositivo adquirido en Wallapop presentaba el identificador [0x10ec](https://hwaddress.com/pci/10ec/), correspondiente al fabricante Realtek.

Además, el modelo, la versión del firmware y la capacidad declarada resultan coherentes con el Samsung 990 PRO de 2 TB.

La primera comprobación queda superada: esta vez, la información proporcionada por el dispositivo sí coincide con el producto comprado.

# Estado SMART

En la salida SMART aparecen más datos importantes:

```
SMART overall-health self-assessment test result: PASSED

Critical Warning:                0x00
Temperature:                     30 Celsius
Available Spare:                 100%
Percentage Used:                 0%
Data Units Read:                 10 [5,12 MB]
Data Units Written:              0
Power Cycles:                    3
Power On Hours:                  0
Unsafe Shutdowns:                1
Media and Data Integrity Errors: 0
Error Information Log Entries:   0
```

Las cero horas de funcionamiento y las cero unidades de datos escritas son coherentes con un SSD nuevo.

Estos indicadores muestran una unidad sin desgaste registrado, con una temperatura de funcionamiento baja y sin errores de integridad. Por tanto, los indicadores SMART no revelan ningún problema de funcionamiento.


# Comprobación del firmware

Para comprobar si hay actualizaciones de firmware disponibles, utilizo la herramienta `fwupd`:

```
$ fwupdmgr get-devices
```

El Samsung aparece correctamente identificado:

```
SSD 990 PRO 2TB
Versión actual: 8B2QJXD7
Proveedor: Samsung (PCI:0x144D)
```

Además, `fwupd` reconoce el dispositivo como actualizable mediante firmware firmado por Samsung.

Posteriormente ejecuto lo siguiente:

```
$ fwupdmgr get-updates
```

El resultado confirma que no hay actualizaciones de firmware disponibles para el Samsung 990 PRO a través de los repositorios configurados en `fwupd`.

# Pruebas de rendimiento

Llego a la parte más interesante del experimento.

Durante la investigación del dispositivo de Wallapop utilicé `fio` para medir el ancho de banda de lectura secuencial.

Ahora voy a repetir la prueba sobre el Samsung 990 PRO auténtico, conservando los parámetros del ensayo original. Lanzo este comando:

```
$ sudo fio \
  --name=sequential-read-qd16 \
  --filename=/dev/nvme1n1 \
  --readonly \
  --rw=read \
  --bs=1M \
  --ioengine=libaio \
  --iodepth=16 \
  --direct=1 \
  --offset=1G \
  --size=1G \
  --group_reporting \
  --output=benchmark-read-qd16.json \
  --output-format=json
```

Los parámetros principales de la configuración son estos:

| Parámetro              | Valor              |
|------------------------|--------------------|
| Operación              | Lectura secuencial |
| Tamaño de bloque       | 1 MiB              |
| Profundidad de cola    | 16                 |
| Motor de E/S           | libaio             |
| Acceso directo         | O_DIRECT           |
| Desplazamiento inicial | 1 GiB              |
| Volumen leído          | 1 GiB              |
| Escrituras             | Ninguna            |

La opción `--readonly`, junto con `--rw=read`, garantiza que la prueba solicitada es de lectura y no va a modificar el contenido del dispositivo.

El uso de `--direct=1` permite realizar las operaciones de E/S sin utilizar la caché de páginas convencional del sistema operativo.

Una vez finalizada la prueba, extraigo los indicadores relevantes del archivo JSON:

```
$ jq '.jobs[0].read |
    {bw_bytes, bw, iops, runtime}' \
    benchmark-read-qd16.json
```

Este es el resultado:

```
{
  "bw_bytes": 6353501917,
  "bw": 6204591,
  "iops": 6059.171598,
  "runtime": 169
}
```

Los valores equivalen a:

| Indicador               | Resultado      |
|-------------------------|----------------|
| Ancho de banda          | 6.353,50 MB/s  |
| Ancho de banda binario  | 6.059,17 MiB/s |
| Operaciones por segundo | 6.059,17 IOPS  |
| Duración                | 169 ms         |

El Samsung 990 PRO ha alcanzado 6353 MB/s de lectura secuencial. Es un resultado inferior a los 7450 MB/s teóricos que anuncia el fabricante, pero coherente con lo esperado de un SSD NVMe de gama alta conectado mediante PCIe 4.0 x4.

# Resultados de la comparación

Veamos ahora cómo se comparan los resultados del Samsung 990 PRO auténtico con los de la falsificación comprada en Wallapop.

| Dispositivo                         | Lectura secuencial |
|-------------------------------------|--------------------|
| Samsung 990 PRO 2 TB auténtico      | 6353 MB/s          |
| Supuesto Samsung 990 PRO de Wallapop| 19 MB/s            |

El supuesto Samsung 990 PRO adquirido en Wallapop apenas alcanzó 19 MB/s de lectura secuencial en la prueba documentada. En contraste, el Samsung auténtico ha alcanzado 6353 MB/s.

Los resultados son demoledores. El Samsung auténtico ha proporcionado una velocidad de lectura aproximadamente **334 veces superior** a la registrada con el dispositivo falsificado. La diferencia es enorme.

Esta prueba refuerza la conclusión obtenida en la investigación original: el producto comprado en Wallapop como disco Samsung 990 PRO no ofrece las prestaciones del modelo comercial anunciado. Señores de Wallapop, este es el despropósito del disco que me habéis obligado a aceptar.

# Conclusiones

La compra del supuesto Samsung 990 PRO de Wallapop ha sido una experiencia desagradable que ha acabado en una reclamación ante Consumo. Pero también me ha dado la oportunidad de realizar una investigación técnica que, en otras circunstancias, probablemente nunca habría llevado a cabo.

![Samsung 990 PRO instalado en portatil](/img/nvme-samsung-990-pro-instalado-en-portatil.webp)

Con el Samsung 990 PRO auténtico instalado en mi portátil, he podido comprobar hasta qué punto se alejaba la falsificación del producto que pretendía imitar.

Los resultados hablan por sí solos: el Samsung original ha alcanzado un rendimiento 334 veces superior al del dispositivo falsificado. Y eso sin olvidar que el problema de este último iba mucho más allá de la velocidad, ya que ni siquiera es capaz de almacenar y recuperar datos de forma fiable.

Esta experiencia demuestra que no basta con que un dispositivo lleve una etiqueta de Samsung o anuncie una capacidad de 4 TB. Lo importante es comprobar qué hardware tenemos realmente entre manos y, sobre todo, si funciona como debería.

Al menos, esta historia termina con una buena noticia. Mi nuevo portátil ya tiene instalado su Samsung 990 PRO de 2 TB, que ha respondido como esperaba y con el que doy por completada su configuración definitiva.

La reclamación contra Wallapop seguirá su curso, pero la investigación técnica termina aquí.

¡Nos vemos en el próximo artículo!

Pulso la tecla `ESC:wq!`

