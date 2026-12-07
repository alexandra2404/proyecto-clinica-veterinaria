# Proyecto: infraestructura para una clínica veterinaria

Proyecto en grupo de ASIR. Hicimos de consultora informática ("Aura IT") y el encargo era montar toda la parte informática de Patitas Felices, una clínica veterinaria ficticia de Madrid con 9 trabajadores que estaba a punto de abrir.

## Lo que pedía el cliente

- Todo en Windows, porque los trabajadores no querían Linux, aunque intentando ahorrar en licencias.
- La información de la empresa organizada y preparada para crecer.
- Que los trabajadores tuvieran siempre acceso a los datos, aunque fallara un disco.
- Copias de seguridad para poder recuperar los datos si se perdían.
- Políticas de seguridad básicas.
- Una web y una base de datos para sus clientes y pacientes.

## Lo que propusimos

| Elemento | Elección |
|---|---|
| Servidor | Windows Server 2022 con experiencia de escritorio |
| Clientes | Windows 11 Pro |
| Discos | Dos discos de 100 GB en RAID 1 |
| Administración | RSAT desde los clientes, para gestionar el servidor sin estar delante |
| Extras | Web en PHP con base de datos MySQL, en un servidor Ubuntu |

El presupuesto, con todo instalado, nos salió entre 10.950 y 21.500 €.

## 1. RAID 1 antes de instalar Windows Server

El RAID 1 hace que si un disco se rompe la clínica siga funcionando con el otro. Lo montamos con `diskpart` desde el propio instalador, antes de instalar el sistema, para que Windows quedara directamente sobre el espejo.

Primero comprobamos los dos discos de 100 GB:

![Los dos discos vistos desde diskpart](capturas/01-diskpart-discos.png)

Los limpiamos por si tenían algo y los convertimos a dinámicos, que es lo que permite crear volúmenes en espejo:

![clean y convert dynamic en los dos discos](capturas/02-diskpart-dinamicos.png)

Creamos dos volúmenes en espejo entre los discos 0 y 1: uno de 550 MB para la partición reservada del sistema y otro con el resto del disco para Windows:

![Volumen en espejo de 550 MB para la partición reservada](capturas/03-diskpart-espejo-reservado.png)

![Volumen en espejo para Windows con el resto del disco](capturas/04-diskpart-espejo-windows.png)

![Los dos volúmenes en estado "Reflejar"](capturas/05-diskpart-volumenes.png)

Después marcamos la partición reservada como activa en los dos discos y usamos `retain` en los volúmenes para que el instalador pudiera usarlos. Al instalar, ya aparecían las particiones de los dos discos:

![El instalador mostrando las particiones de los dos discos](capturas/06-instalacion-unidades.png)

Con el sistema ya instalado, en Administración de discos se ven los dos discos con los volúmenes reflejados:

![Administración de discos con los volúmenes reflejados en los dos discos](capturas/07-raid1-resultado.png)

## 2. Preparar el servidor para Active Directory

Cambiamos el nombre del equipo a `PFSRV`, más fácil de identificar en la red, y le pusimos IP estática con el DNS apuntando a sí mismo. La IP fija hace que el servidor esté siempre en la misma dirección, y el DNS propio es necesario porque el controlador de dominio tiene que resolver su propio dominio.

![IP estática y DNS apuntando al propio servidor](capturas/08-ip-estatica.png)

## 3. Dominio ad.vetpf.com

Instalamos el rol de Servicios de dominio de Active Directory y promocionamos el servidor a controlador de dominio. Como no había nada antes, creamos un bosque nuevo:

![Creación del bosque nuevo con el dominio ad.vetpf.com](capturas/09-nuevo-bosque.png)

![Nombre NetBIOS del dominio](capturas/10-netbios.png)

Tras reiniciar, el servidor ya aparecía como parte del dominio:

![El servidor PFSRV dentro del dominio ad.vetpf.com](capturas/11-servidor-dominio.png)

## 4. Clientes Windows 11 y RSAT

Unimos el cliente Windows 11 Pro al dominio desde la configuración avanzada del equipo:

![Mensaje de unión correcta al dominio](capturas/12-cliente-unido.png)

En el cliente instalamos las herramientas RSAT, para poder crear usuarios o administrar el servidor sin tener que trabajar directamente en él:

![RSAT de Active Directory y del Administrador del servidor instaladas](capturas/13-rsat.png)

## 5. Unidades organizativas, grupos y usuarios

Un solo bosque, porque la clínica solo tiene una sede, y una unidad organizativa por departamento, porque las necesidades de acceso se parecen más dentro de un departamento que dentro de un mismo espacio físico:

![Estructura de unidades organizativas](capturas/14-unidades-organizativas.png)

Las UO sirven para organizar y aplicar GPO, y los grupos para dar permisos. Hicimos un grupo por departamento:

![Unidades organizativas y grupos de seguridad](capturas/15-grupos.png)

Para las contraseñas creamos una GPO con complejidad obligatoria, un mínimo de 8 caracteres y caducidad a los 90 días:

![GPO de definición de contraseñas](capturas/16-gpo-contrasenas.png)

Los usuarios nuevos reciben una contraseña temporal y tienen que cambiarla en el primer inicio de sesión, así solo la conoce el propio usuario:

![Usuario con la opción de cambiar la contraseña en el siguiente inicio de sesión](capturas/17-usuario-cambiar-contrasena.png)

## 6. Carpetas compartidas y permisos

En el servidor creamos la carpeta `Veterinaria` con una subcarpeta por departamento. Clínica tiene dentro Enfermería y Medicina:

![Carpetas de los departamentos](capturas/18-carpetas-departamentos.png)

![Subcarpetas de Clínica](capturas/19-carpeta-clinica.png)

Compartimos cada carpeta desde Propiedades, en Uso compartido avanzado:

![Carpeta Administración compartida en \\PFSRV\Administracion](capturas/20-compartir-administracion.png)

Los permisos los dimos por grupo y quitamos la herencia para que no se colaran permisos que no queríamos:

| Carpeta | Pueden modificar | Solo lectura |
|---|---|---|
| Administración | gAdmi | gDireccion |
| Medicina | gVeterinarios | gEnfermeria |
| Enfermería | gEnfermeria | gVeterinarios |
| Dirección, Recepción, Mantenimiento | Solo su departamento | |
| Común | Todos | |

Por ejemplo, en Administración, Dirección puede leer pero solo el grupo de Administración puede modificar:

![Permisos de Administración: lectura para gDireccion y modificar para gAdmi](capturas/21-permisos-administracion.png)

Y en Medicina, los veterinarios modifican y enfermería solo consulta:

![Permisos de Medicina: modificar para gVeterinarios y lectura para gEnfermeria](capturas/22-permisos-medicina.png)

En Común pueden modificar todos los grupos, pero con CREATOR OWNER cada uno solo puede modificar lo que ha creado él:

![Permisos de la carpeta Común](capturas/23-permisos-comun.png)

También compartimos dos impresoras, la de Recepción y la de Administración, y cada una solo la puede usar su departamento. Desde un cliente, al entrar en `\\PFSRV` se ven las carpetas y las impresoras:

![Carpetas e impresoras compartidas vistas desde la red](capturas/24-recursos-en-red.png)

## 7. Copias de seguridad

El RAID no sustituye a las copias: si alguien borra un archivo, se borra en los dos discos a la vez. Por eso propusimos una política basada en la regla 3-2-1:

| Aspecto | Política |
|---|---|
| Frecuencia | Completa los domingos e incremental de lunes a sábado |
| Retención | Las 4 últimas completas y 7 incrementales, más un archivo mensual durante un año |
| Dónde | Disco externo USB y otra copia fuera de la clínica (disco rotado o nube), cifradas |
| Pruebas | Semanal con un archivo al azar, mensual con restauración completa y anual desde la copia externa |

## 8. Web y base de datos

Como servicio extra hicimos la web de la clínica y una base de datos para guardar las citas. Todo va en un servidor Ubuntu con Apache, PHP 8.3 y MySQL (LAMP).

### La web

Cuatro páginas en PHP con una hoja de estilos común, adaptada también a móvil:

| Página | Qué tiene |
|---|---|
| `index.php` | Inicio con la presentación de la clínica |
| `animales.php` | Especialidades: perros, gatos, monos y roedores |
| `ubicacion.php` | Dirección en Madrid con Google Maps, horarios y contacto |
| `registro.php` | Formulario para pedir cita, conectado a la base de datos |

![Página de inicio](capturas/25-web-inicio.png)

![Página de especialidades](capturas/26-web-animales.png)

![Página de ubicación con el mapa](capturas/27-web-ubicacion.png)

![Formulario para reservar cita](capturas/28-web-registro.png)

### La base de datos

En MySQL creamos la base de datos `patitas_felices` con una tabla para las citas:

```sql
CREATE DATABASE patitas_felices;
USE patitas_felices;

CREATE TABLE pacientes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre_mascota VARCHAR(100) NOT NULL,
  especie VARCHAR(50) NOT NULL,
  nombre_dueno VARCHAR(100) NOT NULL,
  fecha_cita DATE NOT NULL
);
```

### Cómo se conectan

1. `registro.php` recibe los datos del formulario por POST.
2. Se conecta a MySQL con la extensión MySQLi.
3. Guarda la cita en la tabla `pacientes` con un `INSERT`.
4. Si se ha guardado bien, muestra el mensaje de confirmación.

![Mensaje de confirmación después de reservar](capturas/29-web-reserva-confirmada.png)

Y la cita aparece en la tabla:

![Las citas guardadas en la tabla pacientes](capturas/30-bd-tabla-pacientes.png)

### Por qué el servidor de la web va aparte

Decidimos no unir el Ubuntu de la web al dominio de Windows Server:

- Si el servidor web está en otra red, unirlo al dominio obliga a mantener una VPN y a cambiarle el DNS, y cada acceso tendría que validarse contra el servidor Windows, lo que haría la web más lenta.
- Con su propia base de datos local, la web sigue recogiendo citas aunque se caiga la conexión con el servidor de la clínica.

Para el personal, sistemas modifica la web por SFTP, y recepción solo consulta las citas desde el navegador, con un usuario de MySQL que solo tiene permiso de lectura (`GRANT SELECT`), así no pueden borrar ni cambiar datos por error.

## Lo que aprendimos

- Montar el RAID antes de instalar el sistema evita tener que migrarlo después.
- Las UO organizan y los grupos dan permisos; mezclar las dos cosas complica la administración.
- Quitar la herencia y dar los permisos por grupo hace que sea fácil saber quién puede entrar en cada carpeta.
- Separar la web del servidor de la clínica y darle a cada usuario de la base de datos solo los permisos que necesita reduce lo que puede salir mal.
