# Analisis-forense

## Práctica 17/12/2026: copia de un disco de Kali a WSL

**Objetivo:** copiar el disco `/dev/sda` (1 GiB) de Kali, enviarlo por SSH al Ubuntu (WSL) de mi PC y comprobar que llega idéntico.

### Pasos

1. Desmontar el disco en Kali:
   ```bash
   sudo umount /dev/sda1
   ```
2. Crear la imagen del disco en Kali:
   ```bash
   sudo dd if=/dev/sda of=~/disco.img status=progress
   ```
3. Traer la imagen desde WSL por SSH:
   ```bash
   scp ciberseguridad@192.168.210.195:~/disco.img ~/disco.img
   ```
4. Comprobar el hash en los dos equipos:
   ```bash
   sha256sum ~/disco.img
   ```
5. Montar la imagen en WSL en solo lectura y ver el archivo `hola`:
   ```bash
   sudo losetup -fP --read-only --show ~/disco.img
   sudo mount -o ro /dev/loop2p1 /mnt/disco
   ls -la /mnt/disco
   ```

### Resultado

Hash en Kali y en WSL: `724572d2a99b1fe5c7f56453d97df37b844d4226080f778b918ce13e66d8b9f0`

Los hashes coinciden, así que la copia es idéntica.
