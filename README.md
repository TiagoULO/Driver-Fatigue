# Driver-Fatigue
Este projeto consiste num protótipo de sistema de monitorização da vigilância do condutor, desenvolvido com um microcontrolador ESP32 e o sistema operativo FreeRTOS. O seu objetivo é detetar quando o condutor não mantém contacto com o volante e fornecer avisos visuais, sonoros e físicos. O sistema inclui sensores táteis, um painel TFT, LEDs indicadores, um buzzer, um motor de vibração e um motor que representa o funcionamento do veículo.

O ESP32 está dividido em várias tarefas independentes. Cada tarefa é responsável por uma função específica, permitindo que a leitura dos sensores, o cálculo do estado, a interface gráfica e o controlo dos atuadores sejam executados simultaneamente.

A tarefa de calibração lê os sensores táteis no arranque e determina os valores correspondentes ao estado sem contacto. Durante a calibração, o condutor não deve tocar nos fios colocados no volante. A partir destas leituras iniciais, a tarefa dos sensores compara os valores atuais com os valores médios calculados. O código considera que existe toque quando uma leitura fica abaixo de 90% do respetivo valor de referência. Esta percentagem pode ser ajustada após testes físicos.

A tarefa dos sensores verifica ambos os lados do volante a cada 50 milissegundos e determina individualmente se o lado esquerdo ou direito está a ser tocado. Estas informações são colocadas numa estrutura TouchState e enviadas através da fila xQueueTouchState.

A tarefa principal recebe o estado dos sensores, conta quantos lados estão ativos e calcula o tempo em que não existe contacto com o volante. A partir desse tempo são definidos três níveis de aviso:

Nível 1: ativado após 5 segundos sem contacto.
Nível 2: ativado após 10 segundos sem contacto.
Nível 3: ativado após 15 segundos sem contacto.
Quando o condutor volta a tocar pelo menos num dos sensores, o temporizador é reiniciado e o nível de aviso regressa a zero.

O nível 1 ativa o LED de aviso principal. No nível 2, os indicadores esquerdo e direito passam a funcionar como sinais de perigo, enquanto o buzzer também é acionado. Quando o nível 3 é atingido, o sistema mantém os indicadores, o buzzer e o motor de vibração ativos durante cinco segundos. Após esse período, inicia uma sequência de aviso composta por indicação para a direita, redução progressiva da velocidade do motor e posterior paragem. Esta sequência permite distinguir um simples aviso momentâneo de uma situação prolongada sem contacto.

A comunicação entre as tarefas é realizada através de filas do FreeRTOS. A fila xQueueTouchBaseline transfere os valores calculados durante a calibração para a tarefa dos sensores. A fila xQueueTouchState envia as leituras atualizadas dos sensores para a tarefa principal. A fila xQueueDisplayState transmite os dados apresentados no ecrã, enquanto xQueueDisplayView indica qual das vistas deve ser mostrada. A fila xQueueWarningState envia o nível de aviso calculado para a tarefa que controla os atuadores.

Estas filas têm capacidade para apenas um elemento e utilizam xQueueOverwrite(). Desta forma, conservam o estado mais recente em vez de criarem uma lista de todas as leituras anteriores. É um método adequado para informações periódicas, como o estado dos sensores ou o nível de aviso.

O botão é tratado através de um semáforo binário. A rotina de interrupção apenas assinala o evento através de xSemaphoreGiveFromISR(). A tarefa do botão recebe este sinal, realiza o debounce e altera entre o ecrã de introdução e o ecrã de monitorização.

O ecrã TFT Adafruit ILI9341 é controlado exclusivamente pela tarefa do ecrã. No arranque é apresentada uma vista de introdução com informações sobre o projeto. Ao premir o botão, é mostrada a vista de monitorização, que contém o estado dos dois sensores, o número de mãos detetadas, o tempo sem contacto e o nível de aviso.

O motor é controlado através de um sinal PWM associado ao pino GPIO 12. O seu controlo é realizado por um circuito externo com um transistor NPN ou outro dispositivo de comutação adequado. O motor não pode ser ligado diretamente ao ESP32, que não consegue fornecer a corrente necessária. A alimentação do motor necessita de massa comum com o ESP32 e proteção contra a corrente inversa gerada pelo motor.

O programa atual é um protótipo de demonstração e não um sistema certificado para utilização automóvel. Os sensores táteis podem ser afetados por humidade, ruído elétrico e qualidade da instalação. O funcionamento do motor depende da fonte de alimentação, da carga mecânica e do circuito de potência. Antes da utilização final, devem ser testadas as leituras dos sensores, os tempos de aviso, o comportamento do motor e o funcionamento da ligação comum das massas.
