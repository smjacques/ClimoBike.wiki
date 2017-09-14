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
Como foi escolhido um cilindro em acrílico, a estrutura permite a passagem das luzes de alguns dos módulos utilizados, servindo também como um acessório de sinalização para ciclistas.

| ![Estrutura Final](https://github.com/smjacques/climobike/blob/master/figuras/eletr%C3%B4nica/climobike.gif) |
|:---:|
| Luzes! |

## Medições das variáveis
O sistema utiliza vários sensores que fazem as medições diretas e, em alguns casos, são também base de cálculos para alguns índices.

#### Sensor de Poeira (PPD42 ou DSM501A) [<sup>1</sup>](http://www.sciencedirect.com/science/article/pii/S0269749115000160)
Sensor capaz de detectar com alta sensibilidade partículas acima de 1 µm e fornecendo a densidade de partículas a partir da contagem da mesma.
Esse sensor foi utilizado na climobike considerando particulados menores (entre 3-10 µm) e particulado menores (1-2 µm).

#### Sensor de Monóxido de Carbono (MQ-7)[<sup>2</sup>](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-7.pdf)
Sensor com alta sensibilidade de detecção de CO que realiza as medições pelo método de ciclos de alta e baixa temperaturas.
A alta temperatura remove os demais gases presentes e as medições são feitas em altas temperaturas.
Baixas temperaturas: aquecimento a 1,5V
Altas temperaturas: aquecimento a 5V

Os dados serão obtidos apenas dos sinais analógicos que informarão o nível de CO.

Obs.: O teste desse sensor nas primeiras versões do sistema é fundamental, pois o manual destaca que
* vibrações podem causar alteração nas medições.
* as medições demandam cerca de 90 segundos para serem realizadas.


#### Sensor de Temperatura e Umidade do Ar (DHT22 ou AM2303) [<sup>3</sup>](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf)
Sensor de baixo consumo de energia e tamanho reduzido que é capaz de realizar medições estáveis e calibradas de temperatura e umidade do ar, além de gerar dados de temperatura relativa e umidade relativa do ar.
A umidade é avaliada por um capacitor de polímero e a temperatura por um termômetro digital (DS18B20).


## Armazenamento dos Dados

Uma vez que o GPS receba as informações dos satélites, um arquivo CSV é criado e os dados do monitoramento começam a ser registrados.
Nessa versão inicial, os dados armazenados precisam ser compartilhados pelo usuário nas plataformas listadas em 

## Referências
<sup>1</sup> Gao, Meiling [A distributed network of low-cost continuous reading sensors to measure spatiotemporal variations of PM2.5 in Xi'an, China](http://www.sciencedirect.com/science/article/pii/S0269749115000160). Environmental Pollution. v. 199, p. 56-65, Abril 2015. 

<sup>2</sup> Dados Técnicos do Sensor MQ-7 - [Technical Data MQ-7 Gas Sensor](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-7.pdf). Acessado em 14/09/2017.

<sup>3</sup> Sparkfun. [Digital-output relative humidity & temperature sensor/module](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf). Acessado em 14/09/2017.

## Links Externos
Austin, Elena; Novosselov,Igor; Seto, Edmund; Yost, Michael G. [Laboratory Evaluation of the Shinyei PPD42NS Low-Cost Particulate Matter Sensor](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0137789). PLoS ONE 10(9), Setembro 2015.

Public Lab - [Evaluating low-cost optical dust sensors](https://publiclab.org/notes/mathew/05-05-2015/evaluating-low-cost-optical-dust-sensors), Março 2015

Katole, K.R.; Bagade, V.; Bangade, B.; Soni, A.; Kamde, H. [Hazardous Gas Detection 
using Arduino](http://www.ijste.org/articles/IJSTEV2I10132.pdf). International Journal of Science and Engineering. v.2, n. 10, p. 534-538, Abril 2016. 

Ambeth K. V. D. [Human security from death defying gases using an intelligent sensor system](http://www.sciencedirect.com/science/article/pii/S221418041630006X). Sensing and Bio-Sensing Research. v.7, Março 2016. 

Baker, M.E. [Open source data logger for low-cost environmental monitoring](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4030251/). Biodiversity Data Journal.v.2, 2014.

Vatsal, S.; Bhavin, M. [Using Raspberry Pi To Sense Temprature and Relative Humidity](https://www.irjet.net/archives/V4/i2/IRJET-V4I276.pdf). International Research Journal of Engineering and Technology. v.4, n. 2, Fevereiro 2017.

Lopez, J.C.B.; Villaruz, H.M. [Low-cost weather monitoring system with online logging and data visualization](https://www.researchgate.net/profile/Harreez_Villaruz/publication/304297354_Low-cost_weather_monitoring_system_with_online_logging_and_data_visualization/links/5846384008ae61f75dd7d346/Low-cost-weather-monitoring-system-with-online-logging-and-data-visualization.pdf). 8th IEEE International Conference Humanoid, Nanotechnology, Information Technology  Communication and Control, Environment and Management (HNICEM). Dezembro 2015. 

