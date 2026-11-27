# Configuración de terminal con Oh My Zsh
 
Referencia para dejar la terminal lista con Oh My Zsh, plugins útiles y el tema Powerlevel10k.
 
---
 
## 1. Instalar zsh
 
**macOS:** ya viene instalado y es el shell por defecto.
 
**Linux (Ubuntu/Debian):**
 
```bash
sudo apt install zsh git curl
chsh -s $(which zsh)   # hacerlo shell por defecto
```
 
Cerrar sesión y volver a entrar. Verificar con:
 
```bash
echo $SHELL   # debe terminar en /zsh
```
 
---
 
## 2. Instalar Oh My Zsh
 
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
 
- Crea `~/.oh-my-zsh` y un `~/.zshrc` nuevo.
- El `.zshrc` anterior queda respaldado como `~/.zshrc.pre-oh-my-zsh`.
---
 
## 3. Plugins
 
### 3.1 Instalar plugins externos
 
Siempre haz un double check respecto a plugins externos que vayas a instalar.

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
 
git clone https://github.com/zsh-users/zsh-syntax-highlighting \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```
 
### 3.2 Activarlos en `~/.zshrc`
 
```bash
plugins=(git node npm docker zsh-autosuggestions zsh-syntax-highlighting)
```
 
> ⚠️ `zsh-syntax-highlighting` debe ir **al final** de la lista.
 
| Plugin | Qué hace |
|---|---|
| `git` | Aliases de git (`gst`, `gco`, `gp`, etc.) |
| `node` / `npm` | Autocompletado y helpers de Node/npm |
| `docker` | Autocompletado de comandos docker |
| `zsh-autosuggestions` | Sugiere comandos del historial (aceptar con `→`) |
| `zsh-syntax-highlighting` | Colorea comandos válidos/inválidos al escribir |
 
---
 
## 4. Tema: Powerlevel10k
 
### 4.1 Instalar
 
```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/themes/powerlevel10k
```
 
### 4.2 Activar en `~/.zshrc`
 
```bash
ZSH_THEME="powerlevel10k/powerlevel10k"
```
 
### 4.3 Fuente (Nerd Font)
 
Instalar **MesloLGS NF** (recomendada por Powerlevel10k) u otra Nerd Font, y seleccionarla en la terminal:
 
- **iTerm2:** Settings → Profiles → Text → Font
- **Terminal.app:** Settings → Profiles → Text → Font
- **VS Code:** `"terminal.integrated.fontFamily": "MesloLGS NF"` en `settings.json`
> Sin la fuente, los íconos del prompt se ven como cuadros o símbolos rotos.
 
---
 
## 5. Aplicar cambios
 
```bash
source ~/.zshrc
```
 
La primera vez, Powerlevel10k abre un asistente de configuración. Para volver a correrlo:
 
```bash
p10k configure
```
 
---
 
## 6. Extras útiles en `~/.zshrc`
 
```bash
alias gs="git status"
alias ll="ls -lah"
export EDITOR="code --wait"
```
 
---
 
## 7. Mantenimiento
 
| Acción | Comando |
|---|---|
| Actualizar Oh My Zsh | `omz update` |
| Recargar config | `source ~/.zshrc` |
| Reconfigurar prompt | `p10k configure` |
| Actualizar un plugin externo | `cd ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/<plugin> && git pull` |
| Actualizar Powerlevel10k | `git -C ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/themes/powerlevel10k pull` |
 
---
 
## Checklist rápido
 
- [ ] zsh instalado y como shell por defecto
- [ ] Oh My Zsh instalado
- [ ] `zsh-autosuggestions` y `zsh-syntax-highlighting` clonados
- [ ] `plugins=(...)` actualizado en `~/.zshrc`
- [ ] Powerlevel10k clonado y `ZSH_THEME` configurado
- [ ] Nerd Font instalada y seleccionada en la terminal
- [ ] `source ~/.zshrc` + `p10k configure`
 