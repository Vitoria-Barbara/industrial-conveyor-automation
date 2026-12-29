# Industrial Conveyor Automation

Projeto de automação em **Ladder** para um CPU Siemens S7-1500, testado sem hardware com **S7-PLCSIM Advanced** e uma cena 3D em **Factory I/O**.

*English: a simulated conveyor controlled by an S7-1500 program (LAD): start/stop latch, part counter, 10 s jam alarm with manual reset, status lights and one-box-at-a-time feeding.*

## Objetivo

Este é um projeto **simples**, feito para integrar várias tecnologias e saberes num só sistema: uma esteira simulada, controlada por um PLC, que vai ganhando operação, registo de dados e comunicação com outros sistemas. A versão atual cobre o controlo; o resto está no plano abaixo.

*English: a simple project built to bring several technologies together around one simulated conveyor, one phase at a time.*

## Vídeo de demonstração

[![Ver o vídeo de demonstração no YouTube](images/video-thumbnail.jpg)](https://youtu.be/YsMy6LxrVdU)

▶ [Ver no YouTube](https://youtu.be/YsMy6LxrVdU) (2 min 48 s, legendas em inglês). O som do simulador foi acrescentado na edição.

## Capturas

![TIA Portal em monitorização, Factory I/O e PLCSIM Advanced](images/tia-factoryio-lado-a-lado.jpg)

![Cena no Factory I/O](images/factoryio-cena.jpg)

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
| Main [OB1] | Liga as E/S aos blocos, converte o contador para o visor e comanda as luzes e a sirene |
| FB_Esteira [FB1] + FB_Esteira_DB | Motor, caixa em trânsito, temporizador, alarme e contador |
| FC_Alimentacao [FC1] | Permissão para emitir a caixa seguinte |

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

## Decisões

- **FB com DB de instância** para o estado da esteira (memórias, temporizador, contador), para poder reutilizar o bloco.
- **FC separado** para a alimentação, que não precisa de memória.
- **Stop em NC:** um fio partido para a máquina.

## Como correr

1. Extrair `tia/Project2_TIA_V21.zip` e abrir o projeto no TIA Portal V21.
2. No S7-PLCSIM Advanced, criar uma instância chamada `factoryio`.
3. Compilar e descarregar o PLC_1.
4. Abrir `factoryio/Esteira_Portfolio.factoryio`, escolher o driver **Siemens S7-PLCSIM** e ligar.
5. Correr a simulação e carregar em Start.

## Limitações conhecidas

- A deteção de encravamento acompanha uma caixa de cada vez.
- Se a simulação for reiniciada com uma caixa em trânsito, o PLC continua à espera dela. Carregar em Reset e depois em Start.
- O Reset também zera o contador.
- Os botões são simulados. Não há circuito de paragem de emergência nem funções de segurança.

## Plano

| Fase | Conteúdo | Tecnologias | Estado |
| --- | --- | --- | --- |
| 1. Controlo | Start/Stop, contador, alarme de encravamento, cena 3D | Ladder, TIA Portal, PLCSIM Advanced, Factory I/O | Feito |
| 2. Operação | Ecrã de operador com estado, contador e alarmes | HMI (WinCC) | Planeado |
| 3. Cálculo | Indicadores de produção e de falhas | SCL | Planeado |
| 4. Dados | Recolha dos eventos do PLC e registo numa base de dados | C#, OPC UA, SQL Server | Planeado |
| 5. Análise | Relatório a partir da base de dados | SQL, Python | Planeado |
| 6. Integração | Painel remoto e ligação a robótica | MQTT, Node-RED, ROS 2 | Planeado |
