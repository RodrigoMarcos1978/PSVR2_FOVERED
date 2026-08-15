# PSVR2 FOVERED Helper

Helper para Windows criado para facilitar a configuração e o gerenciamento do **PlayStation VR2 no PC**, reunindo em uma única interface recursos relacionados ao **PSVR2 Toolkit, Eye Tracking, Dynamic Foveated Rendering, PimaxMagic4All, drivers da Sony e ferramentas experimentais de firmware**.

> Este projeto é independente e não possui vínculo oficial com Sony, PlayStation, Valve, Pimax ou com os desenvolvedores dos projetos utilizados.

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
