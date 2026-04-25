# Zorin OS 18 Híbrido — AMD no Desktop + NVIDIA em Jogos, OBS e CUDA

Guia prático para configurar um setup híbrido no **Zorin OS 18** com:

- **AMD Radeon R7 360** no desktop
- **NVIDIA RTX 2060 SUPER** para jogos e CUDA
- **OBS Studio** com **VAAPI H.264** na AMD
- **Steam + Proton** para jogos
- **Controle Xbox Wireless Adapter** com `xone`

---

## Objetivo

Este repositório documenta um setup real e validado para uso misto de:

- trabalho
- edição e gravação
- jogos
- ferramentas com CUDA

A ideia central é separar funções:

- **AMD** cuida do shell gráfico e da gravação
- **NVIDIA** cuida dos jogos, Vulkan/OpenGL offload e CUDA

---

## Arquitetura validada

- **Sistema:** Zorin OS 18
- **Sessão:** X11
- **GPU do desktop:** AMD Radeon R7 360 / R9 360 OEM
- **GPU de jogos e CUDA:** NVIDIA GeForce RTX 2060 SUPER
- **Driver NVIDIA:** 580.126.09
- **OBS:** FFmpeg VAAPI H.264 na AMD
- **Controle Xbox:** `xone`
- **CUDA Toolkit:** 13.2

---

## Hardware usado

- **CPU:** AMD Ryzen 5 3600
- **Placa-mãe:** ASUS TUF GAMING B550M-PLUS
- **RAM:** 32 GB DDR4
- **GPU 1:** AMD Radeon R7 360 2 GB
- **GPU 2:** NVIDIA RTX 2060 SUPER 8 GB
- **Armazenamento:** NVMe + SSDs SATA + HDD
- **Controle:** Xbox One Wireless + Adapter for Windows 10

---

## Resultado final validado

Este setup ficou funcional para:

- desktop na AMD
- gravação no OBS via AMD VAAPI
- jogos na RTX 2060 SUPER
- Steam + Proton funcionando
- CUDA Toolkit funcionando
- controle Xbox funcionando via `xone`

---

## 1. Atualização inicial

```bash
sudo apt update && sudo apt upgrade -y
sudo reboot
```

Confirmar a sessão:

```bash
echo $XDG_SESSION_TYPE
```

Resultado esperado:

```bash
x11
```

---

## 2. Driver NVIDIA

Foi adotado o driver proprietário:

- `nvidia-driver-580`

Validação:

```bash
nvidia-smi
```

Resultado esperado:

- RTX 2060 SUPER detectada
- driver funcionando

---

## 3. Confirmar a arquitetura híbrida

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
xrandr --listproviders
glxinfo -B | grep "OpenGL renderer"
```

Resultado esperado:

- AMD ativa no desktop
- provider `NVIDIA-G0` presente

Teste de OpenGL na NVIDIA:

```bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia glxinfo -B | grep "OpenGL renderer"
```

---

## 4. Testes de OpenGL e Vulkan

### OpenGL

```bash
glxgears
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia glxgears
```

### Vulkan

```bash
sudo apt install -y vulkan-tools mesa-utils
vulkaninfo | grep deviceName
__NV_PRIME_RENDER_OFFLOAD=1 __VK_LAYER_NV_optimus=NVIDIA_only vulkaninfo | grep deviceName
__NV_PRIME_RENDER_OFFLOAD=1 __VK_LAYER_NV_optimus=NVIDIA_only vkcube
```

Resultado esperado:

- NVIDIA aparecendo corretamente
- `vkcube` selecionando a RTX 2060 SUPER

---

## 5. Steam + Proton

Instalação:

```bash
sudo apt install -y steam
```

Configuração:

- abrir a Steam
- entrar em **Settings > Compatibility**
- ativar:
  - `Enable Steam Play for supported titles`
  - `Enable Steam Play for all other titles`
- usar **Proton Experimental** inicialmente

Monitorar a GPU:

```bash
watch -n 1 nvidia-smi
```

Se necessário, testar o jogo com:

```bash
__NV_PRIME_RENDER_OFFLOAD=1 __VK_LAYER_NV_optimus=NVIDIA_only %command%
```

Observação importante:

Em alguns testes, o jogo já abriu corretamente na RTX **mesmo sem** a variável acima.

---

## 6. Codecs e base multimídia

```bash
sudo apt install -y ubuntu-restricted-extras ffmpeg gstreamer1.0-libav gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly vlc pavucontrol
sudo reboot
```

---

## 7. OBS Studio com VAAPI na AMD

Instalação:

```bash
sudo apt install -y mesa-va-drivers vainfo obs-studio ffmpeg
```

Validação do VAAPI:

```bash
vainfo | grep -E 'H264|EncSlice|VAProfile'
```

Resultado validado neste setup:

- `VAProfileH264Main : VAEntrypointEncSlice`
- `VAProfileH264High : VAEntrypointEncSlice`

Configuração no OBS:

- **Configurações > Saída > Modo Avançado**
- Encoder de vídeo:
  - **FFmpeg VAAPI H.264**
- Dispositivo VAAPI:
  - **Tobago PRO [Radeon R7 360 / R9 360 OEM]**

Resultado final validado:

- vídeo gravando
- áudio funcionando
- arquivo final íntegro

---

## 8. Controle Xbox Wireless Adapter

Driver adotado:

- `xone`

Instalação:

```bash
sudo apt install -y dkms linux-headers-$(uname -r) curl cabextract git
git clone https://github.com/medusalix/xone
cd xone
sudo ./install.sh
sudo xone-get-firmware.sh
sudo reboot
```

Validação:

```bash
lsmod | grep xone
```

Resultado esperado:

- `xone_gip_gamepad`
- `xone_dongle`
- `xone_gip`

---

## 9. CUDA Toolkit para IA e trabalho

Adicionar o repositório oficial da NVIDIA:

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
```

Instalar somente o toolkit:

```bash
sudo apt install --no-install-recommends cuda-toolkit-13
```

Ajustar PATH:

```bash
echo 'export PATH=$PATH:/usr/local/cuda/bin' >> ~/.bashrc
source ~/.bashrc
```

Validação:

```bash
nvcc --version
which nvcc
nvidia-smi
```

Resultado validado neste setup:

- `nvcc` funcional
- CUDA Toolkit 13.2 instalado
- driver NVIDIA preservado

---

## 10. Checklist final

```bash
echo $XDG_SESSION_TYPE
nvidia-smi
nvcc --version
which nvcc
lsmod | grep xone
vainfo | grep -E 'H264|EncSlice|VAProfile'
```

Resultado final esperado:

- sessão `x11`
- RTX 2060 SUPER ativa
- `nvcc` funcional
- `xone` carregado
- VAAPI H.264 funcionando na AMD

---

## Status final validado

```text
Sistema: Zorin OS 18
Sessão: X11
GPU desktop: AMD Radeon R7 360
GPU de jogo e CUDA: NVIDIA RTX 2060 SUPER
Driver NVIDIA: 580.126.09
OpenGL offload: validado
Vulkan offload: validado
Steam/Proton: validado
OBS VAAPI H.264 na AMD: validado
Controle Xbox com xone: validado
CUDA Toolkit 13.2: validado
nvcc: funcionando
```

---

## Observações importantes

- A AMD **não precisa aparecer no Mission Center** para o setup estar correto.
- Neste projeto, o mais importante foi validar:
  - desktop na AMD
  - jogo na NVIDIA
  - OBS gravando pela AMD
  - CUDA funcionando
- O sistema foi mantido em **X11** por ter se mostrado mais previsível neste caso.

---

## Conclusão

Este setup híbrido foi validado com sucesso para uso real em:

- trabalho
- gravação
- edição
- jogos
- CUDA
- controle Xbox

A combinação final aprovada foi:

- **AMD Radeon R7 360** para desktop e encode
- **NVIDIA RTX 2060 SUPER** para jogos e CUDA
- **Zorin OS 18 + X11** como base principal
