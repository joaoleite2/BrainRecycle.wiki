O Sensor o selecionado foi o Acelerômetro.
O sensor do acelerômetro detecta movimentações realizadas pelo dispositivo, e utilizamos ele em nossa aplicação para que quando o usuário chacoalhar o dispositivo, a imagem em exibição mudaria.

<br>

![Captura de tela 2023-11-24 154326](https://github.com/joaoleite2/BrainRecycle/assets/127262745/d801a8ee-bd71-4e99-93fc-09f4cc38e2a8)

## Variáveis
- sensorManager: É a variável de Gerenciamento de Sensores.
- sensor: É a variável que vai receber o sensor que estamos utilizando.
- evento: Essa é a variável de `SensorEventListener`, que detecta quando um evento de sensor acontece.
- lampadaApagada: Recebe a `ImageView`(IMAGEM) da Lampada Apagada.
-lampadaLigada: Recebe a `ImageView`(IMAGEM) da Lampada Ligada.

![Captura de tela 2023-11-24 161018](https://github.com/joaoleite2/BrainRecycle/assets/127262745/860ac788-dc97-4031-b52b-1c4809c59a91)

## Como funciona

- No começo do código, temos uma condicional, que realiza a seguinte ação:
Caso o sensor solicitado não exista no dispositivo, finalize

![Captura de tela 2023-11-24 161216](https://github.com/joaoleite2/BrainRecycle/assets/127262745/77f2b341-cf96-4419-8d71-9c8d3cdbb5e7)

<br>

- Logo após, criamos um novo detector de eventos de sensor:<br>
![Captura de tela 2023-11-24 161411](https://github.com/joaoleite2/BrainRecycle/assets/127262745/80461514-ae43-404d-a8fc-c0b7139d6182)

<br>

- Que então temos a função `onSensorChanged`, que detecta se houve mudanças através da variável `mov(Integer ou Int)`:
![Captura de tela 2023-11-24 162151](https://github.com/joaoleite2/BrainRecycle/assets/127262745/2303c72c-fed5-49a7-a60d-eff7aa0379e6)

<br>

Se o valor na varíavel for menor que 4, ela vai somar um valor a variável toda vez que houver variações na posição do dispositivo através do parâmetro 0 em `sensor.Event[0]`, o parâmetro 0 é o eixo X.

<br>

- Caso o valor da varável for exatamente 2, ele ira sumir com a imagem da lâmpada apagada, e ira fazer com que a imagem da lâmpada ligada apareça:
![Captura de tela 2023-11-24 162905](https://github.com/joaoleite2/BrainRecycle/assets/127262745/9d34f60b-fb2a-4a40-b04e-f3fa52ed07d6)

- Essa função recebe a alteração feita no sensor:<br>
![Captura de tela 2023-11-24 163515](https://github.com/joaoleite2/BrainRecycle/assets/127262745/c9196f42-6161-4348-8b17-ca846f08193f)

- E por ultimo, registra-se o evento com um delay normal:<br>
![Captura de tela 2023-11-24 163615](https://github.com/joaoleite2/BrainRecycle/assets/127262745/7866cd8a-72b1-4992-b1dd-41ea2a107462)

## Vídeo do Sensor em execução:

https://github.com/joaoleite2/BrainRecycle/assets/127262745/ca145721-da9d-4771-bacb-87860830efa6

