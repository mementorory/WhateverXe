# WhateverXe (Fork com Patch para eDP com OpRegion Mailbox 5 Vazia)

[English](README.md) | [日本語](README_ja.md)

Este repositório é um fork público do [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) (baseado no **WhateverXe 0.9.0**) com uma correção pontual que habilita o handoff do painel interno eDP e a **aceleração gráfica Metal no macOS 15 Sequoia** em notebooks Alder Lake / Raptor Lake cujo BIOS deixa a Mailbox 5 de EDID da Intel OpRegion vazia (validado no **ASUS Vivobook 15 X1504V**, Intel Core i5-1334U, Intel Iris Xe `8086:A7A1`).

> **Aviso de responsabilidade:** Alterar configurações do OpenCore, ACPI ou kexts pode impedir a inicialização do macOS. Sempre mantenha um pendrive de resgate testado com uma cópia funcional da sua EFI antes de aplicar qualquer mudança.

O WhateverXe é um plugin do Lilu, derivado do WhateverGreen, que adapta os drivers gráficos da Apple para GPUs integradas Intel Xe-LP selecionadas.
Use a `WhateverXe.kext` (**RELEASE**) compilada deste fork junto com as versões mais recentes do [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics/releases) e do [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor/releases/latest) do projeto original. Consulte o [CHANGELOG](CHANGELOG.md) para as notas de versão do upstream.

## O que este patch corrige

Comparado ao upstream `b00t0x/WhateverXe` (`v0.9.0`, commit `6a92835`), este fork possui uma alteração focada (commit `ffff3ed` na branch `fix-x1504v-empty-mbox5`):

- **Problema resolvido (7 MB / `No Kext Loaded` / sem Metal):** Alguns firmwares de notebooks Alder Lake / Raptor Lake (como o ASUS Vivobook 15 X1504V) definem `panel_type = 0xFF` no bloco VBT BDB 40 (selecionar painel por PnP ID via BDB 42), mas deixam a Mailbox 5 da Intel OpRegion 100% zerada (`blocks = 0`) ou ausente. No 0.9.0 original, `XELP::VBT::panelEDID()` retornava `nullptr` tanto para uma Mailbox 5 limpa e vazia quanto para um EDID corrompido, impedindo que `panelFacts()` usasse o fallback já existente para o perfil 0 (padrão do Linux `i915`). Com isso, o painel interno eDP era rejeitado, o GOP eDP ativo não era reconhecido, a pré-validação do framebuffer e do acelerador falhava e o macOS permanecia no framebuffer de firmware em 7 MB, sem aceleração Metal.
- **Alteração no código — [`WhateverXe/kern_vbt.hpp`](WhateverXe/kern_vbt.hpp):**
  - Introduz `XELP::VBT::PanelIdentity` (`edid`, `absent`) para diferenciar ausência limpa de EDID na Mailbox 5 de dados de identidade corrompidos.
  - Valida o cabeçalho da OpRegion (`IntelGraphicsMem`, tamanho >= 8) em `panelEDID()` e marca `absent = true` somente quando a Mailbox 5 não é anunciada (`!(boxes & 0x10)`) ou quando o cabeçalho da Mailbox 5 é `0` com todo o payload (`0x1c04..0x1fff`) rigorosamente zerado.
  - Valida toda a integridade estrutural das tabelas BDB 41/42 (sem blocos duplicados, layout de ponteiros válido se presente e todos os 16 terminadores `0xFFFF`) em `panelMatches()` antes de autorizar o fallback existente ao perfil 0 (`ports.panel.inferred = true`) em Alder Lake-H/P/U, Raptor Lake-H/P/U e Alder Lake-N.
  - Mantém rejeição estrita para EDIDs corrompidos (assinatura, checksum ou contagem de blocos `2`/`3` inválidos), bits reservados não-nulos no cabeçalho, bytes residuais não-zerados na Mailbox 5, tabelas BDB 41/42 malformadas e famílias Tiger Lake / Alder Lake-S / Raptor Lake-S.
- **Testes unitários e contrato — [`tests/firmware_panel_identity.cpp`](tests/firmware_panel_identity.cpp) e [`tests/README.md`](tests/README.md):**
  - Adiciona testes cobrindo Mailbox 5 limpamente ausente (tanto payload zerado quanto ausência da flag da Mailbox 5) em Alder Lake-P, Raptor Lake-P e Alder Lake-N, mantendo todos os testes de rejeição para EDID corrompido, bytes residuais, BDB 41/42 corrompida ou duplicada e famílias não aplicáveis.
- **Componentes do upstream não alterados:** `AMFIAnchor`, `AMFIAnchorInjector.kext` e o instalador `WhateverXe-Graphics` (AuxKC) **não** foram modificados neste repositório; eles são utilizados diretamente das releases oficiais junto com os pré-requisitos do OpenCore abaixo para garantir a reconstrução e o carregamento do AuxKC sem erros.

## Hardware e ambiente validados

- **Notebook:** ASUS Vivobook 15 X1504V
- **CPU / iGPU:** Intel Core i5-1334U (Raptor Lake-U), Intel Iris Xe Graphics (`8086:A7A1`, rev `04`, 80 EU)
- **Tela interna:** eDP (1920×1080)
- **BIOS DVMT Pre-Allocated:** 64 MB (funciona nativamente sem `-igfxdvmt` nem `framebuffer-stolenmem`)
- **Sistema operacional:** macOS 15 Sequoia
- **Bootloader:** OpenCore (com `Lilu`, `AMFIAnchor` + `AMFIAnchorInjector` e AuxKC do `WhateverXe-Graphics`)

## Compatibilidade

| macOS | Versão necessária |
| --- | --- |
| Big Sur | 11.7.11 |
| Monterey | 12.7.6 |
| Ventura | 13.7.8 |
| Sonoma | 14.8.9 |
| Sequoia | 15.8.x |
| Tahoe | 26.7 ou superior |

Sequoia e Tahoe aceitam atualizações compatíveis dentro da mesma família de sistema operacional. Futuras mudanças da Apple podem exigir atualização do WhateverXe ou do WhateverXe Graphics.

### Testado em hardware real

- Tiger Lake-U: configurações de 48 e 80 EU.
- Alder Lake-N: configurações de 16 e 24 EU.
- Twin Lake: configurações de 32 EU.
- Alder Lake-H: configurações de 96 EU, incluindo operação em single-channel.
- Alder Lake-P: configurações de 96 EU.
- Alder Lake-S: UHD Graphics 770.
- Raptor Lake-U: configurações de 48 e 80 EU (incluindo eDP interno com OpRegion Mailbox 5 vazia no ASUS Vivobook 15 X1504V).

Veja [funcionalidades testadas e problemas conhecidos](#funcionalidades-testadas-e-problemas-conhecidos) para a cobertura por sistema e configurações de vídeo. Os PCI IDs estão listados em [seleção de dispositivos](docs/device-selection.md).

### Esperado funcionar, ainda não testado em hardware

- Outras configurações suportadas de Tiger Lake-U/H35 (incluindo 96 EU) e Tiger Lake-H45.
- Outras configurações suportadas de Alder Lake-N / Twin Lake.
- Outras configurações suportadas de Alder Lake-H/P/U e Raptor Lake-H/P/U.
- Outras configurações suportadas de Alder Lake-S/HX e Raptor Lake-S/HX.
- eDP interno em Alder Lake-N / Twin Lake e Alder Lake-H/P/U / Raptor Lake-H/P/U fora das configurações testadas (ThinkPad X13 Gen 3 e ASUS Vivobook 15 X1504V). O controle de brilho suporta PCH PWM e VESA AUX padrão; controles específicos de painéis OLED e Intel HDR ainda não foram verificados.

### Requer implementação adicional

- Rocket Lake-S: o controle de vídeo exige suporte adicional.

### Sem previsão de suporte

- Xe-LPG, incluindo gráficos integrados Meteor Lake.
- Xe2 e arquiteturas gráficas posteriores.

## Pré-requisitos de OpenCore e BIOS

Antes de instalar o `WhateverXe-Graphics` e reconstruir o AuxKC, confirme os ajustes abaixo (sempre testando primeiro em um pendrive de resgate):

- **Kexts no OpenCore (ordem de carregamento):**
  1. `Lilu.kext` (1.7.2 ou superior)
  2. `WhateverXe.kext` do build **RELEASE** deste fork (deve carregar **após** a `Lilu.kext`)
  3. [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor/releases/latest) e [`AMFIAnchorInjector.kext`](https://github.com/b00t0x/AMFIAnchor/tree/main/Injectors) configurados conforme as [instruções de OpenCore do AMFIAnchor](https://github.com/b00t0x/AMFIAnchor/blob/main/README.md#install-with-opencore)
- **Remova kexts ou patches conflitantes:**
  - **Não** habilite `WhateverGreen.kext` junto com `WhateverXe.kext`.
  - Se estiver migrando do `AMFIPass 1.4.1 Mod`, remova-o do OpenCore. Mantenha o AMFI habilitado (`amfi=0x80` e `ipc_control_port_options=0` são desnecessários).
  - Se usar o [OCLP](https://github.com/dortania/OpenCore-Legacy-Patcher) para outros root patches, carregue o `AMFIPass` do OCLP depois do `AMFIAnchor` e do `AMFIAnchorInjector`.
- **Configurações de Kernel e SIP no `config.plist`:**
  - `Kernel > Quirks > DisableIoMapper = True` (necessário para a iGPU operar com endereçamento físico de DMA sem o IOMapper/VT-d do sistema).
  - Emulação padrão de CPUID para CPUs Intel de 12ª/13ª geração (`Kernel > Emulate > Cpuid1Data` / `Cpuid1Mask`), exigida pelo OpenCore para iniciar o macOS em processadores Alder Lake / Raptor Lake.
  - `NVRAM > Add > 7C436110-AB2A-4BBB-A880-FE41995C9F82 > csr-active-config = 03080000` (`0x803`) para permitir a instalação e a reconstrução do AuxKC.
- **`boot-args` obrigatórios:**
  ```text
  -allow3d -disablegfxfirmware
  ```
- **`DeviceProperties` da iGPU:**
  - **Não** faça spoof de `device-id` ou `AAPL,ig-platform-id`; a detecção da GPU é automática.
- **BIOS DVMT Pre-Allocated:**
  - **96 MB** é recomendado quando ajustável no BIOS/UEFI.
  - **64 MB** (como no ASUS Vivobook 15 X1504V) funciona nativamente — `-igfxdvmt` e `framebuffer-stolenmem` **não** são necessários.
  - Somente se o DVMT do BIOS for fixo em **60 MB**, adicione `-igfxdvmt` e configure as propriedades descritas em [DVMT](#dvmt).

## Passo a passo de instalação e verificação do Metal

1. **Faça backup e prepare um pendrive de resgate:** Copie sua EFI funcional para um pendrive bootável antes de alterar qualquer arquivo.
2. **Atualize o OpenCore:** Adicione `Lilu.kext` (1.7.2+), a `WhateverXe.kext` (**RELEASE**) compilada deste fork (depois da Lilu), `AMFIAnchor` e `AMFIAnchorInjector.kext`. Aplique todos os itens de [Pré-requisitos de OpenCore e BIOS](#pré-requisitos-de-opencore-e-bios) e [Configuração](#configuração).
3. **Inicie o macOS e instale o Graphics (AuxKC):** Inicie o macOS 15 Sequoia com o OpenCore atualizado, instale o pacote mais recente do [WhateverXe Graphics pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases) seguindo o [guia de instalação do pacote](https://github.com/b00t0x/WhateverXe-Graphics#install), aguarde a conclusão da reconstrução do AuxKC sem erros e reinicie o computador.
   - O `WhateverXe-Graphics` instala em `/Library` e reconstrói o AuxKC sem modificar arquivos ou snapshots do volume System. Caso exista algum patch antigo de Xe aplicado diretamente no System, restaure-o antes de instalar.
4. **Verifique a aceleração Metal:**
   - Acesse **Menu Apple → Sobre Este Mac → Mais Informações → Relatório do Sistema → Gráficos/Telas**.
   - Confirme que aparece **Intel Iris Xe Graphics**, VRAM completa (não mais `7 MB`) e **Suporte a Metal: Metal 3** (e não mais `No Kext Loaded`).

## Configuração

### Boot arguments obrigatórios

Adicione em `boot-args` do OpenCore:

```text
-allow3d -disablegfxfirmware
```

### DVMT

Defina **DVMT Pre-Allocated para 96MB** no BIOS/UEFI quando possível (64MB também funciona nativamente sem ajustes extras de DVMT).
Se o valor for fixo em **60MB**, adicione também `-igfxdvmt` e configure estas propriedades da iGPU em `DeviceProperties > Add` (geralmente `PciRoot(0x0)/Pci(0x2,0x0)`):

| Propriedade | Tipo | Valor (hex) |
| --- | --- | --- |
| `framebuffer-patch-enable` | Data | `01000000` |
| `framebuffer-stolenmem` | Data | `0000C003` |

Essas propriedades são desnecessárias em 64MB ou 96MB e não aumentam a memória alocada pelo firmware.

### Outras configurações

- Em máquinas Tiger Lake sem painel eDP interno conectado, adicione `-wex-no-edp` para evitar a espera pelo painel ausente durante a inicialização. Use apenas quando o painel interno estiver fisicamente ausente ou desconectado; saídas externas DP/HDMI continuam disponíveis.
- Em notebooks Tiger Lake cujo painel eDP interno apaga quando o macOS assume o vídeo após a tela de boot, teste `-wex-tgl-edp-keep` para manter o modo de firmware na inicialização (pode preservar profundidade de cor menor; remova o argumento para seleção normal).
- Adicione `SSDT-PNLF` para controle de brilho da tela interna.
- A seleção da GPU é automática; normalmente não é necessário sobrescrever `device-id`.
- Alder Lake-N / Twin Lake e Alder Lake-H/P/U / Raptor Lake-H/P/U selecionam o tiling automaticamente. Não use `-yTileDisable`; `AAPL,GfxYTile` é desnecessário.

## Funcionalidades testadas e problemas conhecidos

As verificações comuns de regressão cobrem Metal, OpenGL, OpenCL, codificação/decodificação H.264 por hardware e decodificação HEVC. A tabela resume a cobertura por sistema e os recursos específicos de vídeo:

| Configuração | Cobertura verificada |
| --- | --- |
| Mini PCs Tiger Lake | Big Sur–Tahoe: 80 EU, duas telas 1080p60, desligar/ligar tela, vídeo no Safari e Widevine |
| Notebooks Tiger Lake | Big Sur–Tahoe: 48 EU, eDP interno e brilho, HDMI/USB-C, até três telas e desligar/ligar tela |
| Mini PCs Alder Lake-N | Big Sur–Tahoe: 16/24 EU, duas telas HDMI 1080p60 e desligar/ligar tela |
| Notebooks Alder Lake-N / Twin Lake | MicroPC 2 e MiniBook X N100 no Big Sur/Tahoe: MIPI DSI, brilho, rotação, desligar/ligar tela e coexistência HDMI/USB-C. MicroPC 2: HiDPI e até três telas; MiniBook X N100: 60 Hz opcional |
| Notebooks Raptor Lake-U | MiniBook X U300 no Big Sur/Tahoe: MIPI DSI interno, brilho, rotação, HiDPI e até duas telas USB-C (50 Hz; 60 Hz opcional no Big Sur). ASUS Vivobook 15 X1504V (i5-1334U, 80 EU) no Sequoia: eDP interno (1920×1080) e aceleração Metal via fallback de Mailbox 5 vazia |
| Alder Lake-H | Big Sur–Tahoe: 96 EU, três telas usando HDMI e adaptador DP para HDMI. Aceleração em single-channel `4626` verificada no Big Sur |
| Notebook Alder Lake-P | ThinkPad X13 Gen 3 no Sequoia/Tahoe: eDP interno (1920×1200), brilho, desligar/ligar tela e até três telas usando HDMI e USB-C. No Tahoe, boot com tampa fechada em HDMI ou USB-C e abertura da tampa para usar a tela interna também foram testados |
| Alder Lake-S | Big Sur–Tahoe: UHD 770, HDMI/DP/USB-C e até três telas; vídeo no Safari, com Widevine testado no Big Sur/Tahoe |

O suporte a MIPI DSI é **experimental** e limitado aos painéis testados do GPD MicroPC 2 e CHUWI MiniBook X N100/U300.

O suporte a suspensão/despertar do sistema (sleep/wake) é **experimental** e foi validado apenas no MiniBook X N100/U300 (MIPI DSI) no Big Sur e Tahoe com ajustes ACPI específicos. Outros modelos e versões do macOS seguem sem validação completa.

### Problemas conhecidos e limitações

- Um monitor USB-C pode permanecer sem imagem após reconexão.
- Reconectar DisplayPort pode causar tela preta ou travamento; no Alder Lake-S, a saída DisplayPort pode demorar para iniciar ou retornar.
- Algumas operações de conversão de imagem podem fechar aplicativos inesperadamente.
- Cargas pesadas de compute ou vídeo simultâneo ainda podem travar a GPU.
- Codificação H.264 de baixa latência por hardware pode perder quadros no Big Sur (e falha ao criar sessão no sistema Alder Lake-H testado do Big Sur ao Tahoe).
- Vídeos no Safari podem perder quadros ocasionalmente; reprodução protegida por FairPlay não é suportada.
- Até três monitores são suportados; resoluções acima das configurações testadas ainda não foram validadas.
- Alguns layouts de conectores, métodos de controle de brilho, MST e saídas gerenciadas por Thunderbolt não são suportados.

### Próximos passos (Roadmap)

- Completar o suporte a DisplayPort, USB-C e telas internas em Alder Lake-N / Twin Lake e Alder Lake-H/P/U / Raptor Lake-H/P/U.
- Melhorar a confiabilidade na reconexão de monitores e ampliar a cobertura de suspensão/despertar.

## Compilação e testes

Requer macOS, Xcode Command Line Tools, Python 3.9+, MacKernelSDK e headers/biblioteca de desenvolvimento do Lilu 1.7.2. Coloque `MacKernelSDK/` e `Lilu.kext/` na raiz do repositório, ou passe `--sdk` e `--lilu`.

```sh
python3 tools/build.py --release
python3 tools/test.py
```

Os arquivos compilados ficam em `build/`. A `AppleIntelTGLCompat` é compilada aqui e distribuída via `WhateverXe-Graphics`. Testes opcionais com binários originais aceitam `--donor` e `--accelerator`. Também é possível compilar os pacotes **DEBUG** e **RELEASE** via GitHub Actions (workflow `CI` com `workflow_dispatch`).

## Licença e créditos

Toda a arquitetura principal do driver, os patches do donor e a infraestrutura de testes pertencem ao projeto original **[b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)**. O WhateverXe preserva os avisos de direitos autorais do WhateverGreen e a licença BSD-3-Clause.
Consulte [LICENSE.txt](LICENSE.txt). Lilu e MacKernelSDK são dependências separadas.

Créditos originais do projeto WhateverXe:
- [JulioNectar/XPS13Plus](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe) (trabalho gráfico Xe, adapter/LLVM bridge e investigação de brilho AUX).
- [WhateverXe-RaptorLakeP](https://github.com/samranahmad09/WhateverXe-RaptorLakeP), [X1Carbon-G11](https://github.com/dssoftx/Hackintosh-X1Carbon-G11-IrisXe-Tahoe) e fontes do driver [Linux i915 display](https://github.com/torvalds/linux/tree/v6.12/drivers/gpu/drm/i915/display).
- [ann0see](https://github.com/ann0see/WhateverXe/tree/522c0a1bd60b9beac66e00dfd7414823680639dd), [belugaa-01](https://github.com/belugaa-01/WhateverXe-Patched), [Thatisjigen](https://github.com/Thatisjigen/WhateverXe), [zsz-of](https://github.com/zsz-of/WhateverXe), [minibookx-ctl](https://github.com/ishad0w/minibookx-ctl/blob/main/docs/guide/display.md) e [jkbuha/WhateverXe](https://github.com/jkbuha/WhateverXe).
