---
title: Política de Privacidade do diário de pressão arterial
lang: pt
---

# Política de Privacidade do Blood Pressure Diary & Report

*Esta é uma tradução. Se ela divergir da [versão em inglês](../privacy), prevalece a versão em inglês.*

Data de vigência: 2026-12-24

Esta política explica como o Blood Pressure Diary & Report (exibido como “Minha Pressão” na Tela de Início, o “App”), criado por Stanislau Malchanau (“nós”), trata as suas informações. Em resumo: **não coletamos, não vendemos e não compartilhamos seus dados pessoais. Suas medições ficam no seu iPhone e no app Saúde da Apple, se você o conectar. Nenhum número de pressão arterial ou de pulso é enviado a nós, ao nosso serviço de estatísticas ou a qualquer outra pessoa. O App não mede a pressão arterial, não é um dispositivo médico e não dá orientação médica.**

## 1. Dados que o App armazena

O App armazena no seu aparelho:

- suas medições: os números da sistólica e da diastólica, o pulso, a data, a hora e o fuso horário, o braço, a posição, se o medidor indicou pulso irregular e de onde veio a medição (digitada, lida na tela do medidor ou obtida do app Saúde, com o nome do app que a gravou lá);
- o que você acrescenta a uma sessão: manhã, dia ou noite, antes ou depois de um remédio, uma nota;
- seus planos de medição (por exemplo, 7 dias, manhã e noite) e em que ponto deles você está;
- o que você informa em Ajustes: quando você acorda e vai dormir, o braço e a posição habituais, a meta que o médico indicou, os nomes dos seus remédios, os lembretes, a escala de referência, o tamanho do texto, o som e a vibração, o bloqueio com Face ID;
- seu nome, somente se você o digitar para o cabeçalho do relatório;
- suas respostas às perguntas da primeira abertura do App.

As medições apagadas esperam 30 dias em “Apagados” para que você possa recuperá-las.

Muitas leis tratam esses registros como dados de saúde. Eles nunca saem do seu aparelho, exceto para os lugares escolhidos por você: o app Saúde (seção 2) e um arquivo que você envia (seção 8). Não mantemos servidores que recebam suas medições, não temos acesso a elas, e o App nunca as envia a um serviço de IA on-line.

## 2. App Saúde da Apple

O uso do app Saúde é opcional; o diário funciona sem ele. Se você permitir, o App:

- grava no app Saúde a pressão arterial e o pulso de cada medição que você adiciona no App;
- lê do app Saúde a pressão arterial e o pulso, para que as medições do app do seu medidor (por exemplo, OMRON connect ou Withings) entrem no diário; o App pode ser ativado em segundo plano quando chega uma nova medição;
- lê seus passos e seu sono, somente se você pedir para compará-los com as medições na página Destaques;
- lê se o Apple Watch enviou a você uma notificação sobre possível hipertensão, para poder sugerir uma semana de medições em casa para mostrar ao médico.

O que o App lê do app Saúde fica no seu iPhone. Os dados de saúde nunca são usados para publicidade ou marketing, nunca são vendidos, nunca são enviados ao nosso serviço de estatísticas de uso (seção 6), nunca são armazenados no iCloud pelo App (seção 3) e nunca são compartilhados com ninguém. O app Saúde guarda e sincroniza os próprios dados conforme a Política de Privacidade da Apple (https://www.apple.com/legal/privacy/). Você pode mudar o que o App tem permissão para ler e gravar a qualquer momento em Ajustes do iOS > Privacidade e Segurança > Saúde > Minha Pressão, ou no app Saúde.

## 3. iCloud

Se você tiver iniciado a sessão no iCloud, o App pode sincronizar aqueles dos seus ajustes que nada dizem sobre a sua pressão arterial (como os horários de acordar e dormir, o modo dos lembretes e o braço habitual) por meio do CloudKit da Apple, no banco de dados privado da sua própria conta do iCloud, para que eles estejam também em outro iPhone. Suas medições, notas, remédios e a meta do médico nunca são armazenados no iCloud pelo App; em um iPhone novo, as medições voltam a partir do app Saúde, que as transfere entre os seus aparelhos por conta própria. Não podemos ver nem ler os seus dados do iCloud. Quando um ajuste muda, o serviço de notificações push da Apple pode ativar o App para que ele busque a mudança; essa notificação não leva nenhum dado seu. O Backup do iCloud do seu iPhone também pode incluir os dados do App, conforme os termos da Apple.

## 4. Notificações, widgets e Atividades ao Vivo

Os lembretes para medir são programados no seu iPhone, e somente se você permitir notificações. Eles não contêm números. Os widgets leem os dados do App no seu aparelho; na Tela Bloqueada, eles ocultam os números até que o iPhone seja desbloqueado.

Se você ativar a Atividade ao Vivo para as manhãs e as noites do seu plano de medição, ela aparece na Tela Bloqueada nesse horário mesmo quando o App não está aberto. Para isso, o App envia ao nosso pequeno servidor de retransmissão o token push da Apple para iniciar a Atividade ao Vivo, os horários que você escolheu e o seu fuso horário. Não são enviados pressão arterial, pulso, nome, e-mail, conta nem identificador do aparelho. Nesse horário, o servidor pede ao serviço de notificações push da Apple que inicie a Atividade ao Vivo no seu iPhone. O servidor guarda o token e os horários somente enquanto essa Atividade ao Vivo está ativada e os apaga quando você a desativa. O servidor funciona no Cloudflare Workers; como qualquer serviço de internet, a Cloudflare vê o endereço IP de uma solicitação ao entregá-la e pode manter registros técnicos por pouco tempo, para segurança e confiabilidade, conforme a própria política de privacidade (https://www.cloudflare.com/privacypolicy/); nós não armazenamos esse endereço. Se você desativar as Atividades ao Vivo do App nos Ajustes do iOS, nada é enviado.

Se você sair do App durante a pausa entre duas medições, uma contagem regressiva continua na Tela Bloqueada. Para atualizá-la e tirá-la na hora certa, o App envia ao mesmo servidor o token push dessa contagem, a frase da girafa e a hora em que ela termina; o servidor os apaga logo depois. Os números que você acabou de anotar não saem do seu iPhone. Desativar os lembretes no App desativa as duas Atividades ao Vivo.

## 5. Compras

As assinaturas são vendidas e processadas pela Apple por meio da App Store. Não recebemos seus dados de pagamento. A Apple informa ao App se a sua assinatura está ativa, qual opção você escolheu e o preço dela, se a renovação está ativada e se há uma oferta disponível para a sua Conta Apple. A Apple também informa ao nosso servidor de retransmissão quando uma assinatura é renovada, cancelada, encerrada ou reembolsada; usamos isso apenas como estatística. A seção 6 diz o que disso vai para as nossas estatísticas de uso.

## 6. Estatísticas de uso e relatórios de falhas

Para saber quais recursos ajudam e onde o App atrapalha, o App envia sinais de uso anônimos à TelemetryDeck, um serviço de estatísticas da TelemetryDeck GmbH (Augsburg, Alemanha) com servidores na União Europeia. Além do Godot, o motor de código aberto que desenha o mundo da girafa e não envia nada, o código da TelemetryDeck é o único no App que não vem da Apple nem de nós.

Um sinal indica uma ação no App: por exemplo, que uma etapa da primeira abertura foi concluída, o que incomodava você em outros apps de diário (de uma lista, como “anúncios” ou “registros sumiram”), qual plano de medição foi iniciado, se os lembretes e o app Saúde foram ativados, que uma medição foi adicionada no App (somente como: digitada ou lida na tela do medidor), que uma tela foi aberta ou um relatório compartilhado, que a tela da assinatura ou uma oferta foi exibida, uma opção foi escolhida, ou uma assinatura foi iniciada, renovada, restaurada, encerrada ou reembolsada, que o App pediu uma avaliação ou, na forma de um código de erro curto, que algo não funcionou, como a App Store não responder. O sinal vem com a data e a hora, arredondada para a hora cheia, e com detalhes técnicos gerais: as versões do App e do iOS, o modelo do aparelho, o idioma, a região e o fuso horário, e ajustes de tela e de acessibilidade, como o modo escuro ou o tamanho do texto. Quando uma assinatura é iniciada ou renovada, o sinal também leva a opção escolhida, o preço convertido em dólares americanos, a moeda e o país da sua App Store, para que possamos ver quais opções as pessoas escolhem.

Um sinal nunca contém a sua pressão arterial, o pulso, as médias, a meta do médico, os remédios, as notas, o motivo pelo qual você mantém o diário, nada que o App leia do app Saúde, nem o seu nome, endereço de e-mail, Conta Apple ou localização. A sua instalação é identificada apenas por um identificador aleatório, ao qual o App acrescenta um valor secreto (salt) e que ele transforma em hash antes do envio, de modo que os sinais não podem ser ligados a você nem acompanhados entre apps. A TelemetryDeck não armazena endereços IP e não usa cookies. Olhamos esses sinais apenas como estatística, para melhorar o App; não os vendemos, não os compartilhamos com anunciantes e não os usamos para rastrear você. O App não contém código de publicidade ou de rastreamento e não rastreia você em outros apps ou sites.

À parte disso, se você optar por compartilhar análises com desenvolvedores de apps em Ajustes do iOS > Privacidade e Segurança > Análise e Melhorias, a Apple pode nos fornecer estatísticas de uso e relatórios de falhas agregados e anônimos. Eles não identificam você.

## 7. Game Center

Se você tiver iniciado a sessão no Game Center, as conquistas por manter o diário com regularidade e por concluir planos de medição são informadas ao Game Center da Apple na sua conta do Game Center e tratadas conforme a Política de Privacidade da Apple. Uma conquista diz apenas que um marco foi atingido; nenhuma pressão arterial e nenhum pulso são enviados, e não há placares de classificação. Não recebemos a sua identidade do Game Center.

## 8. Câmera, Face ID e os arquivos que você envia

- **Câmera.** Se você optar por ler os números na tela do medidor, a imagem é processada no seu iPhone, somente na memória. Ela nunca é salva, nunca é adicionada ao app Fotos e nunca é enviada a lugar nenhum.
- **Face ID ou Touch ID.** Se você bloquear o diário, o próprio iOS verifica quem é você e diz ao App apenas sim ou não. O App nunca recebe os dados do seu rosto ou da sua impressão digital.
- **O relatório.** O PDF para o médico e a tabela CSV são criados no seu aparelho e vão somente para onde você os enviar pelo menu Compartilhar. Eles contêm as medições, os horários, as marcações, as notas, os remédios e a meta do período que você escolher, e o seu nome, se você o digitou; por isso, compartilhe-os apenas com pessoas de confiança.

## 9. Informações de saúde

O App é um diário para os números do seu próprio medidor de pressão e um relatório para o seu médico. **O iPhone não mede a pressão arterial, e o App também não.** O App não põe nas suas medições rótulos como “alta” ou “estágio 1”. As médias são simples aritmética. A página sobre como os médicos leem os números medidos em casa mostra escalas de referência publicadas (Associação Americana do Coração, Sociedade Europeia de Cardiologia, Sociedade Japonesa de Hipertensão), e a página Destaques descreve o que se vê nos seus registros ao lado de pesquisas publicadas; as duas são informação geral, não um julgamento sobre você. O App não é um dispositivo médico, não diagnostica, não trata e não previne nenhuma condição e não dá orientação médica. Converse sempre com um médico sobre a sua pressão arterial e os seus remédios.

## 10. O que o App não faz

O App não lê a sua localização, os seus contatos, a sua fototeca nem o microfone, e não tem conta, login, publicidade, chat nem feed público.

## 11. Crianças

O App não é dirigido a crianças menores de 13 anos e não coleta conscientemente informações pessoais de ninguém, inclusive de crianças menores de 13 anos (ou da idade equivalente no seu país). Tudo o que uma pessoa digita fica no aparelho dela e no app Saúde dela.

## 12. Conservação e exclusão dos dados

Os dados ficam enquanto você os mantiver. Você pode apagar uma medição no App a qualquer momento; ela espera 30 dias em “Apagados” e depois desaparece do App. Uma medição que o App gravou no app Saúde é apagada lá no mesmo momento (e gravada de novo se você a recuperar); uma medição de outro app pode ser ocultada no diário e apagada no app Saúde. Você pode apagar tudo o que o App guarda apagando o App, e os ajustes dele no iCloud em Ajustes do iOS > [seu nome] > iCloud > Armazenamento > Minha Pressão. Como não temos nenhuma cópia, não resta nada para apagarmos. Os sinais de uso são anônimos e não podem ser associados a você, e o nosso servidor de retransmissão não guarda os horários da Atividade ao Vivo depois que você a desativa; assim, não há registro pessoal de nenhum dos dois para consultar ou apagar.

## 13. Seus direitos

Dependendo de onde você vive (por exemplo, conforme o GDPR na União Europeia, o UK GDPR, a CCPA/CPRA na Califórnia, a lei My Health My Data do estado de Washington, a APPI no Japão, a PIPA na Coreia ou a LGPD no Brasil), você pode ter o direito de acessar, corrigir, apagar ou transferir seus dados pessoais e de se opor ao tratamento deles ou restringi-lo. Como não guardamos os seus dados, você pode exercer esses direitos diretamente no seu aparelho, no app Saúde e no iCloud, como descrito acima; o arquivo CSV e a exportação do próprio app Saúde entregam as suas medições. Você também pode nos escrever com qualquer pedido ou dúvida e apresentar uma reclamação à autoridade de proteção de dados da sua região.

Não vendemos nem compartilhamos informações pessoais, conforme a definição da CCPA/CPRA, e não vendemos dados de saúde de consumidores.

## 14. Mudanças

Se esta política mudar, atualizaremos a data de vigência acima e, no caso de mudanças relevantes, avisaremos você no App.

## 15. Contato

Stanislau Malchanau, Belarus
E-mail: 7tam.official@gmail.com
