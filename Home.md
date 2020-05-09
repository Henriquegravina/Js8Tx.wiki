História:

Em 06 de Maio de 2020, durante uma Live sobre JS8Call promovida pelo Demilson PY2UEP, com participação do Edson PY2SDR, o Edson comentou que na API do software JS8Call ele emitia os símbolos que estaria fazendo TX. Como já havia montado um receptor com o Si4735, achei que seria bacana tentar um transmissor com um DDS, AD9850, que já tinha aqui em casa.

Implementei um programa simples em Python e um em Arduino ( C++ ). O programa em Python abre um servidor UDP, na porta 2245, que recebe os dados da API do JS8Call no formato Json. Após ele transmite cada simbolo para o Arduino via Porta Serial. O programa em Python nessa primeira versão também é responsável por controlar o tempo entre cada simbolo. O JS8 utiliza 8 símbolos, 0 ao 7, então utilizei os números 8 e 9 para controlar o PTT e o DSS. Assim antes de começar a transmitir os símbolos o programa em Python primeiro transmite um 8, acordando o DDS, e levando a nível alto um IO extra do Arduino ( para controle do PA e do Relé de chaveamento TX/RX ), em seguida manda a sequencia de 79 símbolos ( 0 a 7 ) conforme vindo do API, controlando o tempo entre cada simbolo. Ao final emite um 9 para que o Arduino desligue o DDS e coloque o pino do Arduino em LOW.

Em 07 de Maio, em uma conversa som Edson e Demilson, restaram alguma idéias de implementação para melhorar o sistem:

- Controle de tempo pelo Arduino, melhorando a precisão e diminuindo o erro cumulativo.
- Teste com Maior potencia
- Trocar o AD9850 por um Si5351

