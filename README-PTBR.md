# AULA F99 Noctis / ABNT2 — correção para o SignalRGB (`0xC3`)

Seu **AULA F99 Noctis ABNT2** aparece como **“Sinowealth Device”** no SignalRGB? Confira se o registro do dispositivo mostra `Unknown Device ID: [195]`. No teclado testado, o SignalRGB conseguia abrir a interface HID, mas não reconhecia o modelo `195` (`0xC3`). Esta correção da comunidade associa o modelo ao layout de iluminação do F99 que já vem no programa.

[English](README.md) · [Instalação por USB](#instalação) · [Remoção](#remoção) · [Como funciona](#como-funciona)

> [!IMPORTANT]
> **Use o cabo USB para os efeitos de iluminação.** A instalação padrão cobre a conexão por cabo. O plugin experimental do receptor atingiu cerca de 21 quadros por segundo, contra 44 pelo cabo. **Não grave outro firmware no teclado.**

## Hardware testado

Os testes usaram um **AULA F99 Noctis ABNT2** e o SignalRGB **2.5.86**.

| Conexão | VID:PID USB | Como aparecia antes da correção |
|---|---|---|
| Cabo USB | `258A:010C` | Sinowealth Device, com ID interno `195` (`0xC3`) |
| Receptor de 2,4 GHz | `3554:FA09` | OEM Wireless Keyboard, com um único LED para o teclado inteiro |

Outros dispositivos SinoWealth usam o mesmo `258A:010C`. Confira também o modelo do teclado e o **ID interno** no registro da conexão com fio. Estas foram as mensagens da unidade testada.

```text
Unknown Device ID: [195]
Model not found in library!
Unknown protocol for 195
```

## Instalação

1. Baixe o ZIP do repositório ou da versão publicada e extraia os arquivos.
2. Conecte o teclado pelo cabo USB. Salve suas alterações e feche o SignalRGB. O instalador encerra os processos do programa que ainda estiverem abertos.
3. Abra o PowerShell na pasta extraída e execute o comando abaixo.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Install.ps1
```

4. Abra o SignalRGB novamente. Confira se **AULA F99 Noctis ABNT2** aparece no lugar de **Sinowealth Device**.

Se o instalador não encontrar o plugin original, abra ou atualize o SignalRGB, feche o programa e tente novamente. Se a estrutura da entrada do F99 tiver mudado, **não force a alteração**. Relate o problema com a versão do SignalRGB e o registro do dispositivo sem dados pessoais.

## Remoção

> [!CAUTION]
> O desinstalador procura os **dois arquivos de plugin**, com e sem fio, mesmo que você só tenha instalado a correção para USB. Guarde uma cópia separada dos plugins personalizados que quiser manter.

Feche o SignalRGB e execute o comando na pasta extraída.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Uninstall.ps1
```

O script remove as cópias de usuário e tenta restaurar o backup mais recente de cada plugin. Quando não há backup, o SignalRGB volta a usar o plugin original. Reabra o programa para conferir o resultado.

## Como funciona

O repositório **não redistribui o plugin SinoWealth completo do SignalRGB**. O [instalador](scripts/Install.ps1) localiza o arquivo `Sinowealth_Keyboard_Controller.js` no computador e preserva o original. Se houver uma cópia de usuário, faz um backup antes de salvar a nova versão em `WhirlwindFX\Plugins`, dentro de Documentos.

A correção com fio adiciona apenas a associação do modelo `195` ao layout `F99`. Se o plugin original já incluir esse modelo, o instalador pula essa etapa. A opção `-Dongle` instala o plugin do receptor separadamente e também salva uma cópia anterior, se houver. Nenhuma das opções altera o firmware do teclado ou o mapeamento das teclas no Registro do Windows.

## Receptor 2.4 GHz (dongle): RGB por tecla

> [!WARNING]
> **Versão experimental, ainda não recomendada para uso diário.** Os efeitos rápidos ainda apresentam travamentos. Para testar, baixe a [prévia v1.1.0-beta.1](https://github.com/victormrreis/aula-f99-noctis-signalrgb-fix/releases/tag/v1.1.0-beta.1) ou o ZIP do repositório. Extraia os arquivos, feche o SignalRGB e execute o comando no PowerShell na pasta extraída.
>
> ```powershell
> powershell -ExecutionPolicy Bypass -File .\scripts\Install.ps1 -Dongle
> ```

O receptor se identifica como **2.4G Wireless Receiver**. O [plugin sem fio](plugins/OEM_Keyboard_Wireless_Controller.js) faz o SignalRGB exibir **AULA F99 Noctis (2.4G)** com iluminação por tecla. As conexões com e sem fio usam o mesmo layout F99. As teclas extras do ABNT2 continuam sem mapeamento.

### Ajustes do receptor

| Opção no SignalRGB | Efeito |
|---|---|
| **2.4G Smoothness / Colors** | Comece com **Balanced** (10 pacotes por quadro). **Smoothest** usa 8. **More colors** usa 13 e pode causar travamentos. |
| **2.4G Motion Smoothing** | Off, Light, Medium (padrão) ou Strong. Combina cada quadro com o anterior. Quanto maior a suavização, mais lenta a resposta. |
| **2.4G Log Stats** | Mostra quadros por segundo, pacotes por quadro e tamanho da paleta no console do dispositivo a cada cinco segundos. |

Na tela **Layout**, arraste o teclado até a posição desejada. O SignalRGB guarda a posição.

### Por que os efeitos ficam menos fluidos

O receptor usa relatórios de saída de 20 bytes na interface 1, página de uso `0xFF02`. Os grupos `[R, G, B, quantidade, códigos das teclas…]` ocupam vários pacotes. Os códigos correspondem aos índices dos LEDs do F99 com fio. O trabalho parte da pesquisa da comunidade na [issue #5166 do OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB/-/work_items/5166).

Nas [medições do receptor](diagnostics/2.4g-receiver-measurements.txt), a animação ficou fluida com até cerca de 10 pacotes por quadro e menos de 230 pacotes por segundo. Uma cor diferente em cada tecla exigiria cerca de 38 pacotes por quadro. O plugin reduz a paleta de cores com o algoritmo *median cut* e ajusta o intervalo entre os quadros conforme o tamanho. Até as cores uniformes seguem por tecla, pois o comando de cor sólida (`0x23`) causa travamentos. Ele só é usado para apagar todos os LEDs.

No SignalRGB, enviar 10 pacotes levou cerca de 28 ms em `device.write`. A espera padrão após `Render` acrescentava cerca de 33 ms. Com `device.setFrameRateTarget(60)`, a taxa observada passou de cerca de 16 para 21 quadros por segundo. O SignalRGB marca essa função como exclusiva para desenvolvimento. Reduzir o limite para oito pacotes não trouxe melhora visível, o que sugere uma limitação do rádio ou do teclado.

## Avisos

- A correção foi testada em uma unidade com ID `0xC3`. O VID:PID sozinho não comprova compatibilidade.
- Um plugin de usuário pode ter prioridade sobre atualizações futuras do SignalRGB. Quando o programa reconhecer o modelo oficialmente, remova a cópia personalizada e confira se o plugin original voltou a funcionar.
- A correção é independente da AULA e do SignalRGB. As marcas pertencem aos respectivos titulares.
