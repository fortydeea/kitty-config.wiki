# Overview

This is a personal note for setting up Kitty on Windows 11.

There seems to be instability with wslg, and kitty window sometimes doesn't open. (`rdp_allocate_shared_memory … Input/output error`)

These steps include the workaround for this, and the workaround should be removed once the bug is fixed.

# Setup

## Install `mesa-utils`
```
sudo apt install mesa-utils
```

## Install `kitty`
```
sudo apt install kitty
```

## Run `kitty` and verify hardware acceleration is used
```
GALLIUM_DRIVER=d3d12 kitty --debug-gl
```
This should start a kitty program. Without `GALLIUM_DRIVER=d3d12`, it falls back to software rendering with `llvmpipe`.
Verify that the OpenGL version is greater than 4.5 (soft check on hardware acceleration since llvmpipe tops out at OpenGL 4.5)

## Create wrapper script for `kitty`
```
sudo tee /usr/local/bin/kitty >/dev/null <<'EOF'
#!/bin/sh
export GALLIUM_DRIVER=d3d12
export XCURSOR_SIZE=16
exec /usr/bin/kitty "$@"
EOF
sudo chmod +x /usr/local/bin/kitty
```
This makes sure the environment variable is added on launch. `XCURSOR_SIZE` is optional (My cursor was rendering too big).

## Create a wslg check script
```
sudo tee /usr/local/bin/wslg-ok >/dev/null <<'EOF'
#!/bin/sh
log=/mnt/wslg/weston.log
for i in $(seq 50); do
    grep -q "rdprail-shell.so" "$log" 2>/dev/null && break
    sleep 0.1
done
! grep -q "rdp_allocate_shared_memory: Failed" "$log"
EOF
sudo chmod +x /usr/local/bin/wslg-ok
```
This script is used to detect the state of wslg.

## Create Windows `kitty` launch wrapper
Save the following to `C:\Users\<USERNAME>\kitty.ps1`
```
$wslg = "C:\Program Files\WSL\wslg.exe"
for ($i = 0; $i -lt 3; $i++) {
    Start-Process $wslg -ArgumentList '-d Debian --cd ~ -- kitty'
    wsl -d Debian -- /usr/local/bin/wslg-ok
    if ($LASTEXITCODE -eq 0) { break }
    wsl --shutdown
}
```

## Create a desktop shortcut for `kitty`
Right-click in explorer -> New -> Shortcut
```
powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File C:\Users\<USERNAME>\kitty.ps1
```

