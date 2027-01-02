# kotsubu-pearl — um minerador PearlHash não oficial para GPUs NVIDIA (Windows e Linux)

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | [Español](README.es.md) | **Português (Brasil)** | [Türkçe](README.tr.md) | [한국어](README.ko.md) | [Tiếng Việt](README.vi.md)

> Esta é uma tradução do README.md (inglês). Em caso de divergência, vale o texto em inglês.

**Não oficial.** Este é um projeto de hobby. Não tem vínculo com o projeto Pearl, com a NVIDIA nem com nenhuma
pool de mineração, e não é endossado por eles.

É baseado no *blackwell_pearl_miner* (bpm), dos colaboradores desse projeto (licença ISC), com alterações de kotsubu.
https://github.com/pushsoftnow/blackwell_pearl_miner

Cada share é conferido com o verificador oficial do Pearl (`zk-pow`) antes de ser enviado à pool.

Para dúvidas e relatos de erros, use a página de Issues deste projeto no GitHub: https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## O que há neste pacote

| Arquivo | O que é |
|---|---|
| `kotsubu-pearl.exe` | O minerador. É um único arquivo: não precisa de nenhum outro arquivo junto dele. |
| `start-example.bat` | Um arquivo de inicialização de exemplo. Copie-o, defina a sua pool e a sua carteira na cópia e dê um duplo clique na cópia. |
| `README.md` | O original em inglês desta descrição (`README.<language>.md`: as traduções). |
| `LICENSE` | Licença deste programa (ISC). |
| `THIRD_PARTY_NOTICES.md` | Componentes em que o programa se baseia (Pearl, CUTLASS, runtime do CUDA). |
| `THIRD_PARTY_LICENSES.txt` | Textos das licenças das bibliotecas Rust incluídas no programa. |
| `SHA256SUMS.txt` | SHA-256 dos arquivos deste pacote. |

A tabela mostra o pacote para Windows. O pacote para Linux tem três outros arquivos no lugar dos dois primeiros da tabela: veja "Linux" abaixo.

## Requisitos

* Windows 10 ou 11, 64 bits
* GPU NVIDIA GeForce da série RTX 50 (compute capability 12.0) com pelo menos 2 GiB de memória de GPU livre
* Um driver gráfico recente da NVIDIA (um que tenha suporte ao CUDA 12.8 ou mais novo). O CUDA Toolkit **não** é necessário.

Testado em uma única placa da série RTX 50. Espera-se que funcione em outras placas da série, mas elas não foram
testadas.
Testado pela última vez com o driver da NVIDIA 621.47.

Esta versão é somente para a série RTX 50. Ela não traz código para placas mais antigas (série RTX 40 e anteriores).

Para o Linux, veja "Linux" abaixo.

## Antes de começar

* **Confira o download.** No PowerShell, `Get-FileHash .\kotsubu-pearl.exe` deve mostrar o SHA-256 que está em
  `SHA256SUMS.txt` (no antigo Prompt de Comando: `certutil -hashfile kotsubu-pearl.exe SHA256`).
  Baixe somente de https://github.com/akabone-kotsubu/kotsubu-pearl/releases.
* **Antivírus.** Programas de mineração costumam ser sinalizados por antivírus, seja quem for o autor. Não
  desative o antivírus. Se ele reclamar, confira o hash como indicado acima e decida você mesmo.
* **Aviso do Windows.** O `kotsubu-pearl.exe` não tem assinatura de código. Na primeira vez que você iniciar uma cópia
  baixada, o Windows pode mostrar "Windows protected your PC". Confira o hash como indicado acima antes de decidir
  executá-lo.
* **Calor e consumo.** Na mineração, a GPU trabalha em carga total o tempo todo. Acompanhe a temperatura e o
  consumo. Quando a GPU atinge 85 °C, o minerador para de minerar e encerra sozinho (`--max-temp`). Ele não altera nem o limite de potência da GPU nem as frequências de clock dela.

## Início rápido

1. Abra o PowerShell na pasta onde está o `kotsubu-pearl.exe`.

2. Execute o autoteste embutido. Ele funciona offline, não precisa de pool nem de carteira e leva cerca de dez
   segundos:

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   Ele deve terminar com `self-test passed`. Se isso não acontecer, não minere com esta versão neste PC.

3. Comece a minerar. Pegue o endereço da pool na página da própria pool:

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS` é o que a sua pool pede (um endereço Pearl ou um ID de conta da pool). `rig1` é um nome qualquer
   para este PC.

   Algumas pools não leem `--worker`: elas leem o nome escrito depois do endereço, como em `YOUR_ADDRESS/rig1`. Se a
   página da sua pool mostrar um nome que você não informou, escreva `--wallet YOUR_ADDRESS/rig1` (`--worker` pode
   ficar como está). A página da própria pool diz qual formato ela espera.

   Em vez de digitar o comando toda vez, você pode copiar o `start-example.bat`, definir os mesmos valores na
   cópia com um editor de texto e dar um duplo clique na cópia.

4. Pare com Ctrl+C. O minerador conclui a etapa em andamento e aguarda as últimas respostas da pool. Um segundo
   Ctrl+C encerra na hora.

## Opções

| Opção | Significado |
|---|---|
| `--pool URL` | Endereço da pool: `HOST:PORT`, `stratum+tcp://HOST:PORT` ou `stratum+ssl://HOST:PORT` (TLS). Repita a opção para cada pool de reserva |
| `--wallet`, `--worker` | O que a pool pede no login |
| `--password TEXT` | Senha da pool, se a sua pool pedir uma. Sem esta opção, o minerador usa a variável de ambiente `POOL_PASSWORD` se ela estiver definida, e `x` se não estiver |
| `--seconds N` | Parar após N segundos de mineração, ou quando a pool não tiver enviado nenhum trabalho nos primeiros N segundos (padrão: sem limite) |
| `--device N` | Número da GPU (padrão 0) |
| `--list-devices` | Listar as GPUs com os números para `--device` e encerrar |
| `--max-temp C` | Parar de minerar e encerrar nesta temperatura da GPU (padrão 85 °C) |
| `--resume-temp C` | Com esta opção, o minerador não encerra ao atingir `--max-temp`: ele espera e volta a minerar quando a GPU esfria até a temperatura informada aqui. Uma espera dura pelo menos um minuto e fica mais longa cada vez que o limite é atingido de novo logo depois de a mineração ter recomeçado. |
| `--max-rejects N` | Refazer o login na pool após N shares recusados em sequência (padrão 10; 0 = nunca) |
| `--watchdog-seconds N` | Encerrar com o código de saída 4 quando a mineração não avançar por N segundos, por exemplo porque a GPU parou de responder (padrão 300; 0 = desativado) |
| `--api-port PORT` | Status em JSON em `http://127.0.0.1:PORT/` (desativado por padrão; somente deste PC, somente leitura) |
| `--background` | Pausar enquanto outro programa faz cálculos na GPU. No Windows, enquanto o minerador é executado com esta opção, ele também dá ao seu próprio trabalho na GPU a prioridade mais baixa, para que o trabalho dos outros programas seja feito primeiro. Isso não altera nenhuma configuração do Windows, e a prioridade baixa deixa de valer quando o minerador é encerrado. |
| `--tune` | Cronometrar uma vez, na sua GPU, as variantes de kernel que vêm com o programa e usar a mais rápida a partir de então |
| `--log PATH` | Registro de eventos em linhas JSON (padrão `logs\kotsubu-pearl-<time>.jsonl`) |
| `--cpu` | Minerar com o processador em vez da GPU (experimental, muito mais lento que uma GPU; requer AVX2) |
| `--json` | Mostrar os eventos como linhas JSON em vez da exibição normal (para ferramentas de monitoramento) |

`.\kotsubu-pearl.exe --help` lista mais opções.

O código de saída do `kotsubu-pearl.exe` indica a um script como uma execução de mineração terminou:

| Código de saída | Significado |
|---|---|
| 0 | Você pressionou Ctrl+C uma vez, ou o tempo de `--seconds` terminou e a pool tinha aceitado pelo menos um share |
| 1 | Um erro. O programa também termina com este código diante de alguns erros nas opções da linha de comando |
| 2 | Os demais erros nas opções da linha de comando, por exemplo uma opção que não existe; ou o tempo de `--seconds` terminou e a pool não tinha aceitado nenhum share |
| 3 | A GPU atingiu o limite do `--max-temp`, ou o limite de potência da GPU não era o indicado com `--power-limit` |
| 4 | A mineração não avançou durante o tempo de `--watchdog-seconds` |
| 130 | Você pressionou Ctrl+C pela segunda vez |

Com `stratum+ssl://`, o certificado da pool é verificado em relação às autoridades certificadoras públicas e ao
nome do host. Não há opção para pular essa verificação: uma pool com certificado autoassinado é recusada.

Por padrão, o minerador não abre nenhuma porta para conexões de entrada. Com `--api-port PORT` ele fornece o
status em JSON em `http://127.0.0.1:PORT/` (velocidade, shares, pool, temperatura da GPU). Somente programas
deste PC conseguem acessar esse status, que é somente leitura (nada pode ser parado ou alterado por meio dele),
e o endereço da carteira não é mostrado (é substituído pela mesma máscara usada no registro de eventos). Uma
ferramenta de monitoramento também pode ler a saída do `--json` ou o registro de eventos.

## Mais de uma GPU

Cada processo do `kotsubu-pearl.exe` minera em uma única GPU. Em um PC com várias GPUs, inicie um processo por GPU: `--device 0`,
`--device 1` e assim por diante. Com o `start-example.bat`, faça uma cópia do arquivo por GPU e escreva a opção
na linha `EXTRA` de cada cópia. Dê a cada processo o seu próprio nome de `--worker`, para que a pool os mostre
separadamente. Dê também a cada um o seu próprio arquivo de `--log`.
Em uma pool que lê o nome escrito depois do endereço (veja "Início rápido"), escreva um nome diferente depois do
endereço para cada processo.

Isso não foi testado em um PC com mais de uma GPU.

## Linux

O pacote para Linux, `kotsubu-pearl-0.1.4-linux64.tar.gz`, contém o mesmo minerador. O restante desta descrição
também se aplica a ele. Esta seção lista o que é diferente.

**Verificado somente no WSL2.** A versão para Linux foi compilada e testada no WSL2 (Ubuntu 24.04 dentro do Windows,
com o driver da NVIDIA para Windows). Ela ainda não foi executada em um PC que inicia diretamente no Linux, nem em um
sistema operacional de mineração. Por favor, considere-a experimental.

### O que há no pacote para Linux

| Arquivo | O que é |
|---|---|
| `kotsubu-pearl` | O minerador. É um único arquivo: não precisa de nenhum outro arquivo junto dele. |
| `start-example.sh` | Um arquivo de inicialização de exemplo. Copie-o, defina a sua pool e a sua carteira na cópia e execute a cópia. |
| `kotsubu-pearl.service.example` | Um exemplo de unidade de usuário do systemd, para executar o minerador como serviço. |

Os outros arquivos são os mesmos do pacote para Windows.

### Requisitos no Linux

* Linux de 64 bits em um processador x86-64, com a glibc 2.34 ou mais nova (por exemplo, Ubuntu 22.04 ou posterior)
* Uma GPU como a listada em "Requisitos" acima, com o driver da NVIDIA para Linux (um que tenha suporte ao CUDA 12.8 ou mais novo).
  O CUDA Toolkit **não** é necessário.
* O acesso de root não é necessário. O minerador não o pede.

### Confira o download e descompacte-o

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

O primeiro comando deve mostrar o SHA-256 que aparece na página da release. O último deve mostrar `OK` para cada arquivo.
Baixe somente de https://github.com/akabone-kotsubu/kotsubu-pearl/releases.

### Iniciar

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

O autoteste deve terminar com `self-test passed`. Se isso não acontecer, não minere com esta versão neste PC.
Pare o minerador com Ctrl+C, como no Windows.

Em vez de digitar o comando toda vez, você pode copiar o `start-example.sh` (por exemplo, para `start.sh`), definir os
mesmos valores na cópia com um editor de texto e executá-la com `sh start.sh`. Para executar o minerador como serviço,
veja as primeiras linhas do `kotsubu-pearl.service.example`.

### O que mais é diferente

* Onde esta descrição diz `kotsubu-pearl.exe`, o arquivo no Linux é `kotsubu-pearl`. Inicie-o com `./kotsubu-pearl`.
* A biblioteca de kernels da GPU é carregada a partir da memória: o minerador não grava nenhum arquivo de
  biblioteca em uma pasta temporária.
* O resultado do `--tune` vai para `~/.cache/kotsubu-pearl/tune.json`. Se `XDG_CACHE_HOME` estiver definida, o
  resultado vai para `$XDG_CACHE_HOME/kotsubu-pearl/tune.json` em vez disso.
* O registro de eventos é `logs/kotsubu-pearl-<time>.jsonl` na pasta atual.
* As observações sobre antivírus e sobre o aviso do Windows não se aplicam.
* `--background` não está disponível no WSL (Linux dentro do Windows). Lá, o driver da NVIDIA não distingue o
  trabalho do próprio minerador do trabalho de outro programa, por isso, com essa opção, o minerador pausaria
  repetidamente por causa do seu próprio trabalho. No WSL, o minerador se recusa a iniciar com `--background`.
  Se você quiser o `--background` em um PC com Windows, use o pacote para Windows.
* Em um PC que inicia diretamente no Linux, esta versão ainda não foi executada com `--background`.
* A versão para Linux tem uma opção a mais, `--priority PATH`: o minerador pausa enquanto o programa indicado faz
  cálculos na GPU. No WSL essa opção não funciona: lá, o driver da NVIDIA não informa qual programa faz cálculos
  na GPU, por isso o minerador não pausa para o programa indicado, ou pausa por um instante e volta a minerar
  enquanto esse programa ainda faz cálculos. Quando é iniciado com `--priority` no WSL, o minerador mostra uma
  nota dizendo que o `--priority` não funciona lá. Em um PC que inicia diretamente no Linux, esta versão ainda
  não foi executada com `--priority`.
* Ao relatar um problema, informe a sua distribuição Linux e a versão dela no lugar da versão do Windows.

## O que significam as linhas de share

| Na tela | Significado |
|---|---|
| `SHARE ACCEPTED` | A pool aceitou o share. |
| `SHARE STALE` | A pool já tinha passado para o próximo trabalho quando o share chegou. Não há nada de errado: isso acontece de vez em quando em todas as pools. |
| `SHARE REJECTED` | A pool recusou o share por outro motivo. Isso não deveria acontecer. Se continuar acontecendo, pare e relate o problema. Depois de 10 em sequência, o minerador refaz o login na pool por conta própria (`--max-rejects`). |

Se a conexão com a pool for perdida, o minerador tenta de novo a cada poucos segundos até que ela volte.

## Se algo der errado

| O que você vê | O que fazer |
|---|---|
| A janela fecha na hora quando você dá um duplo clique no `kotsubu-pearl.exe` | O minerador precisa de opções. Inicie-o pelo PowerShell ou por uma cópia do `start-example.bat`. |
| O Windows mostra "Windows protected your PC" | O arquivo não tem assinatura de código e é novo para o Windows. Confira primeiro o SHA-256 e depois decida você mesmo. |
| O `kotsubu-pearl.exe` ou o `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` sumiu | O seu antivírus o removeu. Veja "Antes de começar". |
| `this build has no kernels for ...` | A GPU não é uma placa da série RTX 50. Esta versão não consegue usá-la. |
| `invalid device ordinal` | Não há GPU com o número informado em `--device`. A primeira GPU é a 0. |
| Outro `CUDA ... failed` | Atualize o driver da NVIDIA, reinicie o PC e execute o `--self-test` de novo. |
| `TLS handshake ... invalid peer certificate` | O certificado da pool não passou na verificação. Confira o nome do host e se a porta é a porta TLS (SSL) da pool. |
| `pool did not authorize` | A pool não aceitou o login. Compare `--wallet` e `--worker` com a página da própria pool. |
| `mining stopped: GPU temperature ...` | A GPU atingiu o limite do `--max-temp`. Melhore o resfriamento antes de começar de novo. Nesse caso o kotsubu-pearl encerra com o código de saída 3, assim um script seu que o reinicie pode distinguir essa parada de um erro e deixá-lo parado. Com `--resume-temp C` o minerador não encerra aqui: ele espera e volta a minerar quando a GPU esfria até essa temperatura. Deixe a opção de fora se quiser que o minerador permaneça parado depois de um problema de resfriamento. |
| `WATCHDOG: mining made no progress ...` | A GPU parou de responder e o minerador encerrou com o código de saída 4. O `start-example.bat` o inicia de novo sozinho (até 5 vezes). Se isso se repetir, atualize o driver da NVIDIA, reverta qualquer overclock ou undervolt da GPU para o padrão e verifique a fonte de alimentação do PC e o resfriamento. |
| A maioria dos shares é `SHARE STALE` | Verifique a sua conexão com a internet ou escolha um servidor da pool mais perto de você. |
| A janela não mostra linhas novas | A janela está retendo a saída: isso acontece quando você clica dentro dela e fica texto selecionado. Pressione Esc ou Enter. A mineração continuou enquanto isso, e o registro de eventos tem todas as linhas. |

Ao relatar um problema, inclua, por favor: a linha que começa com `diag:` (o minerador a mostra depois de um erro),
o nome da sua GPU, a sua versão do Windows, o comando que você executou (com o endereço da sua carteira removido) e o registro de eventos de `logs\`.
O guia para relatar problemas diz onde encontrar cada um desses itens e o que você não deve publicar:
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## Taxa do desenvolvedor

Esta versão minera para o desenvolvedor durante 1 % do tempo: depois de cada hora (aproximadamente) de mineração para você, ela minera para o desenvolvedor por 36 segundos. Na mineração em pool, o
minerador abre, em intervalos regulares e por um curto período, um segundo login na mesma pool (nome de worker
`devfee`) e depois volta ao seu login; enquanto isso, a sua conexão continua aberta. Cada período aparece na
tela e no registro de eventos (`fee_slice`).
O primeiro período ocorre cerca de 30 minutos após o início.
A contagem recomeça do zero cada vez que o programa é iniciado. Uma execução que termina antes do primeiro período não tem nenhum período. Uma execução que termina pouco depois do primeiro período minerou para o desenvolvedor por até cerca de 2 % do tempo dessa execução.
O tempo durante o qual o minerador não minera não é contado; por exemplo, o tempo em que o PC está em suspensão, ou o tempo de uma pausa causada pela opção `--resume-temp` ou `--background`. Se uma dessas duas opções pausar o minerador enquanto ele estiver minerando para o desenvolvedor, a mineração para o desenvolvedor termina nesse momento, e o restante dos 36 segundos não é compensado depois.
A taxa é fixa nesta versão: não há opção para alterá-la nem para desativá-la. `.\kotsubu-pearl.exe --fee-info` mostra a taxa desta versão.
O endereço do desenvolvedor não é mostrado na tela. No registro de eventos, ele é substituído pela mesma máscara usada no seu próprio endereço.

## O que o minerador grava no seu PC

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — a biblioteca de kernels da GPU. Ela é gravada a partir do `kotsubu-pearl.exe` na
  primeira inicialização, e de novo sempre que o arquivo estiver faltando ou for diferente da cópia que está dentro do programa.
  Uma versão nova do programa com uma biblioteca alterada grava um arquivo novo com outro nome, e o arquivo antigo permanece. Você pode apagar os arquivos antigos enquanto o minerador não estiver em execução.
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — o resultado do `--tune`.
* `logs\kotsubu-pearl-<time>.jsonl` na pasta atual — o registro de eventos. O endereço da sua carteira não é gravado nele: no lugar dele,
  o registro tem apenas o prefixo com que todo endereço Pearl começa, e o comprimento do endereço, como em `prl1...(63 characters)`. Um nome de login com menos de 8 caracteres (por exemplo, um nome curto de conta da pool) é gravado como está.
  Mesmo assim, o registro contém o seu nome de worker e o endereço da pool; por isso, leia um registro antes de compartilhá-lo. Com `--background` ou `--priority`, o registro contém também os nomes dos programas por causa dos quais o minerador pausou (no Linux, com as pastas).
* `accepted-pool-proof.json` na pasta do registro de eventos — o último share que a pool aceitou. Enquanto o minerador grava esse arquivo, há por um momento um arquivo temporário ao lado dele (`accepted-pool-proof.json.<number>.tmp`).

O minerador se conecta somente à pool ou às pools que você indicar. Não tem verificação de atualizações e não envia dados de uso.

## Situação

O que foi verificado e o que não foi:

* Verificado: o autoteste e a mineração em três pools, em uma única placa da série RTX 50: na primeira pool por TCP sem
  criptografia e por TLS (a execução mais longa durou 2 horas), na segunda e na terceira por TCP sem criptografia durante 15 minutos em cada uma.
* Verificado apenas em uma pool de teste embutida no minerador, não em uma pool real: a reconexão após uma perda de
  conexão.
* `--background` foi verificado apenas em um único PC com Windows 11. Em uma pool de teste embutida no minerador, outro
  programa começou 13 vezes a fazer cálculos na GPU, e o minerador pausou todas as vezes. Na primeira pool, isso
  aconteceu 6 vezes: o minerador pausou todas as vezes e, depois de cada pausa, os shares voltaram a ser aceitos.
* A própria versão para Windows foi executada na primeira pool por 35 minutos por TLS, com `--background`. Nesses 35 minutos, essa versão
  fez uma vez a troca de ida e volta para o login da taxa. No login do usuário, todos os shares foram aceitos, menos um; esse share chegou quando a pool já tinha passado para o próximo trabalho (`SHARE STALE`). Durante os 36 segundos no login da taxa, não foi encontrado nenhum share. As demais execuções foram feitas com várias versões anteriores.
* A versão para Linux: verificada somente no WSL2 (o autoteste, uma pool de teste embutida no minerador e uma execução
  na primeira pool por 35 minutos por TLS). Nesses 35 minutos, essa versão fez uma vez a troca de ida e volta para o
  login da taxa. No login do usuário, todos os shares foram aceitos. No login da taxa, foi encontrado um share, e ele foi aceito. Essa versão ainda não foi executada em um PC que inicia diretamente no Linux.
* Ainda não verificado: execuções com mais de 2 horas, outras pools, outras GPUs, mais de uma GPU,
  um PC em que nunca foram instalados nem o CUDA Toolkit nem o Visual Studio.

Por favor, considere que esta versão está em estágio inicial.

## Licença

ISC, veja `LICENSE`. Os componentes de terceiros mantêm suas próprias licenças: veja `THIRD_PARTY_NOTICES.md` e
`THIRD_PARTY_LICENSES.txt`.

Este software é fornecido como está, sem garantia. Use por sua conta e risco.
