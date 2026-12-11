# Guia de Webmin a Ubuntu Server

**Alumne:** Biel Estruch  
**Gestor:** Webmin  
**Data:** 11/12/2026

## 1. Ordinadors i dades utilitzades

- El servidor té Ubuntu Server 26.04.1 LTS i el nom `sox-jdc`.
- Utilitzem VirtualBox 7.2.10 i una màquina creada a partir de l'arxiu `.OVA` anterior.
- La xarxa NAT té la IP 10.0.2.15 a `enp0s3`.
- La xarxa Host-only té la IP 192.168.56.101 a `enp0s8`.
- El Windows 11 de l'amfitrió té la IP 192.168.56.1 i utilitzem Microsoft Edge.
- Webmin té la versió 2.680 i el tema *Authentic* 26.80.
- La pàgina s'obra amb HTTPS i el port 10000.

## 2. Instal·lar Webmin

Webmin no està als repositoris normals d'Ubuntu. Primer cal descarregar i executar l'script oficial que configura el seu repositori. Després es pot instal·lar amb `apt`.

```bash
cd /tmp
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
head webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
sudo apt install --install-recommends webmin
systemctl status webmin
ss -tlnp | grep 10000
```

La instal·lació incorpora Perl, mòduls de Perl i OpenSSL. Webmin utilitza el programa `miniserv.pl` com a servidor web.

![Script oficial de repositori i instal·lació](IMG/05_webmin_script_oficial.png)
![Servei webmin actiu i port 10000](IMG/06_webmin_servei_port.png)

## 3. Problemes que van aparèixer

### El gestor de paquets estava ocupat

Un procés de `unattended-upgrades` estava instal·lant 194 actualitzacions i va bloquejar dpkg. La solució va ser esperar que les actualitzacions acabessin. No cal esborrar els fitxers de bloqueig.

### Avís del certificat

Webmin crea un certificat SSL automàtic i autofirmat. Per això el navegador mostra que la connexió no és privada.

A la pràctica es pot continuar des de l'opció avançada. En una xarxa real convé configurar un certificat vàlid des de:

**Webmin → Webmin Configuration → SSL Encryption**

També es pot utilitzar Let's Encrypt.

![Avís de certificat](IMG/13_webmin_avis_certificat.png)

### Altres avisos

- Ubuntu munta `/tmp` a la memòria RAM i, per això, Webmin mostra que és un `tmpfs`.
- Les actualitzacions poden instal·lar un kernel nou i Webmin demanar reiniciar el servidor.
- Tots aquests avisos són normalment informatius i no impedeixen accedir al panell.

## 4. Entrar a Webmin

Des de Windows s'ha d'obrir:

**https://192.168.56.101:10000**

Es pot iniciar sessió amb `root` o amb un usuari que pertanyi al grup `sudo` i que tingui una contrasenya al sistema.

![Login de Webmin](IMG/14_webmin_login.png)

El primer panell, anomenat Dashboard, mostra CPU, memòria, disc, processos i actualitzacions disponibles.

![Dashboard de Webmin](IMG/30_webmin_dashboard.png)

## 5. Funcions principals

Webmin és un programa web escrit en Perl. Les opcions estan dividides en mòduls. Cada mòdul edita la configuració del sistema o d'un servei, sense haver d'escriure sempre les ordres manualment.

| Apartat | Permet fer |
|---|---|
| Webmin | Configurar el propi Webmin, els usuaris, els mòduls i la llengua |
| System | Crear usuaris i grups, canviar contrasenyes i gestionar serveis |
| Servers | Administrar SSH, Apache, Samba, DNS, MySQL i altres programes |
| Tools | Obrir una terminal, editar fitxers i pujar o descarregar arxius |
| Networking | Configurar xarxa i tallafoc |
| Hardware | Veure discos, particions, RAID i configuració del sistema |
| Cluster | Gestionar diversos servidors des d'un únic lloc |

![Menú System](IMG/31a_webmin_menu_system.png)
![Systemd Services and Units](IMG/39_webmin_serveis.png)

## 6. Practiques realitzades

### 6.1 Crear un grup

A **System → Users and Groups → Local Groups** s'ha obert l'opció **Create a new group** i s'ha escrit:

- Nom del grup: `suport`
- GID: 1003

No s'ha posat contrasenya al grup.

![Mòdul Users and Groups](IMG/31_webmin_users_groups.png)
![Formulari Create Group](IMG/32_webmin_crear_grup.png)

### 6.2 Crear un usuari

A **Local Users → Create a new user** s'han posat aquestes dades:

- Nom d'usuari: `tecnic.webmin`
- Nom real: `Tecnic Webmin`
- Terminal: `/bin/bash`
- Contrasenya: introduïda per l'administrador
- Grup principal: un grup nou amb el mateix nom
- Grup secundari: `suport`
- Directori personal: creat amb les plantilles de `/etc/skel`

![Formulari Create User: grups i opcions de creació](IMG/34_webmin_crear_usuari.png)
![Fitxa de l'usuari creat](IMG/35b_webmin_fitxa_usuari.png)

Després es pot veure que `tecnic.webmin` forma part del grup `suport`.

![Grup suport amb el membre tecnic.webmin](IMG/33_webmin_grup_creat.png)

### 6.3 Canviar la contrasenya

A **System → Change Passwords** s'ha seleccionat `tecnic.webmin`. Després s'ha escrit la nova contrasenya dues vegades i s'ha acceptat el canvi.

L'opció **Change password in other modules** també pot modificar la contrasenya en serveis com Samba o MySQL.

![Llista de Change Passwords](IMG/36_webmin_change_passwords.png)
![Formulari de canvi de contrasenya](IMG/37_webmin_canviar_contrasenya.png)
![Contrasenya canviada correctament](IMG/38_webmin_contrasenya_canviada.png)

### 6.4 Comprovar els resultats

Des del terminal del servidor s'han executat aquestes ordres:

```bash
id tecnic.webmin
sudo chage -l tecnic.webmin | head -1
```

La informació ha confirmat que l'usuari pertany als grups `suport` i `tecnic.webmin`, i que la contrasenya es va canviar el 11/12/2026.

## 7. Conclusió

- **Instal·lació:** és fàcil, però primer cal afegir el repositori de Webmin.
- **Ús:** té molts apartats i al principi pot semblar una mica complicat.
- **Funcions:** permet gestionar usuaris, serveis, xarxa, discs i molts altres elements sense escriure totes les ordres manualment.
- **Seguretat:** usa HTTPS i els permisos de root o sudo. Cal mantenir-lo actualitzat i no obrir el port 10000 a Internet sense protecció.
