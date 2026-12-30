# PSVR2 FOVERED Helper

Helper para Windows criado para facilitar a configuração e o gerenciamento do **PlayStation VR2 no PC**, reunindo em uma única interface recursos relacionados ao **PSVR2 Toolkit, Eye Tracking, Dynamic Foveated Rendering, PimaxMagic4All, drivers da Sony e ferramentas experimentais de firmware**. // A Windows helper created to make it easier to set up and manage **PlayStation VR2 on PC**, bringing together in a single interface features related to **PSVR2 Toolkit, Eye Tracking, Dynamic Foveated Rendering, PimaxMagic4All, Sony drivers, and experimental firmware tools**.

> Este projeto é independente e não possui vínculo oficial com Sony, PlayStation, Valve, Pimax ou com os desenvolvedores dos projetos utilizados. // This project is independent and is not officially affiliated with Sony, PlayStation, Valve, Pimax, or the developers of the projects used.

---

# 🇧🇷 Português

## Sobre o projeto

O **PSVR2 FOVERED Helper** foi criado para simplificar várias etapas necessárias para utilizar recursos avançados do PSVR2 no PC.

Em vez de instalar, atualizar e configurar diferentes ferramentas manualmente, o Helper centraliza boa parte desse processo em uma única interface.

O programa pode detectar os componentes instalados, gerenciar versões do PSVR2 Toolkit, configurar recursos de Eye Tracking e Dynamic Foveated Rendering, restaurar o driver original da Sony e auxiliar em procedimentos experimentais relacionados ao firmware do headset.

---

## Principais recursos

### PSVR2 Toolkit

- Instalação da versão recomendada do PSVR2 Toolkit.
- Instalação da versão Beta/Experimental.
- Identificação da versão atualmente instalada.
- O botão da versão já instalada é automaticamente desabilitado.
- Backup automático do driver original da Sony.
- Restauração segura do driver original.
- Validação dos arquivos instalados através de hash.
- Detecção de novas releases incompatíveis com a versão atual do Helper.

---

### Eye Tracking

Permite instalar e executar as ferramentas necessárias para configuração do **Eye Tracking do PSVR2**.

Na versão Beta/Experimental do PSVR2 Toolkit, o Helper também disponibiliza o utilitário de configuração de:

- Eye Tracking
- Área de jogo
- Configurações necessárias do PSVR2 Toolkit

---

### Dynamic Foveated Rendering

Integração com **PimaxMagic4All** para utilização de Dynamic Foveated Rendering através do Eye Tracking do PSVR2.

Recursos disponíveis:

- Instalação do PimaxMagic4All.
- Atualização automática quando necessário.
- Inicialização manual do DFR.
- Inicialização automática em jogos compatíveis.
- Detecção de GPU compatível.
- Verificação do funcionamento através dos logs do PimaxMagic4All.
- Configuração automática inicial em modo Balanced.
- Restauração segura de arquivos de runtime modificados pelo PimaxMagic4All.

---

### Driver original da Sony

O Helper mantém uma cópia de segurança do driver original:

`driver_playstation_vr2_orig.dll`

Isso permite alternar entre o **PSVR2 Toolkit** e o **driver original da Sony** sem precisar reinstalar completamente o PlayStation VR2 App.

Antes de qualquer alteração, o backup é validado para reduzir o risco de perda do driver original.

---

### Detecção do PSVR2

O programa detecta automaticamente se o headset está conectado ao computador.

O PSVR2 deve estar:

- conectado ao PC;
- ligado pelo botão localizado na parte inferior do headset;
- conectado diretamente a uma porta USB adequada.

---

## Verificação de firmware

O Helper consegue consultar automaticamente:

- versão atual do firmware;
- versão de Recovery;
- Commit Hash;
- PCB ID.

A consulta utiliza o **PSVR2Updater** em um processo separado para evitar bloquear arquivos utilizados pelo PSVR2 Toolkit.

Se o headset estiver conectado mas a versão do firmware não puder ser identificada, o Helper orientará o usuário a:

1. Abrir o **PlayStation VR2 App oficial da Sony pela Steam**.
2. Concluir a configuração inicial.
3. Fechar o PlayStation VR2 App e o SteamVR.
4. Tentar novamente a verificação do firmware.

Essa primeira configuração é importante para que os drivers necessários do PSVR2 sejam corretamente inicializados no Windows.

---

## Firmware 6.00 — Experimental

A versão experimental do PSVR2 Toolkit pode exigir o **firmware 6.00**.

O Helper possui um fluxo assistido para:

- verificar o firmware atual;
- verificar a Recovery Version;
- baixar o firmware 6.00;
- validar a integridade do arquivo;
- preparar o headset em Recovery Mode quando necessário;
- executar a gravação;
- acompanhar o progresso da transferência;
- verificar novamente o firmware após o processo.

Se o firmware estiver acima ou abaixo de 6.00, o programa indicará:

> É necessário gravar o firmware 6.00.

### Proteções implementadas

Durante a gravação o Helper:

- fecha SteamVR e PlayStation VR2 App;
- confirma que os processos foram encerrados;
- impede o fechamento acidental do Helper;
- impede que uma segunda instância do programa encerre uma sessão que esteja realizando uma operação de firmware;
- mantém o Windows ativo durante a transferência;
- acompanha a quantidade de bytes enviados;
- detecta erros de transferência;
- não realiza nova tentativa automática após uma falha;
- verifica se o firmware 6.00 realmente foi aplicado após o headset reiniciar.

---

## Recovery Mode

Quando necessário, o Helper executa automaticamente o fluxo de Recovery Mode utilizando o `vr2jb`.

Durante essa etapa pode ser necessário seguir as instruções apresentadas pela ferramenta e desconectar/reconectar fisicamente o headset.

O Helper somente continua para a gravação quando consegue confirmar o estado esperado.

---

## Jailbreak

O Helper também oferece integração com o `vr2jb` para aplicar o jailbreak necessário para alguns recursos experimentais.

### Importante

O jailbreak atualmente é **não persistente**.

Isso significa que pode ser necessário aplicá-lo novamente após desligar completamente ou reinicializar o headset.

---

## Instância única

O PSVR2 FOVERED foi desenvolvido para trabalhar com apenas uma instância ativa.

Se o programa for aberto novamente:

- a sessão anterior é encerrada;
- a nova sessão assume o controle.

Isso funciona tanto para:

`PSVR2_FOVERED.exe`

quanto para:

`python PSVR2_FOVERED.py`

Outros programas ou scripts Python não são encerrados.

Se a sessão anterior estiver realizando uma operação de firmware, ela **não será encerrada por segurança**.

---

## Requisitos

- Windows 10 ou Windows 11 64-bit
- Steam
- SteamVR
- PlayStation VR2 App
- Adaptador oficial PSVR2 para PC
- Porta USB compatível
- Visual C++ Redistributable x64
- GPU compatível com os recursos utilizados

Para Dynamic Foveated Rendering através do PimaxMagic4All, uma GPU NVIDIA compatível pode ser necessária.

---

## Instalação

### Versão executável

Baixe o arquivo disponibilizado na seção **Releases**:

`PSVR2_FOVERED.exe`

Execute normalmente.

O Helper não precisa ser instalado no Windows.

---

### Executando pelo Python

Requer Python 3.10 ou superior.

```bash
python PSVR2_FOVERED.py
```

---

# 🇺🇸 English

## About the project

**PSVR2 FOVERED Helper** was created to simplify several steps required to use advanced PSVR2 features on PC.

Instead of manually installing, updating, and configuring different tools, the Helper centralizes much of this process in a single interface.

The program can detect installed components, manage PSVR2 Toolkit versions, configure Eye Tracking and Dynamic Foveated Rendering features, restore the original Sony driver, and assist with experimental procedures related to the headset's firmware.

---

## Key features

### PSVR2 Toolkit

- Install the recommended version of PSVR2 Toolkit.
- Install the Beta/Experimental version.
- Identify the currently installed version.
- The button for the already-installed version is automatically disabled.
- Automatic backup of the original Sony driver.
- Safe restoration of the original driver.
- Validation of installed files via hash.
- Detection of new releases incompatible with the current Helper version.

---

### Eye Tracking

Allows installing and running the tools needed to configure **PSVR2 Eye Tracking**.

In the Beta/Experimental version of PSVR2 Toolkit, the Helper also provides the configuration utility for:

- Eye Tracking
- Play area
- Required PSVR2 Toolkit settings

---

### Dynamic Foveated Rendering

Integration with **PimaxMagic4All** to use Dynamic Foveated Rendering through PSVR2 Eye Tracking.

Available features:

- Install PimaxMagic4All.
- Automatic update when needed.
- Manual start of DFR.
- Automatic start in compatible games.
- Detection of compatible GPU.
- Verification of operation through PimaxMagic4All logs.
- Initial automatic configuration in Balanced mode.
- Safe restoration of runtime files modified by PimaxMagic4All.

---

### Original Sony driver

The Helper keeps a backup copy of the original driver:

`driver_playstation_vr2_orig.dll`

This allows switching between **PSVR2 Toolkit** and the **original Sony driver** without needing to completely reinstall the PlayStation VR2 App.

Before any change, the backup is validated to reduce the risk of losing the original driver.

---

### PSVR2 detection

The program automatically detects whether the headset is connected to the computer.

The PSVR2 must be:

- connected to the PC;
- powered on via the button located on the bottom of the headset;
- connected directly to a suitable USB port.

---

## Firmware verification

The Helper can automatically query:

- current firmware version;
- Recovery version;
- Commit Hash;
- PCB ID.

The query uses **PSVR2Updater** in a separate process to avoid blocking files used by PSVR2 Toolkit.

If the headset is connected but the firmware version cannot be identified, the Helper will guide the user to:

1. Open the **official Sony PlayStation VR2 App via Steam**.
2. Complete the initial setup.
3. Close the PlayStation VR2 App and SteamVR.
4. Try the firmware verification again.

This first setup is important for the required PSVR2 drivers to be properly initialized in Windows.

---

## Firmware 6.00 — Experimental

The experimental version of PSVR2 Toolkit may require **firmware 6.00**.

The Helper has an assisted flow to:

- check the current firmware;
- check the Recovery Version;
- download firmware 6.00;
- validate file integrity;
- prepare the headset in Recovery Mode when needed;
- perform the flashing;
- monitor the transfer progress;
- verify the firmware again after the process.

If the firmware is above or below 6.00, the program will indicate:

> Firmware 6.00 needs to be flashed.

### Implemented protections

During flashing, the Helper:

- closes SteamVR and PlayStation VR2 App;
- confirms that the processes have been terminated;
- prevents accidental closing of the Helper;
- prevents a second instance of the program from terminating a session that is performing a firmware operation;
- keeps Windows active during the transfer;
- tracks the number of bytes sent;
- detects transfer errors;
- does not retry automatically after a failure;
- verifies whether firmware 6.00 was actually applied after the headset restarts.

---

## Recovery Mode

When needed, the Helper automatically runs the Recovery Mode flow using `vr2jb`.

During this step, you may need to follow the instructions presented by the tool and physically disconnect/reconnect the headset.

The Helper only continues to the flashing when it can confirm the expected state.

---

## Jailbreak

The Helper also offers integration with `vr2jb` to apply the jailbreak needed for some experimental features.

### Important

The jailbreak is currently **non-persistent**.

This means it may need to be applied again after completely powering off or restarting the headset.

---

## Single instance

PSVR2 FOVERED was developed to work with only one active instance.

If the program is opened again:

- the previous session is terminated;
- the new session takes over control.

This works for both:

`PSVR2_FOVERED.exe`

and:

`python PSVR2_FOVERED.py`

Other programs or Python scripts are not terminated.

If the previous session is performing a firmware operation, it **will not be terminated for safety**.

---

## Requirements

- Windows 10 or Windows 11 64-bit
- Steam
- SteamVR
- PlayStation VR2 App
- Official PSVR2 adapter for PC
- Compatible USB port
- Visual C++ Redistributable x64
- GPU compatible with the features used

For Dynamic Foveated Rendering through PimaxMagic4All, a compatible NVIDIA GPU may be required.

---

## Installation

### Executable version

Download the file provided in the **Releases** section:

`PSVR2_FOVERED.exe`

Run it normally.

The Helper does not need to be installed on Windows.

---

### Running via Python

Requires Python 3.10 or later.

```bash
python PSVR2_FOVERED.py
```
