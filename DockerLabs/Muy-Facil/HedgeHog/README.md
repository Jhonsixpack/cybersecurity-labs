# HedgeHog - DockerLabs

## Creada por: AnkbNikas

##Información: 
- Laboratorio para practicar fuerza bruta SSH y escalada de privilegios mediante movimiento entre usuarios.

## Información general

- Plataforma: DockerLabs

![Información general](Evidencias/Inicio.png)

- Dificultad: Muy fácil
- Sistema operativo: Linux
- Fecha: 03/12/2026
- Estado: En progreso

## Verificación de conectividad

```
┌──(kali㉿kali)-[~/Documentos/DOCKER-LABS/hedgehog]
└─$ ping 172.17.0.2        
PING 172.17.0.2 (172.17.0.2) 56(84) bytes of data.
64 bytes from 172.17.0.2: icmp_seq=1 ttl=64 time=0.106 ms
64 bytes from 172.17.0.2: icmp_seq=2 ttl=64 time=0.039 ms
64 bytes from 172.17.0.2: icmp_seq=3 ttl=64 time=0.079 ms
64 bytes from 172.17.0.2: icmp_seq=4 ttl=64 time=0.049 ms
64 bytes from 172.17.0.2: icmp_seq=5 ttl=64 time=0.094 ms
64 bytes from 172.17.0.2: icmp_seq=6 ttl=64 time=0.095 ms
^C
--- 172.17.0.2 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5104ms
rtt min/avg/max/mdev = 0.039/0.077/0.106/0.024 ms

```

## 1. Reconocimiento

- Comando usado
```
┌──(kali㉿kali)-[~/Documentos/DOCKER-LABS/hedgehog]
└─$ nmap -p- --open -sV -sC 172.17.0.2
```
- Resultado
```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.5 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 34:0d:04:25:20:b6:e5:fc:c9:0d:cb:c9:6c:ef:bb:a0 (ECDSA)
|_  256 05:56:e3:50:e8:f4:35:96:fe:6b:94:c9:da:e9:47:1f (ED25519)
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
|_http-server-header: Apache/2.4.58 (Ubuntu)
|_http-title: Site doesn't have a title (text/html).
MAC Address: 6A:E7:1F:CB:C5:2F (Unknown)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 7.41 seconds
```
## 2. Enumeración

### 2.1 Escaneo de puertos y servicios con Nmap

Se realizó un escaneo de todos los puertos TCP para identificar aquellos que se encontraban abiertos, así como los servicios y versiones que estaban ejecutándose.

**Comando utilizado:**

```bash
nmap -p- --open -sV -sC 172.17.0.2
```

**Resultados obtenidos:**

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.5 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
|_http-server-header: Apache/2.4.58 (Ubuntu)
|_http-title: Site doesn't have a title (text/html).
```

**Análisis de resultados:**

Se identificaron dos puertos abiertos:

* **Puerto 22 (SSH):** ejecuta OpenSSH 9.6p1 sobre Ubuntu. Permite conexiones remotas mediante SSH.
* **Puerto 80 (HTTP):** ejecuta Apache 2.4.58 sobre Ubuntu. Aloja un servicio web sin título configurado.
### 2.2 Enumeración Web (Puerto 80)

Se identificaron las tecnologías del servidor web mediante `whatweb` y se inspeccionó el contenido de la página principal utilizando `curl`.

**Comandos utilizados:**

```bash
whatweb 172.17.0.2:80
curl -s [http://172.17.0.2:80](http://172.17.0.2:80)
```

**Resultados obtenidos:**

```text
[http://172.17.0.2:80](http://172.17.0.2:80) [200 OK] Apache[2.4.58], Country[RESERVED][ZZ], HTTPServer[Ubuntu Linux][Apache/2.4.58 (Ubuntu)], IP[172.17.0.2]
```

```text
tails
```
**Análisis de resultados:**

- **Puerto 80 (HTTP):** responde con estado `200 OK` ejecutando Apache 2.4.58 sobre Ubuntu sin frameworks adicionales expuestos.
- **Respuesta del servidor (`/`):** devuelve únicamente la cadena `tails`, lo cual apunta a un posible nombre de usuario válido para enumerar o realizar fuerza bruta sobre el servicio SSH.

### 2.3 Validación manual de usuario en SSH

A partir del posible nombre de usuario identificado en la enumeración web (`tails`), se verifica si el servicio SSH acepta intentos de autenticación para dicha cuenta mediante pruebas manuales con credenciales comunes (`admin`, `root`):

```bash
┌──(kali㉿kali)-[~/Documentos/DOCKER-LABS/hedgehog]
└─$ ssh tails@172.17.0.2
tails@172.17.0.2's password: 
Permission denied, please try again.
tails@172.17.0.2's password: 
Permission denied, please try again.
```

### 2.3 Validación manual de usuario en SSH

A partir del posible nombre de usuario identificado en la enumeración web (`tails`), se verifica si el servicio SSH acepta intentos de autenticación para dicha cuenta mediante pruebas manuales con credenciales comunes (`admin`, `root`):

```bash
┌──(kali㉿kali)-[~/Documentos/DOCKER-LABS/hedgehog]
└─$ ssh tails@172.17.0.2
tails@172.17.0.2's password: 
Permission denied, please try again.
tails@172.17.0.2's password: 
Permission denied, please try again.
```

#### Resumen de la prueba

| Parámetro | Detalle |
| :--- | :--- |
| **Servicio objetivo** | SSH (`22/tcp`) |
| **Usuario probado** | `tails` |
| **Credenciales probadas** | `admin`, `root` |
| **Estado del servicio** | Autenticación por contraseña habilitada (`Permission denied`) |

> **Conclusión:** El servicio SSH solicita contraseña para el usuario `tails` sin rechazar la conexión, lo que confirma un vector viable para ejecutar un ataque de fuerza bruta automatizado con diccionario.
