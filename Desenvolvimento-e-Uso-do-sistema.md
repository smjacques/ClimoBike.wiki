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

Com a redução da estrutura eletrônica foi possível pensar em diferentes formas possíveis pata a estrutura externa. A partir dessa maior flexibilidade, foi escolhida a forma cilíndrica que possui grande adaptabilidade em diferentes modelos de bicicletas

## Medições das variáveis


## Armazenamento dos dados

Uma vez que o GPS receba as informações dos satélites, um arquivo CSV é criado e os dados do monitoramento começam a ser registrados.
Nessa versão inicial, os dados armazenados precisam ser compartilhados pelo usuário nas plataformas listadas em 