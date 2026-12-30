# Industrial Conveyor Automation

Projeto de automação em **Ladder** e **SCL** para um CPU Siemens S7-1500, testado sem hardware com **S7-PLCSIM Advanced** e uma cena 3D em **Factory I/O**.

*English: a simulated conveyor controlled by an S7-1500 program (LAD and SCL): start/stop latch, part counter, 10 s jam alarm with manual reset, status lights, one-box-at-a-time feeding and a WinCC operator screen.*

## Objetivo

Este é um projeto **simples**, feito para integrar várias tecnologias e saberes num só sistema: uma esteira simulada, controlada por um PLC, que vai ganhando operação, registo de dados e comunicação com outros sistemas. A versão atual cobre o controlo; o resto está no plano abaixo.

*English: a simple project built to bring several technologies together around one simulated conveyor, one phase at a time.*

## Vídeo de demonstração

[![Ver o vídeo de demonstração no YouTube](images/video-thumbnail.jpg)](https://youtu.be/YsMy6LxrVdU)

▶ [Ver no YouTube](https://youtu.be/YsMy6LxrVdU) (2 min 48 s, legendas em inglês). O som do simulador foi acrescentado na edição.

## Capturas

![TIA Portal em monitorização, Factory I/O e PLCSIM Advanced](images/tia-factoryio-lado-a-lado.jpg)

![Cena no Factory I/O](images/factoryio-cena.jpg)

## Ecrã de operador (HMI)

![Ecrã de operador no simulador do WinCC](images/hmi-ecra-operador.jpg)

HMI **KTP700 Basic PN** feita em WinCC e testada no simulador, ligada ao PLC virtual:

- Botões **START**, **STOP** e **RESET**.
- Indicadores **RUNNING** (verde), **ALARM** (amarelo) e **STOPPED** (vermelho).
- Contador de peças.
- **RUN TIME (s)**, **FAULTS** e **PARTS / MIN** (ver [Indicadores de produção](#indicadores-de-produção-scl)).

Os botões da HMI escrevem bits próprios e não as entradas físicas. Uma network em **SCL** no OB1 junta as duas origens, por isso o quadro da cena e a HMI funcionam ao mesmo tempo:

```scl
"Cmd_Start" := "B_Start" OR "HMI_Start";
"Cmd_Stop"  := "B_Stop" AND NOT "HMI_Stop";   // Stop NC: TRUE em repouso
"Cmd_Reset" := "B_Reset" OR "HMI_Reset";
```

### Porquê SCL nesta parte

São três expressões booleanas, sem memória nem temporização. Em SCL:

- cada comando fica numa linha, e as três origens (física e HMI) leem-se lado a lado;
- o `AND NOT` do Stop fica explícito, com o comentário sobre o contacto NC na própria linha;
- juntar outra origem de comando (por exemplo, um painel remoto) é acrescentar um termo à expressão.

Em Ladder funcionaria igualmente bem, com três redes. A escolha é de legibilidade, não de desempenho. O controlo da máquina (arranque, encravamento, alarme) ficou em **Ladder**, onde o estado de cada contacto se vê facilmente em monitorização. A regra que segui: Ladder para lógica de contactos, SCL para expressões, cálculos e tratamento de dados.

| Endereço | Tag | Função |
| --- | --- | --- |
| %M10.0 | HMI_Start | Botão START da HMI |
| %M10.1 | HMI_Stop | Botão STOP da HMI |
| %M10.2 | HMI_Reset | Botão RESET da HMI |
| %M10.3 | Cmd_Start | Comando Start usado pelo FB_Esteira |
| %M10.4 | Cmd_Stop | Comando Stop usado pelo FB_Esteira |
| %M10.5 | Cmd_Reset | Comando Reset usado pelo FB_Esteira |

## Indicadores de produção (SCL)

Bloco [`FB_Indicadores`](tia/scl/FB_Indicadores.scl), escrito em **SCL** e chamado no OB1. Só lê o motor, o alarme e o contador; não altera o controlo da esteira.

| Indicador | Cálculo | Reset |
| --- | --- | --- |
| Tempo em operação (s) | Um impulso por segundo (TON) enquanto o motor está ligado | Volta a 0 |
| Número de falhas | Soma 1 quando o alarme passa a ativo (flanco) | Mantém-se |
| Peças por minuto | `peças * 60 / tempo`, protegido contra divisão por zero | Volta a 0 |

**Porquê SCL aqui:** há contas, conversões de tipo (`INT` e `DINT` para `REAL`) e uma condição para evitar dividir por zero. Em SCL são poucas linhas legíveis; em Ladder seriam vários blocos `CONV`, `MUL` e `DIV` espalhados por redes.

O número de falhas sobrevive ao Reset para não se perder o registo ao limpar o alarme. Não é retentivo: recomeça a 0 quando o PLC reinicia.

## O que faz

- **Start / Stop** com auto-retenção. O Start atua só no flanco, por isso um botão preso não rearranca a esteira.
- **Uma caixa de cada vez:** só é emitida uma nova caixa depois de a anterior passar no sensor de saída.
- **Contador de peças**, mostrado num visor na cena.
- **Alarme de encravamento:** se a caixa não chegar à saída em 10 s com o motor ligado, o motor para e ligam a luz de aviso, a sirene e a luz amarela.
- **Reset** limpa o alarme e o contador. Depois é preciso um novo Start.
- **Sinalização:** verde em operação, amarelo em alarme, vermelho parada.

## Ferramentas

| Ferramenta | Versão |
| --- | --- |
| TIA Portal | V21.1 |
| WinCC (HMI) e Runtime Simulator | V21.1 |
| S7-PLCSIM Advanced | V9 |
| Factory I/O | 2.5.10 |
| CPU | 1511-1 PN (simulado), 192.168.0.1 |

## Entradas e saídas

| Endereço | Tag | Função na cena |
| --- | --- | --- |
| %I0.0 | S_Entrada | Sensor difuso na entrada |
| %I0.1 | FIO_Running | Simulação a correr |
| %I0.2 | B_Start | Botão Start |
| %I0.3 | B_Stop | Botão Stop (NC: TRUE em repouso) |
| %I0.4 | B_Reset | Botão Reset |
| %I0.5 | S_Saida | Sensor retrorrefletivo na saída (TRUE sem caixa) |
| %Q0.0 | Q_Motor | Esteira |
| %Q0.1 | L_Alarme | Luz de aviso |
| %Q0.2 | L_Verde | Torre luminosa, verde |
| %Q0.3 | L_Amarela | Torre luminosa, amarela |
| %Q0.4 | L_Vermelha | Torre luminosa, vermelha |
| %Q0.5 | Q_Sirene | Sirene |
| %Q0.6 | Q_Emitir | Emissor de caixas |
| %QD30 | Visor_Pecas | Visor digital (Real) |

## Estrutura do programa

| Bloco | Função |
| --- | --- |
| Main [OB1] | Liga as E/S aos blocos, junta os comandos físicos e da HMI (SCL), converte o contador para o visor e comanda as luzes e a sirene |
| FB_Esteira [FB1] + FB_Esteira_DB | Motor, caixa em trânsito, temporizador, alarme e contador |
| FC_Alimentacao [FC1] | Permissão para emitir a caixa seguinte |
| FB_Indicadores [FB2] + FB_Indicadores_DB | Tempo em operação, número de falhas e peças por minuto (SCL) |

A permissão de alimentação é: `Motor AND NOT Alarme AND NOT PecaEmTransito`.

![Chamada do FB_Esteira em monitorização](images/tia-main-monitoring.jpg)

### Redes do FB_Esteira

1. **Motor:** flanco do Start ou retenção, com Stop e sem alarme.
2. **Caixa em trânsito:** ativa no sensor de entrada, termina no sensor de saída ou no Reset.
3. **Encravamento:** temporizador TON de 10 s com caixa em trânsito e motor ligado.
4. **Alarme:** memorizado até ao Reset.
5. **Contador:** CTU incrementado pelo sensor de saída.

![Motor e caixa em trânsito](images/tia-fb-motor-transito.jpg)
![Alarme e contador](images/tia-fb-alarme-contador.jpg)

## Testes feitos (28/12/2026)

| Teste | Resultado observado |
| --- | --- |
| Carregar em Start | Esteira anda, luz verde |
| Carregar em Stop | Esteira para, luz vermelha |
| Caixa não chega à saída em cerca de 10 s | Motor para; luz de aviso, luz amarela e sirene |
| Reset depois do alarme | Alarme limpo, luz vermelha; só anda com novo Start |
| Caixas a chegar à saída | Contador 1, 2 |
| Reset | Contador volta a 0 |
| Cerca de 35 s em funcionamento normal | Uma caixa de cada vez, sem falsos alarmes |

Em 29/12/2026, retirando a caixa da esteira a meio do percurso e voltando a carregar em Start, o alarme disparou. Depois de Reset e Start, o contador voltou a contar a partir de 0.

### Testes da HMI (30/12/2026)

| Teste | Resultado observado |
| --- | --- |
| START na HMI | Esteira anda, indicador verde, contador sobe |
| STOP na HMI | Esteira para, indicador vermelho |
| Factory I/O em pausa mais de 10 s com a esteira ligada | Indicador de alarme amarelo |
| RESET na HMI | Alarme limpo, contador a 0, indicador vermelho |
| Contador na HMI e visor na cena | Mesmo valor (8) |

### Testes dos indicadores (30/12/2026)

| Teste | Resultado observado |
| --- | --- |
| 60 s em funcionamento | 8 peças, 60 s, 8.0 peças/min |
| Factory I/O em pausa até disparar o alarme | Falhas 1 (uma só vez enquanto o alarme fica ativo); tempo parado em 75 s |
| RESET | Peças 0, tempo 0, falhas continua 1 |
| 45 s depois de novo START | 7 peças, 45 s, 9.3 peças/min |

## Decisões

- **Bits separados para a HMI:** o Factory I/O escreve as entradas `%I`, por isso a HMI não lhes pode escrever.
- **FB com DB de instância** para o estado da esteira (memórias, temporizador, contador), para poder reutilizar o bloco.
- **FC separado** para a alimentação, que não precisa de memória.
- **Stop em NC:** um fio partido para a máquina.

## Instalação

Testado em Windows 11. Usar só os downloads oficiais.

| Programa | Para que serve | Onde obter | Licença |
| --- | --- | --- | --- |
| TIA Portal V21.1 (STEP 7) | Programar o PLC | [Siemens Industry Online Support](https://support.industry.siemens.com) (pede conta) | Trial de 21 dias |
| S7-PLCSIM Advanced V9 | PLC virtual | Siemens Industry Online Support | Trial de 21 dias |
| Factory I/O 2.5.10 | Cena 3D | [factoryio.com](https://factoryio.com) | Precisa de uma edição com o driver Siemens (usei a Ultimate); tem período experimental |

A HMI precisa do **WinCC** instalado com o TIA Portal (incluindo o Runtime Simulator). Ao criar a HMI, o TIA pode propor ativar um trial de WinCC Unified: para este painel Basic carreguei em **Skip**.

No S7-PLCSIM Advanced é preciso a licença **Advanced**: o modo Standard não permite TCP/IP nem acesso pela API.

## Como ligar tudo

A ordem importa: primeiro o PLC virtual, depois o TIA, por fim o Factory I/O.

```
TIA Portal ──carrega o programa──► PLCSIM Advanced (instância "factoryio") ◄──E/S──► Factory I/O
```

### 1. PLCSIM Advanced

1. Abrir o S7-PLCSIM Advanced.
2. Escolher o modo **TCP/IP** (adaptador *Siemens PLCSIM Virtual Ethernet Adapter*).
3. Criar e ligar uma instância **S7-1500** chamada `factoryio`, com licença Advanced.

### 2. TIA Portal

1. Extrair `tia/Project2_TIA_V21.zip` e abrir o projeto.
2. Nas propriedades do projeto, separador **Protection**, confirmar que **Support simulation during block compilation** está marcado.
3. Compilar o PLC_1.
4. **Download to device**, escolhendo a interface *Siemens PLCSIM Virtual Ethernet Adapter*. O PLC fica em `192.168.0.1`.
5. Passar o PLC a **RUN**. Para ver os sinais a verde, abrir o `FB_Esteira` e ligar **Monitoring on/off**.

### 3. Factory I/O

1. Abrir `factoryio/Esteira_Portfolio.factoryio`.
2. Abrir a consola em **View > Open Console** e indicar o nome da instância:

   ```
   drivers.siemens_s7plcsim.instance_name = 'factoryio'
   ```

   O nome tem de ser igual ao da instância no PLCSIM Advanced. Se usar outro nome, pô-lo neste comando.
3. Carregar em **F4** (drivers), escolher **Siemens S7-PLCSIM** e carregar em **Connect**. Fica um visto verde.
4. Correr a simulação e carregar em **Start** no quadro (manter o clique cerca de 1 segundo).

### 4. HMI

1. No TIA, abrir um ecrã da `HMI_1`.
2. Iniciar a simulação (**Online > Simulation > Start**, ou `Ctrl+Shift+X`). Abre a janela **RT Simulator**.
3. Carregar em **START** no ecrã. O Factory I/O tem de estar ligado e a correr, porque o Stop físico (NC) vem da cena.

A cena já traz o mapeamento das entradas e saídas. Se for preciso refazê-lo, seguir a tabela [Entradas e saídas](#entradas-e-saídas); o visor usa uma saída numérica do tipo **REAL** em `%QD30`.

Referência oficial: [Factory I/O com S7-PLCSIM Advanced](https://docs.factoryio.com/tutorials/siemens/setting-up-s7-plcsim-advanced-V4/).

## Problemas que encontrei

| Sintoma | Causa | Solução |
| --- | --- | --- |
| O tempo em operação ficava em 0 com o motor ligado | No S7-1500, ler `Q` de um temporizador IEC também o atualiza. Com `IN := Motor AND NOT T.Q`, o temporizador reiniciava antes de o `IF` ver o `Q` a TRUE | Ler o `Q` uma só vez para uma variável (`Impulso`) e usar essa variável no `IN` |
| `Unable to Start RPC server` no Factory I/O | O Smart App Control do Windows 11 bloqueou o `FastRPC.dll` do driver | Desliguei o Smart App Control. Reduz a proteção do Windows e pode não ser possível voltar a ligá-lo sem reinstalar, por isso é uma decisão a ponderar |
| `Error Code: -4, DoesNotExist` | O Factory I/O não encontra a instância (nome diferente ou sem licença Advanced) | Instância Advanced chamada `factoryio` e o comando da consola acima |
| Modos TCP/IP a cinzento no PLCSIM | Há instâncias ligadas | Desligar todas as instâncias antes de mudar o modo |
| Uma saída ou o emissor não reage ao PLC | A tag está **FORCED** no Factory I/O | **View > Dock All Tags** e carregar em **FORCED** para libertar |

## Limitações conhecidas

- A deteção de encravamento acompanha uma caixa de cada vez.
- Se a simulação for reiniciada com uma caixa em trânsito, o PLC continua à espera dela. Carregar em Reset e depois em Start.
- O Reset também zera o contador.
- Se a ligação à HMI se perder com um botão carregado, o bit desse botão pode ficar ativo. Não há verificação de comunicação.
- Os botões são simulados. Não há circuito de paragem de emergência nem funções de segurança.

## Plano

| Fase | Conteúdo | Tecnologias | Estado |
| --- | --- | --- | --- |
| 1. Controlo | Start/Stop, contador, alarme de encravamento, cena 3D | Ladder, TIA Portal, PLCSIM Advanced, Factory I/O | Feito |
| 2. Operação | Ecrã de operador com estado, contador e alarme | HMI (WinCC) | Feito |
| 3. Cálculo | Indicadores de produção e de falhas | SCL | Feito |
| 4. Dados | Recolha dos eventos do PLC e registo numa base de dados | C#, OPC UA, SQL Server | Planeado |
| 5. Análise | Relatório a partir da base de dados | SQL, Python | Planeado |
| 6. Integração | Painel remoto e ligação a robótica | MQTT, Node-RED, ROS 2 | Planeado |
