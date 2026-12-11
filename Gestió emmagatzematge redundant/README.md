# NF2 AA2 – Gestió d'emmagatzematge redundant

**Consultora:** EverPia · **Client:** bufet d'advocats (dades sensibles)

Es documenten dues proves amb VirtualBox i discos de 10 GB: **LVM a Zorin OS** i **Espais d'emmagatzematge a Windows 11**, amb redundància, alta disponibilitat i escalabilitat.

## 1. LVM amb Zorin OS

| Concepte | Descripció |
|---|---|
| **PV** | Disc o partició preparada amb `pvcreate`. |
| **VG** | Grup de PV creat amb `vgcreate`. |
| **LV** | Volum lògic creat amb `lvcreate`. |

### 1.1 Preparació dels discos

S'afegeixen dos discos VDI de 10 GB. Zorin OS els detecta com `/dev/sdb` i `/dev/sdc`.

![Creació del primer disc de 10 GB](img/linux_lvm/01.png)

![Creació del segon disc de 10 GB](img/linux_lvm/02.png)

```bash
lsblk
```

![lsblk amb sdb i sdc](img/linux_lvm/03.png)

### 1.2 Configuració inicial

Es creen els PV i el VG `vg_principal`, amb uns 20 GB:

```bash
sudo pvcreate /dev/sdb /dev/sdc
sudo pvs
sudo vgcreate vg_principal /dev/sdb /dev/sdc
sudo vgs
```

![pvcreate i vgcreate](img/linux_lvm/04.png)

### 1.3 Volum en mirall

Es crea un LV RAID 1: cada bloc té una còpia a l'altre disc.

```bash
sudo lvcreate --type raid1 -m 1 -L 8G -n lv_principal vg_principal
sudo lvs -a -o +devices
```

Si falla un disc, el volum continua operatiu i es pot reparar amb `lvconvert --repair`.

![Volum en mirall sincronitzant](img/linux_lvm/05.png)

### 1.4 Format i muntatge automàtic

Es formata en ext4 i s'obté l'UUID:

```bash
sudo mkfs.ext4 /dev/vg_principal/lv_principal
sudo mkdir -p /mnt/datos_principales
lsblk -f
sudo blkid /dev/vg_principal/lv_principal
```

![lsblk -f amb el volum en ext4](img/linux_lvm/07.png)

![blkid del volum](img/linux_lvm/08.png)

A `/etc/fstab` s'afegeix:

```
UUID=758079bc-1e1f-4ad2-b34e-f5059701338b  /mnt/datos_principales  ext4  defaults  0  2
```

![Línia de fstab](img/linux_lvm/09.png)

![df -h abans del muntatge](img/linux_lvm/10.png)

```bash
sudo mount -a
findmnt /mnt/datos_principales
```

![mount -a](img/linux_lvm/06.png)

![findmnt confirma el muntatge](img/linux_lvm/11.png)

### 1.5 Instantànies

S'afegeixen `/dev/sdd` i `/dev/sde` i s'amplia el VG a uns 40 GB:

```bash
sudo vgextend vg_principal /dev/sdd /dev/sde
sudo pvs
sudo vgs
```

![lsblk amb els discos nous](img/linux_lvm/12.png)

![vgextend](img/linux_lvm/13.png)

Es crea `lv_dades` a `/dev/sdd`, es formata i es munta:

```bash
sudo lvcreate -L 8G -n lv_dades vg_principal /dev/sdd
sudo mkfs.ext4 /dev/vg_principal/lv_dades
sudo mkdir -p /mnt/dades
sudo mount /dev/vg_principal/lv_dades /mnt/dades
```

![lv_dades muntat amb el primer fitxer](img/linux_lvm/14.png)

```bash
echo "Documento confidencial de everPia" | sudo tee /mnt/dades/document.txt
echo "Datos originales abans del snapshot" | sudo tee /mnt/dades/informe.txt
ls -lh /mnt/dades
cat /mnt/dades/document.txt
```

![Fitxers originals a lv_dades](img/linux_lvm/15.png)

![lv_dades a sdd i mirall al 100 %](img/linux_lvm/16.png)

Es crea un snapshot *copy-on-write* a `/dev/sde`:

```bash
sudo lvcreate -s -L 8G -n lv_snapshot /dev/vg_principal/lv_dades /dev/sde
sudo lvs
```

Se sobreescriu el fitxer per simular la corrupció:

```bash
echo "Datos Comprimidos" | sudo tee /mnt/dades/document.txt
cat /mnt/dades/document.txt
```

![Fitxer original danyat](img/linux_lvm/17.png)

Es desmunta i se fusiona el snapshot amb l'original:

```bash
sudo umount /mnt/dades
sudo lvconvert --merge /dev/vg_principal/lv_snapshot
sudo mount /dev/vg_principal/lv_dades /mnt/dades
cat /mnt/dades/document.txt
```

El snapshot desapareix i el fitxer torna al seu estat anterior.

![Snapshot fusionat amb lv_dades](img/linux_lvm/18.png)

### 1.6 Escalabilitat

Es lliura tot l'espai restant i s'amplia també el sistema de fitxers en calent:

```bash
sudo lvextend -r -l +100%FREE /dev/vg_principal/lv_dades
df -h /mnt/dades
```

El volum passa de 8 GB a 24 GB.

![lv_dades ampliat a 24 GB](img/linux_lvm/19.png)

---

## 2. Espais d'emmagatzematge a Windows 11

PowerShell, el Tauler de control i Configuració gestionen el pool, els discos i els espais virtuals.

### 2.1 Discos i pool

Amb 5 discos de 10 GB disponibles, es creen el pool `Grup10GB` amb els discos 1, 2 i 3:

```powershell
Get-StoragePool -IsPrimordial $true | ft FriendlyName,IsPrimordial,HealthStatus,Size
Get-PhysicalDisk | Sort-Object DeviceId | ft DeviceId,FriendlyName,SerialNumber,MediaType,CanPool

$discos = Get-PhysicalDisk | Where-Object { $_.DeviceId -in 1,2,3 }
New-StoragePool -FriendlyName Grup10GB -StorageSubSystemFriendlyName "Windows Storage*" -PhysicalDisks $discos
```

El pool té uns 28,5 GB útils.

![Discos físics disponibles](img/windows_storage_spaces/01_discos_fisicos_disponibles.png)

![Creació del pool amb 3 discos](img/windows_storage_spaces/02_creacion_grupo_3_discos.png)

### 2.2 Mirall doble

Es crea `Mirall2` amb dues còpies i es munta com `M:` en NTFS:

```powershell
New-VirtualDisk -StoragePoolFriendlyName Grup10GB -FriendlyName Mirall2 -ResiliencySettingName Mirror -NumberOfDataCopies 2 -Size 5GB -ProvisioningType Fixed
Get-VirtualDisk Mirall2 | Get-Disk | Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter M -UseMaximumSize | Format-Volume -FileSystem NTFS -NewFileSystemLabel Mirall
```

5 GB útils ocupen uns 10,5 GB del pool (50 % teòric, 48 % real).

![Espai en mirall de 2 còpies](img/windows_storage_spaces/03_espacio_espejo_2_discos.png)

### 2.3 Alta disponibilitat

Es crea un fitxer i se'n calcula el hash SHA-256:

```powershell
1..2000 | % { "Linia de prova alta disponibilitat $_" } | Set-Content M:\prova_HA.txt
Get-FileHash M:\prova_HA.txt -Algorithm SHA256
```

![Fitxer de prova i hash abans de la fallada](img/windows_storage_spaces/04_HA_fitxer_prova_abans.png)

En desconnectar un disc, l'espai queda degradat, però el fitxer i el hash continuen intactes.

![Disc desconnectat, dades accessibles](img/windows_storage_spaces/05_HA_disc_desconnectat_dades_accessibles.png)

![Tauler de control amb el mirall degradat](img/windows_storage_spaces/06_panel_control_mirall_degradat.png)

En reconnectar el disc i reparar l'espai, tot torna a estar saludable:

```powershell
Repair-VirtualDisk -FriendlyName Mirall2
```

![Disc reconnectat i espai reparat](img/windows_storage_spaces/07_HA_disc_reconnectat_reparat.png)

### 2.4 Paritat

Es crea `Paritat3` amb tres columnes i es munta com `P:`. Les dades ocupen dos discos i el tercer guarda la paritat XOR.

```powershell
New-VirtualDisk -StoragePoolFriendlyName Grup10GB -FriendlyName Paritat3 -ResiliencySettingName Parity -NumberOfColumns 3 -Size 8GB -ProvisioningType Fixed
```

La paritat tolera la fallada d'un disc i aprofita més espai que el mirall, però escriu més lentament.

| Espai | Útil | Ocupat | Eficiència real |
|---|---|---|---|
| Mirall2 | 5 GB | 10,5 GB | 48 % |
| Paritat3 | 8 GB | 14,5 GB | 55 % |

![Espai de paritat i eficiència](img/windows_storage_spaces/08_espacio_paridad_3_discos_eficiencia.png)

### 2.5 Mirall triple

Tres còpies toleren la fallada simultània de dos discos. Se sumen dos discos al pool i se'l reequilibra:

```powershell
Get-PhysicalDisk -CanPool $true | ft DeviceId,SerialNumber,CanPool
Add-PhysicalDisk -StoragePoolFriendlyName Grup10GB -PhysicalDisks (Get-PhysicalDisk -CanPool $true)
Optimize-StoragePool -FriendlyName Grup10GB
```

El pool passa a tenir 5 discos i uns 47,4 GB.

![Afegir 2 discos: pool amb 5 discos](img/windows_storage_spaces/09_afegir_2_discos_grup_5_discos.png)

![Pool reequilibrat entre els 5 discos](img/windows_storage_spaces/10_optimitzar_grup_reequilibri_5_discos.png)

Es crea `Mirall3` de 3 GB i es munta com `T:`:

```powershell
New-VirtualDisk -StoragePoolFriendlyName Grup10GB -FriendlyName Mirall3 -ResiliencySettingName Mirror -NumberOfDataCopies 3 -Size 3GB -ProvisioningType Fixed
```

3 GB útils ocupen 9,75 GB: eficiència real del 31 %.

![Mirall triple i eficiència](img/windows_storage_spaces/11_espejo_triple_5_discos_eficiencia.png)

### 2.6 Comparativa

| Tipus | Còpies | Discos que pot perdre | Discos mínims | Eficiència | Ús |
|---|---|---|---|---|---|
| Mirall doble | 2 | 1 | 2 | 50 % | Ús general |
| Paritat | 1 + paritat | 1 | 3 | 67 % | Arxius |
| Mirall triple | 3 | 2 | 5 | 33 % | Dades crítiques |

![Comparativa mirall, paritat i mirall triple](img/windows_storage_spaces/12_comparativa_espejo_paridad_espejo_triple.png)

### 2.7 Gestió i manteniment

Es consulta l'estat amb PowerShell:

```powershell
Get-StoragePool Grup10GB | ft FriendlyName,OperationalStatus,HealthStatus,Size,AllocatedSize
Get-PhysicalDisk | ft DeviceId,SerialNumber,Usage,OperationalStatus,HealthStatus
Get-VirtualDisk | ft FriendlyName,ResiliencySettingName,OperationalStatus,HealthStatus,Size
```

![Estat del pool, discos i espais](img/windows_storage_spaces/13_gestion_powershell_estado.png)

El Tauler de control i Configuració també permeten consultar i mantenir els espais:

![Tauler de control, tot correcte](img/windows_storage_spaces/14_gestion_panel_control_todo_correcto.png)

![Configuració: llista de grups](img/windows_storage_spaces/15_gestion_configuracion_espacios_almacenamiento.png)

![Configuració: detall del grup](img/windows_storage_spaces/16_gestion_configuracion_detalle_grupo.png)

Per retirar un disc amb avaries, primer se'l marca com `Retired` i es reparen els espais:

```powershell
Set-PhysicalDisk -SerialNumber VB63a67215-ee48d631 -Usage Retired
Get-VirtualDisk | Repair-VirtualDisk -AsJob
Get-StorageJob
```

![Disc retirat i dades reparades](img/windows_storage_spaces/17_mantenimiento_retirar_disco_reparar.png)

Windows impedeix retirar un disc si la redundància quedaria comprometuda. Després d'alliberar espai es pot eliminar:

```powershell
Remove-PhysicalDisk -StoragePoolFriendlyName Grup10GB -PhysicalDisks (Get-PhysicalDisk -SerialNumber VB63a67215-ee48d631)
```

![Windows protegeix les dades: capacitat insuficient](img/windows_storage_spaces/18_mantenimiento_windows_protege_datos_sin_capacidad.png)

El disc surt del pool i aquest queda amb 4 discos i uns 37,9 GB:

![Disc tret del pool: queden 4 discos](img/windows_storage_spaces/19_mantenimiento_disco_quitado_grupo_4_discos.png)

---

## 3. Conclusions

| Requisit | Linux (LVM) | Windows (Storage Spaces) |
|---|---|---|
| Alta disponibilitat | Mirall RAID 1 | Mirall o paritat |
| Recuperació | Snapshot i merge | Historial de fitxers / Shadow Copies |
| Escalabilitat | `vgextend` i `lvextend -r` | Afegir discos i optimitzar |
| Monitoratge | `pvs`, `vgs`, `lvs`, `lsblk` | PowerShell i eines gràfiques |

- **Linux:** mirall RAID 1, snapshots abans d'operacions arriscades i espai reservat per ampliar en calent.
- **Windows:** mirall triple per a dades critiques i paritat per a arxius.
- La redundància no substitueix les còpies: cal backups externs i la regla 3-2-1.
