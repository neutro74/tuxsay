# tuxsay

`cowsay` but with Tux the Linux mascot.

```
 _________________
< Hello, World!  >
 -----------------
      \
       \
    .--.
   |o_o |
   |:_/ |
  //   \ \
 (|     | )
/'\_   _/`\
\___)=(___/
```

## Install

### Arch Linux (AUR)
```
yay -S tuxsay-bin
```

### Manual
```
curl -Lo tuxsay https://github.com/neutro74/tuxsay/releases/latest/download/tuxsay-x86_64
chmod +x tuxsay && sudo mv tuxsay /usr/local/bin/
```

## Usage
```
tuxsay [options] [message]
echo "message" | tuxsay [options]

Options:
  -s, --style STYLE    Tux style: classic small big fancy happy nerdy dead stoned borg wired
  -b, --bubble STYLE   Bubble style: say think shout whisper box round double wave star bold
  -e, --eyes XX        Custom eye characters
  -m, --mouth STR      Custom mouth string
  -T, --tongue         Show tongue
  -f, --flip           Flip Tux horizontally
  -W, --width N        Message width [default: 40]
  -n, --no-bubble      No speech bubble
  -r, --rainbow        Rainbow gradient color
  -k, --kitty          Kitty Image Protocol (renders real Tux PNG)
      --list-styles    List available Tux styles
      --list-bubbles   List available bubble styles
```

## Examples
```sh
tuxsay "Hello, World!"
tuxsay -s happy -b round "I love Linux!"
tuxsay -s big -r "Kernel 6.x is out!"
tuxsay -s nerdy --think "Pondering buffer overflows..."
fortune | tuxsay
```

## License
GPL-2.0 — Tux image by Larry Ewing (lewing@isc.tamu.edu), made with GIMP.
