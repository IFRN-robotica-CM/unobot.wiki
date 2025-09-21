# Acionar motores #

Esta funcionalidade da biblioteca robo_hardware é implementada pela função:

`void acionarMotores(float MotorEsq, float MotorDir)`

Com a função acima é possível acionar até dois motores DC. A velocidade de rotação é determinada através das variáveis MotorEsq e MotorDir. Essas variáveis aceitam valores reais que podem variar de -100.0 até 100.0 . Por exemplo, se enviarmos para a função os valores: 60 para o MotorEsq e 0 para o motor MotorDir, significa que o motor esquerdo será acionado a 60% de sua velocidade máxima e que o motor direito ficará parado.

Na tabela abaixo está mais alguns exemplos de como o motor se comportará para cada valor enviado a função acionarMotores.

| MotorEsq      | MotorDir      | Comportamento dos motores |
| ------------- | ------------- | ------------- |
| 50            | 0             | Motor direito parado e motor esquerdo movendo-se com 50% da velocidade máxima |
| -50           | 0             | Motor direito parado e motor esquerdo movendo-se com 50% da velocidade máxima em sentido contrário
| 0             | 30             | Motor esquerdo parado e motor direito movendo-se com 30% da velocidade máxima
| 0             | -30            | Motor direito parado e motor esquerdo movendo-se com 30% da velocidade máxima em sentido contrário

## Conexão dos motores ao Arduino ## 

De forma geral, motores consomem mais corrente do que as portas digitais de um arduino podem fornecer, por causa disso, ao ligar um motor diretamente nas portas digitais do arduino pode ser que motor não consiga ser acionado. Para contornar esse problema nos podemos ligar o arduino com um circuito amplificador de corrente como uma ponte h e só depois realizar a ligação com os motores. 
No laboratório de robótica do IFRN campus Ceará-Mirim, atualmente, nos utilizamos um tipo de ponte H: [L298](http://blog.vidadesilicio.com.br/arduino/modulo-ponte-h-l298n-arduino/). 
Para mais informações sobre o funcionamento da ponte H L298 consultar: [link](http://blog.filipeflop.com/motores-e-servos/motor-dc-arduino-ponte-h-l298n.html) ou o [video](https://youtu.be/D13JOucGajI)

Na figura abaixo é possível observar como deve ser feita a ligação dos motores com o Arduino utilizando uma ponte H L298.

![teste](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/Ponte-H-l298-1024x766_2.png)

Já a seguinte figura, ilustra a ligação dos motores com o Arduino utilizando a ponte H HG768. 

![PonteH](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/PonteH.png)

Além das conexões presentes na figura, ainda é necessário que o GND (terra) a alimentação externa seja conectada ao GND do genuíno, pois todos os circuitos devem ter a mesma referência de tensão.

## Exemplo de utilização ## 

```c++
#include <robo_hardware.h>
#include <Servo.h>

void setup(){
  robo.configurar(false);
}

void loop(){
  robo.acionarMotores(50,50);
}
```

Nas duas primeiras linhas do código são adicionadas duas bibliotecas ```robo_hardware.h``` e ```Servo.h``` estas duas bibliotecas são utilizadas pelo objeto ```robo```. Nas linhas seguintes, dentro da função setup, está o comando ```robo.configurar(false)``` que é utilizado para realizar as configurações iniciais do objeto ```robo```. Dentro da função loop está a chamada da função ```robo.acionarMotores(50,50)``` que almeja ligar ambos os motores com 50% da capacidade.

Segue no [link](https://github.com/lennedy/robo_hardware/blob/master/examples/LigarMotor/LigarMotor.ino) está outro exemplo de utilização da função acionarMotores:
[Ligar Motores](https://github.com/lennedy/robo_hardware/blob/master/examples/LigarMotor/LigarMotor.ino)
