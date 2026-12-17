# Práctica 17/12/2026: montar un disco virtual en WSL

**Objetivo:** conectar un disco virtual (`.vhd`) guardado en Windows al Ubuntu de WSL, para acceder a su contenido con herramientas de Linux.

## 1. Conectar el disco virtual a WSL (PowerShell como administrador)

```powershell
wsl.exe --mount "C:\Users\jorge.martinez\Desktop\disco.vhd" --vhd --partition 1
```

- `--mount`: conecta un disco a WSL.
- `--vhd`: indica que es un archivo de disco virtual y no un disco físico.
- `--partition 1`: monta la primera partición del disco.

## 2. Localizar el disco en Linux (WSL)

```bash
lsblk -f
```

El disco aparece como `sdg`, con su partición `sdg1`.

## 3. Montar la partición y ver su contenido (WSL)

```bash
mkdir -p ~/disco
sudo mount /dev/sdg1 ~/disco
ls -la ~/disco
```

Dentro del disco aparece el archivo `hola`.

<img width="932" height="207" alt="image" src="https://github.com/user-attachments/assets/dd69212f-45a8-4881-a649-9632e48e26d0" />

## Conclusión

Con `wsl --mount`, Windows le pasa el disco a Linux como si fuera un disco físico conectado. Así se puede acceder desde un equipo Windows a discos con sistemas de archivos que Windows no lee de forma nativa (por ejemplo, ext4), algo útil en análisis forense.

## Desmontaje

```bash
sudo umount ~/disco
```
```powershell
wsl.exe --unmount "\\?\C:\Users\jorge.martinez\Desktop\disco.vhd"
```
