# Biblioteca robo_hadware #

A biblioteca robo_hardware é uma biblioteca construída para facilitar o uso de uma série de sensores e motores no grupo de robótica do IFRN campus Ceará-Mirim. Esta foi desenvolvida para abstrair algumas particularidades do hardware e tornar o aprendizado dos sistemas utilizados mais rápido.

A ideia dessa wiki é apresentar a biblioteca de forma rápida e prática a todos os envolvidos no projeto. Para tanto, será apresentado como a mesma deve ser instalada, além disso, será apresentada as funcionalidades dessa biblioteca e como o hardware do robô deve ser configurado.

Esta é uma biblioteca desenvolvida para robôs com dois motores.

A biblioteca em questão foi desenvolvida em c++ para ser utilizada com as plataformas arduino uno. Foi desenvolvida para robôs com sensores e atuadores como: sensores de refletância (ou linha), sensores de cor, sensores de distância como sonares e laser, sensores de toque, motores DC e servo motores.

## Instalação da Biblioteca ##

A instalação da biblioteca na ide do Arduino poderá ser feira diretamente pela interface gráfica assim como também pela cópia de arquivos para a pasta do Arduino. Para que a instalação em ambos os casos ocorra corretamente é necessário fazer o download da biblioteca do github através do [link](https://github.com/IFRN-robotica-CM/unobot). 

**Importante: Depois de fazer o download será necessário, na versão 1.8 da IDE do arduino, que se remova o termo ```-unobot``` tanto do arquivo .zip baixado como da pasta que está dentro do .zip** .

### Instalação pela IDE ### 
Seguem alguns exemplos de como realizar a instalação da biblioteca pela IDE.
* [Site Robocore](https://www.robocore.net/tutoriais/adicionando-bibliotecas-na-ide-arduino.html)
* [Site Labgaragem](http://labdegaragem.com/profiles/blogs/tutorial-arduino-instalando-bibliotecas) 
* [video](https://www.youtube.com/watch?v=C1U4KvMbhJk)

## Funcionalidades atuais existentes na biblioteca: ##

>1. [[Acionar Motores|Acionar Motores]]
>2. [[Ler Sensores de Linha (Refletância)| Sensor Refletância]]
>3. [[Ler Sensores de Distância (Sonar) | Sensor de Distância ]]
>4. [[Ler Sensores de Cor| Sensor de Cor]]
>5. [[Ler Sensor IMU| Sensor IMU]]

 


A biblioteca foi produzida por Lennedy Campos Soares e Anderson Filipe Clemente Silva.

