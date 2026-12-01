# Carinae Tube

YouTube e YouTube Music sem anúncios e com o SponsorBlock (salta os patrocínios), com o leitor nas teclas multimédia e na barra do sistema (MPRIS).

Faz parte do **CarinaeOS** (https://carinae-os.pt), mas funciona em qualquer distribuição Linux com o Python 3 e o PySide6 (Qt 6).

## Instalar

```bash
git clone https://github.com/leothemurphy/carinae-tube
cd carinae-tube
bash instalar.sh
```

O `instalar.sh` usa o gestor de pacotes da sua distribuição (apt, dnf, pacman ou zypper) para o que faltar e, se a distribuição não tiver o PySide6, instala-o pelo pip.

Para tirar: `bash desinstalar.sh` (as suas definições ficam).

## Usar

- **Carinae Tube** e **YouTube Music (Carinae Tube)** aparecem no menu de aplicativos.
- No terminal: `carinaeos-tube` (YouTube), `carinaeos-tube --musica` (YouTube Music), `carinaeos-tube --tv` (modo TV).

## Testado

A cada mudança, o GitHub instala-o em Debian 13, Ubuntu 24.04, Fedora, Arch e openSUSE Tumbleweed (separador *Actions*).
