# Desenvolvimento de um sistema de monitoramento de uma estação meteorológica utilizando a comunicação LoRa

## Introdução
<p style="text-align: justify;">
 &emsp;Nos últimos anos, a Internet das Coisas (IoT) tem promovido mudanças significativas na maneira como interagimos com o ambiente ao nosso redor. Essa tecnologia possibilita a conexão de dispositivos em redes inteligentes, facilitando o monitoramento e o controle em tempo real de uma variedade de aplicações. Essa transformação digital tem se manifestado em diversas áreas, como na agricultura de precisão, nas cidades inteligentes e no monitoramento ambiental, onde a coleta e análise de dados em tempo real são essenciais para decisões informadas.
</p>
<p style="text-align: justify;">
 &emsp;Dentro desse contexto, destaca-se a tecnologia **LoRaWAN (Long Range Wide Area Network)**, um protocolo de comunicação que permite a transmissão de dados a longas distâncias com baixo consumo de energia. O LoRaWAN opera em bandas de frequência não licenciadas, o que reduz os custos operacionais e amplia sua acessibilidade para uma gama variada de aplicações. Essa característica é particularmente benéfica em áreas rurais e remotas, onde outras tecnologias, como Wi-Fi ou LTE, podem apresentar limitações na cobertura (Centenaro et al., 2016).
</p>

## Revisão da literatura
<p style="text-align: justify;">
&emsp;A tecnologia LoRaWAN tem se destacado em diversas aplicações de monitoramento ambiental e urbano, oferecendo soluções inovadoras e eficazes. Na agricultura, o LoRaWAN é utilizado para monitorar parâmetros críticos como umidade do solo e temperatura, o que contribui para a otimização do uso de recursos hídricos e a melhoria da produtividade (Adelantado et al., 2017). Em ambientes urbanos, a tecnologia tem sido aplicada em projetos de cidades inteligentes, incluindo a gestão de tráfego, monitoramento de resíduos e controle da iluminação pública, promovendo maior eficiência e sustentabilidade (Wang et al., 2019). Além disso, o LoRaWAN é valioso em monitoramento ambiental, onde coleta dados meteorológicos e de qualidade do ar, fornecendo informações essenciais para a previsão climática e a gestão de desastres naturais (Augustin et al., 2016).

</p>
<p style="text-align: justify;">
&emsp;Comparado a outras tecnologias de comunicação sem fio, como Zigbee, Wi-Fi e NB-IoT, o LoRaWAN oferece vantagens distintas. O Zigbee é eficiente para redes de curta distância com baixo consumo de energia, mas seu alcance limitado restringe sua aplicação (Perkins et al., 2016). O Wi-Fi, embora amplamente utilizado, consome mais energia e possui um alcance reduzido, o que o torna menos adequado para dispositivos IoT que necessitam operar por longos períodos sem substituição de baterias (Li et al., 2018). O NB-IoT é uma alternativa robusta para aplicações urbanas, mas pode ser mais caro e complexo para implementar (Raza et al., 2017). Em contraste, o LoRaWAN combina baixo consumo de energia, longo alcance e custos operacionais reduzidos, posicionando-se como uma solução ideal para uma ampla gama de aplicações IoT, especialmente em contextos onde a comunicação de longa distância é essencial.
</p>
<p style="text-align: justify;">
&emsp;Os estudos realizados por Osvaldo da Silva Neto (2022) e Thiago Werner (2018) exploram a aplicação da tecnologia LoRaWAN em diferentes contextos de monitoramento ambiental. Silva Neto (2022) analisa um sistema de monitoramento microclimático voltado para o agronegócio, detalhando a implementação do LoRaWAN para cobertura de grandes áreas rurais com um único gateway. O estudo enfatiza a estrutura em camadas do sistema, que abrange desde a configuração dos gateways e end devices até a integração com plataformas de análise de dados, como AWS. A escolha do LoRaWAN é justificada pela sua capacidade de oferecer cobertura de longo alcance, essencial para a monitorização eficaz de áreas rurais extensas (SILVA NETO, 2022).

</p>
<p style="text-align: justify;">
&emsp;Por outro lado, Werner (2018) investiga o uso do LoRaWAN para monitoramento ambiental em ambientes urbanos. A pesquisa utilizou uma PCD equipada com diversos sensores e um transmissor LoRa, alimentado por energia solar. O sistema de comunicação empregou o protocolo MQTT e a análise dos dados foi realizada através do Node-RED. Embora os resultados tenham sido satisfatórios, o estudo revelou desafios relacionados ao consumo energético dos nodos, especialmente no que diz respeito ao carregamento da bateria do endpoint durante a noite. Apesar dessas dificuldades, a análise da intensidade do sinal indicou uma cobertura eficiente de até 400 metros em áreas urbanas, fornecendo uma base sólida para futuras investigações sobre a eficiência da tecnologia LoRaWAN em ambientes urbanos (WERNER, 2018).
</p>

## Materiais e Métodos

### Materiais

Abaixo estão listados os materiais utilizados no projeto, assim como seus valores.

| Item | Descrição | Unidade | Valor Unitário | Quantidade | Total |
| ---- | ------------- | --- | ------------- | ------------- | ------------- |
|  01  | ITG200 Khomp | 1 | R$ 1.077,54 | 1 | R$ 1.077,54 |
|  02  | ITT 100 Khomp | 1 | R$ 267,61  | 1 | R$ 267,61 |
|  03  | Estação Metereológica Khomp | 1 | R$ 567,52 | 1 | R$ 567,52 |

   ![Figura 1 - Configuração do End Device](https://github.com/rafhamarcelino/PI3_LoRa_Rafhael/blob/main/Estacao.png)  
   (Fonte: Autor)

### Métodos

A metodologia para o desenvolvimento e implementação da estação meteorológica com tecnologia LoRaWAN foi estruturada em várias etapas, abrangendo desde a configuração inicial até a análise dos dados finais. A seguir, detalha-se cada etapa do processo:

1. **Configuração Inicial**
   
   1.1. **Configuração do Gateway ITG 200**  
   A primeira etapa envolveu a configuração do gateway ITG 200. Este gateway foi registrado na The Things Network (TTN), que serve como a infraestrutura de rede para comunicação LoRaWAN. A configuração inicial incluiu:
   - **Registro do Gateway:** O gateway foi cadastrado no TTN com as credenciais apropriadas, garantindo que ele pudesse se conectar à rede e receber dados dos dispositivos de campo.
   - **Ajustes de Parâmetros:** Foram configurados os parâmetros de rede e comunicação, como a frequência, para otimizar a conectividade e o alcance do gateway.
   Figura 2 - Configuração do Gateway ITG 200
   ![Figura 1 - Configuração do Gateway ITG 200](https://github.com/rafhamarcelino/PI3_LoRa_Rafhael/blob/main/TTN.png)  
   (Fonte: Autor)

   1.2. **Configuração do End Device**  
   Após a configuração do gateway, o End Device foi registrado e configurado no TTN. Esta etapa incluiu:
   - **Registro do Dispositivo:** O End Device foi registrado na mesma rede LoRaWAN, com atenção especial ao DevEUI (Identificador Único do Dispositivo), garantindo que ele pudesse se comunicar efetivamente com o gateway.
   - **Configuração de Parâmetros:** Foram ajustados os parâmetros de comunicação do End Device, incluindo a frequência e a potência, para assegurar a compatibilidade com o gateway.

   ![Figura 2 - Configuração do End Device](https://github.com/rafhamarcelino/PI3_LoRa_Rafhael/blob/main/End_Device.png)  
   (Fonte: Autor)

2. **Configuração da Estação Meteorológica**
   
   2.1. **Integração com o TTN**  
   Com o gateway e o End Device configurados, a próxima etapa foi a integração da estação meteorológica com o TTN. Essa fase incluiu:
   - **Configuração dos Sensores:** A estação meteorológica, equipada com sensores, foi configurada para enviar dados através da rede LoRaWAN.
   - **Mapeamento de Dados:** Os dados coletados pelos sensores foram mapeados para assegurar que fossem transmitidos corretamente para o TTN, com as unidades e formatos apropriados.


3. **Desenvolvimento de Código**
   
   3.1. **Codificação das Informações**  
   Foi desenvolvido um código específico para processar e codificar as informações provenientes da estação meteorológica. Essa etapa envolveu:
   - **Desenvolvimento do Código de Processamento:** O código foi elaborado para interpretar os dados dos sensores e formatá-los para transmissão via LoRaWAN. Foram implementadas rotinas para tratar a codificação de diferentes tipos de dados e gerenciar a integridade dos dados transmitidos.
   - **Testes e Validação:** O código foi testado para assegurar que a codificação e a transmissão dos dados estavam corretas e confiáveis.

   ![Figura 3 - Desenvolvimento de Código](https://github.com/rafhamarcelino/PI3_LoRa_Rafhael/blob/main/Codigo.png) 
   (Fonte: Autor)


4. **Integração com TagoIO**
   
   4.1. **Integração TTN com TagoIO**  
   A integração entre o TTN e o TagoIO foi realizada para permitir a visualização e análise dos dados. As etapas desta fase incluíram:
   - **Configuração de Conexão:** Foi estabelecida a conexão entre o TTN e o TagoIO, permitindo que os dados coletados pela estação meteorológica fossem enviados para a plataforma de análise.
   - **Desenvolvimento do Dashboard:** Um dashboard foi criado no TagoIO para visualizar os dados em tempo real. O dashboard foi configurado para exibir gráficos e tabelas com as medições de temperatura, umidade, pressão atmosférica e radiação solar.

   ![Figura 5 - Integração TTN com TagoIO](https://github.com/rafhamarcelino/PI3_LoRa_Rafhael/blob/main/Integra%C3%A7%C3%A3o_TagoIO.png)  
   (Fonte: Autor)

   4.2. **Configuração da Interface do TagoIO**  
   - **Personalização da Interface:** A interface do TagoIO foi configurada para atender às necessidades específicas do projeto. Isso incluiu a personalização dos widgets do dashboard para melhor representar os dados coletados e facilitar a interpretação.
   - **Testes de Usabilidade:** A interface foi testada para garantir que fosse intuitiva e eficiente na apresentação dos dados, permitindo fácil acesso e análise das informações.


5. **Análise e Validação dos Resultados**
   
   5.1. **Análise dos Dados**  
   Após a configuração e integração, os dados coletados foram analisados para verificar a precisão e a confiabilidade das medições.

## Resultados
<p style="text-align: justify;">
&emsp;Os resultados gerais da implementação do protótipo mostraram que a comunicação entre o gateway e os dispositivos foi realizada com sucesso, garantindo uma integração eficiente com o TTN e o TagoIO. No entanto, foi identificado que os dados provenientes da estação meteorológica apresentavam discrepâncias significativas, especialmente nos valores de temperatura e umidade, quando comparados com as condições reais do local. Além disso, os sensores responsáveis pela medição da radiação solar e luminosidade não estavam funcionando corretamente, impossibilitando a obtenção desses dados.
<p>

   ![Figura 5 - Dashboard](https://github.com/rafhamarcelino/PI3_LoRa_Rafhael/blob/main/Dashboard2.png)  
   (Fonte: Autor)

## Conclusão
<p style="text-align: justify;">
&emsp;O projeto conseguiu estabelecer comunicação entre os componentes do sistema e integrar com várias plataformas, garantindo que os dados fossem enviados corretamente. No entanto, foram identificados problemas com a precisão dos dados de temperatura e umidade, e falhas nos sensores de radiação solar e luminosidade. Esses problemas apontam para a necessidade de uma revisão e ajuste mais detalhado dos sensores para assegurar a precisão das medições.
<p>

## Sugestões para trabalhos futuros


1. **Desempenho em Diferentes Ambientes**  
   Avaliar a eficácia do LoRaWAN em diversas condições ambientais para determinar variações na cobertura e na qualidade do sinal.

2. **Impacto de Interferências**  
   Investigar como diferentes fontes de interferência afetam o desempenho da comunicação LoRaWAN e desenvolver estratégias para mitigar esses efeitos.

3. **Otimização de Códigos para Filtragem de Dados**  
   Desenvolver e testar métodos para otimizar o processamento e a filtragem de dados transmitidos pelos sensores, focando na eliminação de dados incorretos ou corrompidos para melhorar a precisão das informações coletadas.

## Referências

ADELANADO, Francisco J.; DÍAZ, Juan; MONTES, Jorge; LÓPEZ, Fernando; MARTÍNEZ, David; JIMENEZ, Pedro; AGUADO, Antonio. *Low Power Wide Area Networks: The LoRaWAN™ Protocol*. Journal of Communications and Networks, v. 19, n. 6, p. 605-620, 2017.

AUGUSTIN, Jean-Louis; IOVANIS, Yiannis; SÁNCHEZ, Pedro; VITELLI, Andrea. *The IoT and Smart Cities: Emerging Technologies and Applications*. Sensors, v. 16, n. 12, p. 2145, 2016.

LI, Wei; LIU, Bo; LI, Qi; WANG, Jianqiang. *Energy-Efficient Wi-Fi for the Internet of Things*. IEEE Communications Magazine, v. 56, n. 10, p. 58-64, 2018.

PERKINS, Charles; PARK, Su-Yong; KIM, Jae-Hong. *Zigbee Technology for IoT Applications*. IEEE Internet of Things Journal, v. 3, n. 5, p. 754-765, 2016.

RAZA, Usman; WALLER, Steven; WANG, Zhiwei. *NB-IoT for Industrial IoT*. IEEE Transactions on Industrial Informatics, v. 13, n. 3, p. 1227-1235, 2017.

SILVA NETO, Osvaldo da. *Sistema de Monitoramento Microclimático Para o Setor do Agronegócio Utilizando Tecnologia LoRaWAN*. Instituto Federal de Santa Catarina, São José - SC, 2022.

WANG, Li; LU, Zhongjie; DING, Shibin; HE, Cheng; YANG, Jian. *Smart City Applications Based on LoRaWAN*. IEEE Access, v. 7, p. 143927-143936, 2019.

WERNER, Thiago. *Uso da tecnologia LoRaWAN para o monitoramento de dados ambientais*. Instituto Federal de Santa Catarina, São José - SC, 09 de julho de 2018.


