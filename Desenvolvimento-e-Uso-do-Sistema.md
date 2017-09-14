## Criando a Estrutura e Definindo os Sensores
### Primeiros Passos
Os principais desafios da Climobike foi definir uma estrutura adaptável ao maior número de modelos de bicicletas que utilizamos e definir quais sensores seriam utilizados dentro dessa estrutura.
No projeto original (ainda apenas no papel) o sistema contaria com uma placa Arduino Uno e sensor de UV. Logo na primeira semana de desenvolvimento essas duas escolhas foram repensadas.
Como o sistema é móvel e em grandes cidades boa parte das vias pode estar sombreada por prédios, o uso de sensor de UV traria grande complicação na análise de dados e possivelmente seria descartado com o tempo. Por isso foi retirado.
A placa Uno foi substituída pelo modelo Pro Mini. Dessa forma foi possível a redução no tamanho da estrutura interna e a utilização em uma placa de circuito impressa.

### Definição da Estrutura do Sistema
| ![esquema inicial](https://raw.githubusercontent.com/smjacques/climobike/master/figuras/mec%C3%A2nica/esquema/climobike.png) | ![Reformulação](https://raw.githubusercontent.com/smjacques/climobike/master/figuras/mec%C3%A2nica/pictures/estrut_1.jpg)| ![Estrutura Final](https://raw.githubusercontent.com/smjacques/climobike/master/figuras/mec%C3%A2nica/pictures/rbb_climobike2.jpg)|
|:---:|:---:|:---:|
| Esquema Inicial | Ideias de Reestruturação | Estrutura Final |

Com a redução da estrutura eletrônica foi possível pensar em diferentes formas possíveis pata a estrutura externa. A partir dessa maior flexibilidade, foi escolhida a forma cilíndrica que é bastante flexível para se adaptar a diferentes modelos de bicicletas.
Além do apelo visual, a estrutura permite a passagem das luzes de alguns dos módulos utilizados, servindo como um dispositivo de sinalização para a bicicleta.

![Estrutura Final](https://github.com/smjacques/climobike/blob/master/figuras/eletr%C3%B4nica/climobike.gif)

## Medições das variáveis
O sistema utiliza vários sensores que fazem as medições diretas e, em alguns casos, são também base de cálculos para alguns índices.

Sensor de Poeira (PPD42 ou ???)
Sensor de Monóxido de Carbono (MQ-7)
Sensor de Temperatura e Umidade do Ar (DHT22)

As medidas de particulado em suspensão (poeira) são realizadas 

Os dados de monóxido de carbono 

Os dados de temperatura e umidade 

## Armazenamento dos dados

Uma vez que o GPS receba as informações dos satélites, um arquivo CSV é criado e os dados do monitoramento começam a ser registrados.
Nessa versão inicial, os dados armazenados precisam ser compartilhados pelo usuário nas plataformas listadas em 