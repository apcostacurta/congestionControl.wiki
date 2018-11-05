# 1. Exercício de aquecimento A: 
## a. Variação do tamanho da janela fixa editando a constante 'the_windows_size' do controller.cc. 
Foi realizada a variação do tamanho da janela iniciando com os valores 50, 20, 80. 
Analisando os resultados o melhor valor (throughput / delay) foi a o tamanho da janela 20, foram testados os valores de janela 10 e 30, após execuções percebeu-se que o valor de janela 10 ainda apresentou um melhor valor porem o valor de janela 30 ficou com um valor (throughput/delay) maior que 10, por isso foi decidido realizar mais alguns testes com valores entre 30 e 50. 
Foram testados na sequencia os valores de janela 35, 40, 15, 14, 95. Foi percebido que os tamanhos de janela 15 e 14 foram os melhores valores. Na sequencia foi testado os valores 5, 13 e 12, e então foi concluido que o tamanho de janela 13 ficou com melhor valor de (throughput/delay). 
Podem ser visualizadas a execuções no arquivo : results.tar.gz
  
## b. Gráfico 2D de taxa de transferência versus um atraso no sinal com percentil de 95 com os valores médios das variações da janela fixa. 
Foi colocado no gráfico todas as janelas testadas, porem apenas a primeira execução. A tabela com valores executados podem ser visualizada no arquivo: out-formatado.csv; o gráfico no arquivo: PREFIX_TRACE.png

## c. Qual é o melhor tamanho de janela única que você pode encontrar para maximizar a potência (taxa de transferência/atraso)?
A melhor janela com (thoughput/delay) igual ou superior a 12,54 foi o valor the_windows_size =13. Conforme mencionado no item a. 

## d. Quão repetíveis são as medições feitas com o mesmo tamanho de janela em várias execuções?
Para confirmar os valores foram executadas com os mesmos valores de the_windows_size no minimo 4 vezes. As variações foram pequenas. Podem ser visualizadas a execuções no arquivo : out.tsv

## e. Site do ranking:
http://cs344g.keithw.org/report/?costacurta-1540944921-oghaenie 

# 2. Exercício de aquecimento B 
## a. Implemente um esquema AIMD simples semelhante à fase de prevenção de congestionamento do TCP. 
Foi alterado o arquivo Controller.cc e Controller.hh esta no arquivo EXERCCIO_B-Controller.tar.gz

## b. Quão bem isso funciona? 
Com a implementação da prevenção de congestionamento o Throughput/delay dimunuiu de ~12 para ~4. Em algums momentos o RTT sobe muito e demora para baixar.

## c. Quais constantes você escolheu?
ADD_INCREASE = 1.0;
MULT_DECREASE = 0.5;
MAX_WINDOW = 140;

# 3. Exercício D

Abordagens na tentativa de maximizar a potência (compare com os resultados dos demais colegas da sala e tente melhorar).
Decisôes importantes que você teve que tomar e como você as fez. Inclua gráficos ilustrativos com os resultados.
Foram definidas as seguintes variáveis:
past_delay_ -> guarda os últimos 10 valores do delay, calculado pelo timestamp_ack - send_timestamp_aked.
window_size -> Tamanho da janela iniciam em 50, é diminuído caso o delay seja maior que 115 ou aumentado caso o avg_Delay seja menor 60






REFERENCIAS:

https://github.com/jlzhao27/congestionControl
https://github.com/gabbifish/cs244-congestion-control
https://github.com/dmetaxak/cs244pa3
https://manpages.debian.org/testing/mahimahi/mm-webrecord.1.en.html
http://mahimahi.mit.edu/mahimahi_atc.pdf
http://mahimahi.mit.edu/#contact
https://web.stanford.edu/class/cs244/pa1.html
http://wiki.foz.ifpr.edu.br/wiki/index.php/Protocolo_TCP
https://www.oficinadanet.com.br/artigo/968/controle_de_congestionamento
https://en.wikipedia.org/wiki/Additive_increase/multiplicative_decrease
