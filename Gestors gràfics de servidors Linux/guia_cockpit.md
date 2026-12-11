# Guia bàsica: Cockpit a Ubuntu Server

**Alumne:** Jean David Colombo  
**Gestor assignat:** Cockpit  
**Data:** 11/12/2026

## 1. Equip utilitzat

- **Servidor:** Ubuntu Server 26.04.1 LTS amb el nom `sox-jdc`.
- **Virtualització:** VirtualBox 7.2.10 i una màquina creada amb el fitxer `.OVA` anterior.
- **NAT:** `enp0s3` amb la IP 10.0.2.15.
- **Host-only:** `enp0s8` amb la IP 192.168.56.101.
- **Ordinador:** Windows 11 amb Microsoft Edge i IP 192.168.56.1.
- **Cockpit:** versió 360-1, disponible al repositori oficial d'Ubuntu.
- **Accés:** HTTPS al port 9090.

![Informació del servidor](IMG/01_servidor_info.png)

## 2. Instal·lació

Cockpit està als repositoris d'Ubuntu, per això s'instal·la amb `apt`. També es pot activar el tallafoc per permetre l'accés al port 9090.

```bash
sudo apt update
apt-cache policy cockpit
sudo apt install -y cockpit
sudo systemctl enable --now cockpit.socket
systemctl status cockpit.socket
ss -tlnp | grep 9090
sudo ufw allow 9090/tcp
sudo ufw status
```

S'instal·len els components principals de Cockpit, com el servidor web, el sistema de connexió interna i els mòduls de xarxa, discos i paquets.

![Paquets de Cockpit instal·lats](IMG/03_cockpit_apt_install.png)

![Servei cockpit.socket actiu i escoltant al port 9090](IMG/04_cockpit_servei_port.png)

## 3. Problemes i solució

### Instal·lació interrompuda

La primera vegada que es va executar `apt` no es va poder acabar perquè el servidor havia estat exportat amb actualitzacions automàtiques pendents. La configuració de dpkg havia quedat incompleta i el servei de Cockpit no existia.

Es va arreglar amb:

```bash
sudo dpkg --configure -a
sudo apt install -y cockpit
```

![Error de dpkg en el primer intent](IMG/02_cockpit_incidencia_dpkg.png)

### Actualitzacions automàtiques

A vegades el sistema indicava que dpkg estava bloquejat per `unattended-upgrade`. No s'ha d'esborrar el bloqueig ni aturar el procés; cal esperar que acabi.

### Avís del certificat

Quan s'obra `https://192.168.56.101:9090`, Microsoft Edge mostra que la connexió no és privada. Això passa perquè Cockpit utilitza un certificat autofirmat.

En el laboratori es pot continuar des de **Configuració avançada**. En una xarxa real cal utilitzar un certificat d'una autoritat, com per exemple Let's Encrypt.

![Avís de certificat autofirmat](IMG/11_cockpit_avis_certificat.png)

### Accés limitat

Després d'iniciar sessió, Cockpit pot mostrar el mode d'accés limitat. Per modificar el sistema cal prémer **Habilitar el acceso administrativo** i escriure la contrasenya de `sudo`. L'usuari ha de pertànyer al grup `sudo`.

![Mode d'accés limitat](IMG/20_cockpit_dashboard.png)
![Accés administratiu activat](IMG/21_cockpit_acces_administratiu.png)

## 4. Accedir a Cockpit

A l'ordinador amfitrió s'ha d'obrir aquesta adreça:

**https://192.168.56.101:9090**

Es fan servir els usuaris i les contrasenyes del servidor Linux. No cal crear un usuari especial només per Cockpit.

![Pantalla de login de Cockpit](IMG/12_cockpit_login.png)

## 5. Què permet fer Cockpit

Cockpit mostra el sistema per una pàgina web i utilitza les eines pròpies d'Ubuntu. Les modificacions són reals i també es poden comprovar des del terminal.

| Secció | Funció |
|---|---|
| Visión global | Veure CPU, memòria, maquinari i estat del sistema |
| Registros | Consultar els registres de systemd |
| Almacenamiento | Administrar discos, particions i muntatges |
| Redes | Veure interfícies, IP i configuració de xarxa |
| Cuentas | Crear i modificar usuaris i grups |
| Servicios | Arrencar, aturar i activar serveis |
| Actualizaciones | Instal·lar actualitzacions |
| Terminal | Utilitzar una terminal dins del navegador |
| Métricas | Consultar gràfics de rendiment |

![Serveis de systemd](IMG/2A_cockpit_serveis.png)
![Mètriques i històric](IMG/2C_cockpit_metriques.png)

## 6. Exercicis realitzats

### 6.1 Crear un grup

A **Cuentas → Crear nuevo grupo** s'ha escrit `nuvolclar`. Cockpit ha creat el grup amb el GID 1002.

![Formulari de crear grup](IMG/23_cockpit_crear_grup.png)
![Grup nuvolclar creat](IMG/24_cockpit_grup_creat.png)

### 6.2 Crear un usuari

A **Cuentas → Crear una cuenta** s'han indicat aquestes dades:

- Nom complet: `Tecnic Cockpit`
- Nom d'usuari: `tecnic.cockpit`
- Contrasenya: introduïda dues vegades

Cockpit ha creat el directori personal `/home/tecnic.cockpit` i ha assignat l'UID 1001.

![Formulari de crear compte](IMG/25_cockpit_crear_compte.png)
![Fitxa del compte creat](IMG/27_cockpit_fitxa_compte.png)

### 6.3 Afegir l'usuari al grup

A la fitxa de l'usuari s'ha obert el camp **Grupos**, s'ha escrit `nuvol` i s'ha seleccionat `nuvolclar`. El canvi s'ha aplicat immediatament.

![Usuari afegit al grup nuvolclar](IMG/29_cockpit_grup_afegit.png)

### 6.4 Canviar la contrasenya

A la fitxa de l'usuari s'ha seleccionat **Establecer contraseña** i s'ha escrit la nova contrasenya dues vegades. El programa ha indicat que era «Contraseña excelente».

![Canvi de contrasenya](IMG/29b_cockpit_canviar_contrasenya.png)

### 6.5 Comprovar el resultat

Des de la terminal de Cockpit s'ha comprovat que l'usuari pertanyia al grup correcte:

```bash
id tecnic.cockpit
sudo chage -l tecnic.cockpit | head -1
```

La sortida ha confirmat l'UID 1001 i el grup `nuvolclar` amb GID 1002. També s'ha vist que la contrasenya es va modificar el dia 11 de desembre de 2026.

![Verificació al terminal de Cockpit](IMG/2B_cockpit_terminal_verificacio.png)

## 7. Conclusió

- **Instal·lació:** senzilla i ràpida perquè està als repositoris d'Ubuntu.
- **Ús:** clar i fàcil perquè les accions habituals es fan amb uns pocs clics.
- **Seguretat:** utilitza HTTPS i els comptes de Linux. Les accions administratives necessiten permisos de `sudo`.
- **Limitació:** no gestiona tots els serveis amb una pàgina pròpia. Per a algunes configuracions cal usar la terminal o afegir mòduls.
