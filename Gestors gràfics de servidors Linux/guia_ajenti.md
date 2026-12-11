# Practica amb Ajenti a Ubuntu Server

**Alumne:** Jean David Colombo  
**Gestor triat:** Ajenti  
**Data:** 11/12/2026

## 1. Configuració inicial

| Component | Descripció |
|---|---|
| Sistema | Ubuntu Server 26.04.1 LTS, equip `sox-jdc` |
| Máquina virtual | VirtualBox 7.2.10; construïda amb la `.OVA` utilitzada prèviament |
| Targetes de xarxa | NAT (`enp0s3`, 10.0.2.15) i Host-only (`enp0s8`, 192.168.56.101) |
| Ordinador amfitrió | Windows 11 i Microsoft Edge (192.168.56.1) |
| Aplicació | Ajenti 2.2.18, instal·lada en Python dins `/opt/ajenti` |
| Connexió | HTTPS al port 8000 |

## 2. Procés d’instal·lació

Ajenti no forma part dels repositoris normals d’Ubuntu. Per això es fa servir el seu script oficial `install-venv.sh`, descarregat des de GitHub. Aquest programa prepara el sistema, crea l’entorn virtual de Python i instal·la el panell, els complements i el servei de systemd.

```bash
cd /tmp
curl -o ajenti-install.sh https://raw.githubusercontent.com/ajenti/ajenti/master/scripts/install-venv.sh
less ajenti-install.sh
sudo bash ajenti-install.sh

# Arregl per Ubuntu 26.04
sed "s/python3-apt ntpdate/python3-apt ntpsec-ntpdate/" ajenti-install.sh > ajenti-install-fix.sh
diff ajenti-install.sh ajenti-install-fix.sh
sudo bash ajenti-install-fix.sh

systemctl status ajenti
ss -tlnp | grep 8000
```

Entre les eines necessàries hi ha compiladors, paquets de desenvolupament de Python i diverses llibreries. El programa també instal·la `ajenti-panel`, `gevent`, `socketio` i complements com dashboard, configuració, terminal, gestor de fitxers, paquets i serveis.

![Script corregit](IMG/08_ajenti_solucio_script.png)
![Instal·lació completada](IMG/09_ajenti_instalacio_ok.png)
![Servei ajenti i ports dels tres gestors](IMG/10_ajenti_servei_ports.png)

## 3. Problemes apareguts i resolucions

### 3.1 Compatibilitat del programa d’instal·lació

En executar l’script sense canvis en Ubuntu 26.04 apareixen dos errors. El sistema identifica `/etc/debian_version` com `forky/sid`, de manera que l’instal·lador escull una branca antiga i demana el paquet `ntpdate`, ja substituït per `ntpsec-ntpdate`.

**Solució:** es va crear una còpia del script i es va substituir `ntpdate` per `ntpsec-ntpdate` amb `sed`. El canvi es va revisar amb `diff` abans d’executar la còpia corregida.

![Error de l'script oficial](IMG/07_ajenti_incidencia_ntpdate.png)

### 3.2 Tancament inesperat de la sessió

En dues ocasions Ajenti ha deixat la sessió sense identificar l’usuari. El registre de `journalctl -u ajenti` indicava que `unattended-upgrades` havia instal·lat actualitzacions i que `needrestart` havia reiniciat el servei.

**Solució temporal:** el servei es va excloure de `needrestart` mitjançant un fitxer de configuració a `/etc/needrestart/conf.d/`. Després es va tornar a iniciar la sessió.

### 3.3 Missatge «Superuser access required»

Quan s’intenta obrir **Plugins** o **Services** sense privilegis, Ajenti mostra «Superuser access required». Cal obrir el menú de l’usuari situat a la part superior dreta, prémer **Elevate** i tornar a introduir la contrasenya. Quan l’operació té èxit, la inicial de l’usuari es transforma en una **R**.

![Menú d'usuari amb Elevate](IMG/42_ajenti_menu_usuari.png)
![Pantalla d'autenticació per elevar](IMG/43_ajenti_elevate.png)

### 3.4 Pèrdua de caràcters i avís SSL

Si les ordres s’escriuen massa ràpidament, la terminal pot perdre alguna tecla. Per això convé escriure lentament i revisar l’ordre abans d’acceptar-la.

Ajenti utilitza el certificat automàtic `/etc/ajenti/ajenti.pem`. Com que és autofirmat, el navegador mostra l’avís «La connexió no és privada».

![Avís de certificat](IMG/15_ajenti_avis_certificat.png)

## 4. Entrada al panell

Des de Windows s’accedeix mitjançant **`https://192.168.56.101:8000`**. Qualsevol usuari existent al servidor pot iniciar sessió, ja que `/etc/ajenti/config.yml` té activada l’autenticació local i la concessió temporal de sudo.

![Login d'Ajenti](IMG/16_ajenti_login.png)
![Dashboard](IMG/40_ajenti_dashboard.png)

## 5. Disponibilitat i capacitat dels complements

El panell combina Python, gevent i socket.io al servidor amb AngularJS a la interfície web. Les seves capacitats depenen de plugins que es poden administrar amb el mateix sistema.

| Secció | Utilitat |
|---|---|
| Dashboard | Presenta hostname, temps encès, ús de CPU, memòria i càrrega |
| Plugins | Consulta, afegeix o elimina complements; requereix elevació |
| Settings | Canvia port, HTTPS, autenticació i 2FA |
| File Manager | Explora el disc i permet pujar, descarregar o modificar fitxers |
| Notepad | Edita textos amb colors segons la sintaxi |
| Terminal | Obre una consola bash dins del navegador |
| Services | Gestiona serveis systemd i necessita permisos elevats |
| Packages | Manté paquets d’APT i pip |

S’ha comprovat que no existeix un complement per crear o modificar usuaris i grups del sistema. El paquet `ajenti.plugin.users` no està disponible i `auth_users` només administra comptes propis d’Ajenti. Aquesta tasca s’ha de realitzar obligatòriament des de la terminal web.

![Plugins instal·lats (elevat com a root)](IMG/45_ajenti_plugins.png)
![Pàgina de Terminals](IMG/47_ajenti_terminal_llista.png)

## 6. Exercicis pràctics

### 6.1 Crear un grup i donar-lo a un usuari

Des de **Terminal → Open a new terminal**:

```bash
sudo groupadd administracio && getent group administracio
sudo useradd -m -s /bin/bash -c TecnicAjenti -G administracio tecnic.ajenti
id tecnic.ajenti
```

![Crear grup i usuari al terminal d'Ajenti](IMG/48_ajenti_terminal_crear_usuari_grup.png)

### 6.2 Establir la clau d’accés

Quan `useradd` crea el compte, aquest queda bloquejat, és a dir, sense una contrasenya activa. Per activar-lo s’utilitza `chpasswd`:

```bash
sudo passwd -S tecnic.ajenti
echo 'tecnic.ajenti:<contrasenya>' | sudo chpasswd
sudo passwd -S tecnic.ajenti
sudo chage -l tecnic.ajenti | head -1
```

Abans del canvi, `passwd -S` indica `L` i el compte queda bloquejat. En acabar, la resposta passa a `P`, que significa que ja té una contrasenya definida.

![Contrasenya assignada: L → P](IMG/49_ajenti_terminal_contrasenya.png)

## 7. Conclusió

- **Instal·lació:** Ajenti és el gestor més difícil d’instal·lar. Necessita una modificació a Ubuntu 26.04 i incorpora moltes eines i llibreries de compilació.
- **Ús quotidiano:** la interfície és clara i ordenada, però ofereix menys opcions que altres gestors i exigeix elevar els permisos per fer moltes tasques.
- **Gestió del sistema:** no disposa d’eines gràfiques per controlar usuaris, grups, xarxa o discos. La terminal web acaba fent gairebé el mateix que una connexió SSH.
- **Seguretat:** incorpora HTTPS, autenticació de dos factors i autenticació elevada a root, tot i que el projecte té menys manteniment aparent que Cockpit o Webmin.
