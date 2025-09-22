# Sensor de Sonar #

Esta funcionalidade da biblioteca robo_hardware é implementada pelas funções:

Sonar:

`float lerSensorSonarLateral()`

`float lerSensorSonarFrontal()`

Com as funções acima é possível determinar qual a distância entre um obstáculo e os sensores. Cada chamada da função retorna um valor equivalente a distância, o valor retornado como pode ser visto na declaração da função é um `float`. Se um objeto estiver a distância de 30 cm o valor retornado é 30. O valor retornado por essa função é dado em cm.

Seguem outras fontes de informação onde pode-se entender como funciona e como pode ser utilizado o sonar HC-SR04

* [link](http://blog.filipeflop.com/sensores/sensor-ultrassonico-hc-sr04-ao-arduino.html)
* [link2](http://buildbot.com.br/blog/como-utilizar-o-sensor-ultrasonico-hc-sr04/)
* [link3](http://fritzenlab.com.br/2016/01/sensor-de-distancia-ultrassonico-sr04-com-arduino/)

## Conexão dos sonares com o Arduino ## 

Os sonares devem ser conectados de acordo com a figura abaixo:

![sonares](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/Circuito-HC-SR04-1-sensor.png)

## Exemplo de Utilização ##

Segue um exemplo de utilização da função:

```c++ 

#include <robo_hardware2.h>
#include <Servo.h>

void setup(){
  robo.configurar(false);
}

void loop(){
  float distancia;
  distancia = robo.lerSensorSonarFrontal();
  
  Serial.print("Distancia medida: ");
  Serial.println(distancia);
}

```
Nas duas primeiras linhas do código são adicionadas duas bibliotecas ```robo_hardware2.h``` e ```Servo.h``` estas duas bibliotecas são utilizadas pelo objeto robo. Nas linhas seguintes, dentro da função setup, está o comando ```robo.configurar(false)``` que é utilizado para realizar as configurações iniciais do objeto robo. Dentro da função loop é declada uma variável chamada distancia, na linha seguinte está a chamada da função ```lerSensorSonarFrontal()``` da classe robo. O valor de retorno que corresponde a leitura do sensor é colocado dentro da variável ```distancia```. As duas linhas seguintes são para imprimir o valor de ```distância``` lido que está na variável ```distancia```. 

Segue o [link](https://github.com/IFRN-robotica-CM/unobot/blob/unobot/examples/LerSensorDistancia/LerSensorDistancia.ino) com um exemplo de utilização do [sonar](https://github.com/IFRN-robotica-CM/unobot/blob/unobot/examples/LerSensorDistancia/LerSensorDistancia.ino).

