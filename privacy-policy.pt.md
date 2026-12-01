# EAST — Política de Privacidade

_Última atualização: 1 de dezembro de 2026_

Esta política explica como são tratados os dados pessoais quando utiliza a
aplicação EAST (Android, iOS, macOS, Windows, Linux) e os serviços associados.
Aplica-se a todos os utilizadores do EAST: **Aventureiros** (jogadores) e
**Esfinges** (criadores adultos verificados que publicam enigmas).

Procurámos ser breves e concretos. Se algo não estiver claro, escreva-nos para
**privacy@barracudapps.com**.

## 1. Quem é responsável pelos seus dados

O responsável pelo tratamento é:

**Barracud'Apps SRL**
Place de l'Université 16/404, 1348 Louvain-la-Neuve, Bélgica
Número de empresa / IVA: BE0713756187
Contacto de privacidade: privacy@barracudapps.com — Suporte: support@barracudapps.com

A Barracud'Apps SRL não designou um Encarregado da Proteção de Dados, uma vez
que não está obrigada a fazê-lo; o contacto de privacidade acima trata de
todos os pedidos.

## 2. Que dados recolhemos

| Categoria | Dados | Origem | Quem |
|---|---|---|---|
| Conta | Endereço de e-mail, palavra-passe (guardada apenas sob a forma de hash pelo Firebase Authentication), identificador técnico, nome de utilizador, avatar opcional, idioma, país, confirmação de idade (e, abaixo da idade de consentimento digital, confirmação do consentimento parental) | O utilizador | Todos |
| Conta de convidado | Apenas um identificador técnico, se jogar sem criar conta | Gerado | Convidados |
| Jogo | Enigmas iniciados e resolvidos, etapa atual, número e hora das tentativas, pistas desbloqueadas, forma de acesso (gratuito, anúncio, passe, compra), vitórias, enigmas favoritos, avaliações que dá, o seu código de convite e os amigos que se registaram com ele | Gerado pela sua utilização | Aventureiros |
| Respostas | As respostas de texto e os códigos que submete. A aplicação envia apenas uma impressão digital (hash) de cada resposta, que a nossa base de dados compara com as impressões digitais guardadas das respostas esperadas; a resposta que escreveu não é guardada | O utilizador | Aventureiros |
| **Localização precisa** | A posição GPS do seu dispositivo, **apenas enquanto joga uma etapa geolocalizada**, para verificar se chegou à zona-alvo | O seu dispositivo, com a sua autorização | Aventureiros que jogam enigmas no terreno |
| Conteúdos | Enigmas, etapas, imagens, descrições de recompensas, zonas no mapa, mensagens ao suporte, denúncias de conteúdos | O utilizador | Sobretudo Esfinges |
| Documentos de identidade | Fotografias de um documento de identificação (frente e, se necessário, verso) e uma selfie. **Apagadas logo que um administrador tome uma decisão** (ver secção 2.2) | O utilizador | Pessoas que se candidatam a ser Esfinge |
| Resultado da verificação de identidade | Estado (pendente, verificado, recusado, menor de idade), país e, se o indicar, região, data de nascimento, datas do pedido e da análise, administrador responsável pela análise, nota da análise | O utilizador, gerado | Pessoas que se candidatam a ser Esfinge |
| Pagamentos e fiscalidade | Nome do titular e IBAN da sua conta bancária, se foram verificados, saldo e ganhos, pedidos de pagamento e transferências efetuadas; e, se as regras europeias DAC7 se aplicarem, os dados que temos de comunicar (nome, morada, data de nascimento, número de identificação fiscal, identificador da conta bancária, receitas e comissões por trimestre), que lhe pedimos | O utilizador, gerado | Esfinges que recebem pagamentos |
| Compras | Produto comprado, preço, moeda, país da sua conta da loja, data, referência da transação na loja e o recibo ou token de compra emitido pela loja, estado de verificação e de reembolso. Os dados do cartão são tratados pela Apple ou pela Google e nunca chegam até nós. | Lojas, o seu dispositivo | Compradores (Android, iOS, macOS) |
| Registo de receitas | Lançamentos contabilísticos de cada evento de receita (taxa de publicação, visualização de anúncio, passe, pacote de pistas, pagamento, reembolso), calculados uma vez por mês e associados a um enigma e a identificadores de utilizador | Gerado | Todos os que geram receita |
| Publicidade | Identificador de publicidade (se o dispositivo e as suas escolhas o permitirem), endereço IP, informações do dispositivo e da aplicação, interações com anúncios, as suas escolhas de consentimento | Google AdMob | Utilizadores Android e iOS que veem anúncios |
| Dados técnicos e de segurança | Endereço IP, modelo do dispositivo e sistema operativo, versão da aplicação, registos técnicos conservados pelo nosso fornecedor de alojamento | O seu dispositivo, Google | Todos |

**Não** vendemos os seus dados pessoais, não construímos um histórico das suas
deslocações e, à data desta atualização, não utilizamos ferramentas de análise
de terceiros na aplicação. Se isso mudar, esta política será atualizada
primeiro.

### 2.1 Localização em pormenor

* O EAST pede a autorização de localização **"durante a utilização da
  aplicação"** apenas. Nunca pede localização em segundo plano.
* A sua posição só é lida enquanto uma etapa geolocalizada está aberta no ecrã,
  e só é enviada para os nossos servidores quando pede para validar essa
  etapa. A nossa base de dados compara-a com o alvo oculto e responde
  "alcançado" ou "ainda não".
* A sua posição não é guardada no seu perfil nem no seu progresso. Apenas a
  posição da sua tentativa de validação **mais recente** para um enigma é
  conservada, num registo técnico de tentativa utilizado para verificar a
  etapa e limitar o número de tentativas; é substituída pela sua tentativa
  seguinte. O resultado (etapa validada, hora da tentativa) é conservado com
  o seu progresso.
* Pode recusar ou retirar a autorização a qualquer momento nas definições do
  dispositivo. Continuará a poder jogar enigmas online e etapas de texto.
* As zonas dos enigmas mostradas no mapa são áreas desfocadas escolhidas pela
  Esfinge, e não a posição de outros jogadores.

### 2.2 Verificação de identidade das Esfinges

Para proteger os jogadores, só adultos podem publicar enigmas e receber
dinheiro. Quando escolhe *Tornar-me Esfinge*, a aplicação pede-lhe o seu país
(e, opcionalmente, a sua região), a sua data de nascimento, fotografias de um
documento de identificação (frente e, se necessário, verso) e uma selfie.

* As fotografias são carregadas no nosso armazenamento de ficheiros (Google
  Cloud Storage, na Europa). **Apenas os administradores do EAST as podem
  abrir**: o acesso é restringido por regras de segurança e nenhum outro
  utilizador as pode ver.
* Um administrador verifica **manualmente** que o documento corresponde à
  selfie e aos dados que introduziu, e que atingiu a maioridade no seu país.
  Não é utilizado nenhum reconhecimento facial automatizado.
* **As fotografias são apagadas logo que a decisão é tomada** (verificado,
  recusado ou menor de idade). Conservamos apenas o resultado: estado, país (e
  região), data de nascimento e data da análise, para podermos demonstrar que
  o papel de Esfinge e eventuais pagamentos foram atribuídos a um adulto
  verificado.
* Os documentos de identidade não são "categorias especiais" de dados na
  aceção do RGPD, mas tratamo-los como dados sensíveis: nunca são
  partilhados, nunca são utilizados para outros fins e são cifrados em
  trânsito e em repouso.
* Se o seu pedido for recusado, ser-lhe-á indicado o motivo e poderá enviar um
  novo pedido ou contestar a decisão escrevendo para support@barracudapps.com.

### 2.3 Recompensas

Quando ganha um enigma, o seu nome de utilizador pode ser apresentado como
vencedor. Para a entrega da recompensa, pomo-lo em contacto com a Esfinge que
organizou o enigma e partilhamos com ela apenas o necessário para a entrega e
que aceite fornecer (por exemplo, um nome e um endereço postal ou de e-mail).
A Esfinge utiliza então esses dados como responsável pelo tratamento
independente, exclusivamente para entregar a recompensa.

## 3. Para que usamos os seus dados e com que fundamento jurídico

| Finalidade | Dados | Fundamento jurídico (RGPD) |
|---|---|---|
| Criar e gerir a sua conta, permitir-lhe jogar, guardar o progresso, verificar respostas, revelar pistas | Conta, jogo, respostas | Execução do contrato (art. 6.º, n.º 1, al. b)) |
| Verificar uma etapa geolocalizada | Localização precisa | Execução do contrato (art. 6.º, n.º 1, al. b)), com a autorização do dispositivo que concede; pode recusá-la a qualquer momento |
| Verificar a identidade de uma Esfinge e que é maior de idade | Documentos de identidade, resultado da verificação de identidade | Diligências pré-contratuais a seu pedido antes da celebração do contrato de Esfinge e execução desse contrato (art. 6.º, n.º 1, al. b)); obrigação legal de impedir que menores publiquem conteúdos pagos e recebam dinheiro e de prevenir fraudes (art. 6.º, n.º 1, al. c)) |
| Publicar e moderar enigmas, tratar denúncias | Conteúdos, conta | Execução do contrato; interesse legítimo numa plataforma segura; obrigações legais ao abrigo do Regulamento dos Serviços Digitais da UE (art. 6.º, n.º 1, al. b), f), c)) |
| Vender passes, pacotes de pistas, subscrições e taxas de publicação | Compras | Execução do contrato (art. 6.º, n.º 1, al. b)) |
| Calcular e pagar a quota da Esfinge por transferência bancária, depois de verificar que a conta bancária pertence à Esfinge verificada | Registo, pagamentos, resultado da verificação de identidade | Execução do contrato (art. 6.º, n.º 1, al. b)); obrigação legal de prevenir fraudes (art. 6.º, n.º 1, al. c)) |
| Manter a contabilidade, comunicar às autoridades fiscais (DAC7) | Registo, compras, pagamentos e dados fiscais | Obrigação legal (art. 6.º, n.º 1, al. c)) |
| Mostrar anúncios recompensados | Publicidade, dados técnicos | Execução do contrato para o anúncio que escolhe ver; **consentimento** para anúncios personalizados e para guardar ou ler informações no seu dispositivo, quando exigido (art. 6.º, n.º 1, al. a), regras ePrivacy) |
| Verificar as compras com base nos relatórios do Google Play e da App Store antes de creditar qualquer quota a uma Esfinge | Compras, registo | Interesse legítimo na prevenção de fraudes (art. 6.º, n.º 1, al. f)) |
| Proteger o serviço, prevenir batota e abusos (regras de segurança, limites de tentativas) | Dados técnicos, jogo | Interesse legítimo (art. 6.º, n.º 1, al. f)) |
| Entregar uma recompensa ao vencedor | Dados de contacto que fornece | Execução do contrato (art. 6.º, n.º 1, al. b)) |
| Responder aos seus pedidos | Mensagens ao suporte | Interesse legítimo; obrigação legal para os pedidos relativos à proteção de dados |
| Defender os nossos direitos num litígio | Dados pertinentes | Interesse legítimo (art. 6.º, n.º 1, al. f)) |

Quando nos baseamos no interesse legítimo, pode opor-se (ver secção 7).

## 4. Publicidade e consentimento

O EAST mostra **anúncios recompensados apenas quando escolhe** ver um (para
desbloquear gratuitamente um enigma ou uma pista). Os anúncios são fornecidos
pelo Google AdMob (apenas Android e iOS; não há anúncios nas versões para
computador).

* No Espaço Económico Europeu, no Reino Unido e na Suíça, o EAST utiliza a
  **User Messaging Platform (UMP)** da Google, uma ferramenta de consentimento
  registada no IAB Transparency & Consent Framework, antes de carregar
  qualquer anúncio. Pode aceitar, recusar ou escolher por finalidade e por
  fornecedor, e mudar de ideias a qualquer momento em **Definições →
  Privacidade → Escolhas de publicidade**.
* Se recusar, a Google pode ainda mostrar **anúncios não personalizados**, que
  utilizam dados limitados (por exemplo, a localização aproximada deduzida do
  endereço IP, o contexto da aplicação) e podem ainda exigir armazenamento
  local para limitar a frequência e prevenir fraudes, conforme descrito pela
  Google.
* No iOS, o EAST não pede a autorização App Tracking Transparency, salvo se for
  necessária; sem ela, o identificador de publicidade não é partilhado.
* Os utilizadores que declararam ter idade inferior à idade de consentimento
  digital do seu país recebem apenas anúncios não personalizados, e os seus
  pedidos de anúncios são assinalados em conformidade.

Utilização de dados pela Google: [Como a Google utiliza as informações de
sites ou aplicações que utilizam os seus serviços](https://policies.google.com/technologies/partner-sites).

## 5. Quem recebe os seus dados

Recorremos aos seguintes prestadores de serviços. Os subcontratantes atuam
apenas segundo as nossas instruções, ao abrigo de um acordo de tratamento de
dados.

| Destinatário | Papel | Para quê | Localização e garantia de transferência |
|---|---|---|---|
| Google Ireland Ltd / Google LLC — Firebase (Authentication, Cloud Firestore, Cloud Storage) | Subcontratante | Alojamento, base de dados, autenticação, armazenamento de ficheiros (incluindo as fotografias dos documentos de identidade até à análise) | Base de dados na região **europe-west1 (Bélgica)**, ficheiros no Cloud Storage na **Europa (europe-west)**. Possível acesso a partir dos EUA: Quadro de Privacidade de Dados UE–EUA (a Google LLC está certificada) e Cláusulas Contratuais-Tipo |
| Google — AdMob | Responsável pelo tratamento independente para os anúncios personalizados, nos termos da Google; subcontratante para algumas operações | Anúncios recompensados, gestão do consentimento (UMP) | UE e EUA: Quadro de Privacidade de Dados e Cláusulas Contratuais-Tipo |
| Apple Distribution International Ltd, Google Commerce Ltd | Responsáveis pelo tratamento independentes | Compras integradas e subscrições, como vendedores registados | As respetivas políticas de privacidade |
| O nosso banco — [banco a confirmar] | Responsável pelo tratamento independente para as suas próprias obrigações bancárias | Execução dos pagamentos às Esfinges por transferência SEPA (recebe o nome do titular da conta, o IBAN, o montante e a referência) | UE (SEPA) |
| Fornecedor de mosaicos de mapa (configurado na aplicação) | Subcontratante / destinatário de dados técnicos | Apresentação do mapa (recebe o seu endereço IP e a zona do mapa pedida) | Indicado no ecrã "Acerca" da aplicação; a mencionar aqui antes do lançamento |
| A Esfinge que organizou um enigma que ganhou | Responsável pelo tratamento independente | Entrega da sua recompensa | Normalmente na UE; a Esfinge tem de cumprir o RGPD |
| Autoridade tributária belga (SPF Finances / FOD Financiën) e outras autoridades competentes | Responsáveis pelo tratamento independentes | Comunicação DAC7, pedidos legais | Bélgica / UE |
| O nosso contabilista e os nossos consultores jurídicos | Sujeitos a sigilo profissional | Contabilidade, conformidade legal | Bélgica |

Se recorrermos a novos subcontratantes (por exemplo, um prestador de serviços
de pagamento), esta política será atualizada previamente.

Informações públicas: o seu nome de utilizador, avatar e número de enigmas
resolvidos, os enigmas que publica como Esfinge e o seu nome como vencedor de
um enigma são visíveis para os outros utilizadores.

## 6. Durante quanto tempo conservamos os dados

| Dados | Conservação |
|---|---|
| Conta, perfil, jogo | Enquanto a sua conta existir. Apagados no prazo de 30 dias após a eliminação da conta |
| Contas de convidado inativas | Apagadas após 12 meses sem utilização |
| Localização precisa | Apenas a posição da sua tentativa mais recente por enigma, substituída a cada nova tentativa |
| Resultado da verificação de identidade (estado, país, região, data de nascimento, data da análise) | Enquanto a sua conta de Esfinge existir e, depois, 5 anos após o fim da relação, para justificar que os pagamentos foram feitos a um adulto verificado (prática de prevenção do branqueamento de capitais) — _a validar com um advogado_ |
| Documentos de identidade (fotografias do documento, selfie) | Apagados logo que um administrador tome a decisão sobre o seu pedido |
| Dados bancários (nome do titular da conta, IBAN) | Enquanto for Esfinge; as transferências efetuadas permanecem nos registos contabilísticos abaixo |
| Registo de receitas, faturas, registos de compras e de pagamentos | **10 anos** após o fim do exercício contabilístico (lei contabilística belga). Em caso de eliminação da conta, os lançamentos são conservados, mas anonimizados quando a lei o permite |
| Dados DAC7 | Durante o período exigido pelas regras DAC7 (entre 5 e 10 anos) |
| Enigmas publicados | Enquanto estiverem publicados e até 12 meses após o seu fim, sendo depois anonimizados; o nome dos vencedores pode continuar no histórico público de um enigma, salvo se nos pedir para o retirar |
| Mensagens ao suporte e denúncias | 3 anos após o último contacto |
| Dados de contacto do vencedor para um prémio (partilhados com a Esfinge do enigma) | Até 12 meses depois de o prémio ser marcado como recebido ou enviado |
| Registos do servidor e de segurança | 30 dias (até 1 ano em caso de incidente de segurança) |
| Escolhas de consentimento publicitário | Guardadas no seu dispositivo até as alterar ou reinstalar a aplicação |

## 7. Os seus direitos

Nos termos do RGPD, tem direito a:

* **aceder** aos seus dados e receber uma cópia;
* **retificar** dados inexatos (a maioria pode ser editada na aplicação);
* **apagar** os seus dados ("direito a ser esquecido");
* **limitar** o tratamento;
* **portabilidade** dos dados (receber os dados que forneceu num formato
  legível por máquina);
* **opor-se** ao tratamento baseado no interesse legítimo;
* **retirar o consentimento** a qualquer momento, sem afetar o tratamento
  efetuado anteriormente;
* não ficar sujeito a uma decisão tomada exclusivamente com base em tratamento
  automatizado (não tomamos decisões desse tipo: os pedidos para ser Esfinge
  são analisados por uma pessoa, ver secção 2.2).

Envie o seu pedido para **privacy@barracudapps.com** a partir do endereço de
e-mail associado à sua conta. Respondemos no prazo de um mês (prorrogável por
dois meses para pedidos complexos). Podemos pedir-lhe informações para
confirmar a sua identidade.

### Eliminar a sua conta

Pode eliminar a sua conta a qualquer momento:

* **na aplicação**: *Perfil → Definições → Eliminar a minha conta*; ou
* **por e-mail**: escreva para privacy@barracudapps.com a partir do endereço
  de e-mail da sua conta, com o assunto "Eliminar a minha conta".

A eliminação apaga o seu perfil, o seu progresso, os seus rascunhos e os seus
dados de início de sessão. Conservamos, anonimizados sempre que possível, os
registos contabilísticos e fiscais que a lei nos obriga a manter (secção 6).
Se for uma Esfinge com saldo positivo, pagamos primeiro qualquer montante
disponível acima do mínimo ou perguntamos-lhe como prefere proceder; os
enigmas ativos são terminados e os respetivos jogadores informados.

### Reclamações

Pode apresentar uma reclamação junto da autoridade belga de proteção de dados:

**Autorité de protection des données / Gegevensbeschermingsautoriteit (APD/GBA)**
Rue de la Presse 35 / Drukpersstraat 35, 1000 Bruxelas, Bélgica
contact@apd-gba.be — www.dataprotectionauthority.be

ou junto da autoridade do país da UE onde vive ou trabalha (em Portugal, a
Comissão Nacional de Proteção de Dados — CNPD). Agradecemos que nos dê
primeiro a oportunidade de responder às suas preocupações.

## 8. Crianças

* Os Aventureiros devem ter **pelo menos 13 anos**.
* Se tiver idade inferior à idade de consentimento digital do seu país,
  precisa do consentimento de um dos pais ou do representante legal para criar
  uma conta. Essa idade é, por exemplo, de 13 anos na Bélgica e em Portugal,
  14 em Itália e Espanha, 15 em França e 16 na Alemanha, nos Países Baixos, no
  Luxemburgo e na Irlanda. A aplicação pede a sua idade no registo e, quando
  necessário, a confirmação do consentimento parental.
* Os utilizadores abaixo dessa idade recebem apenas anúncios não
  personalizados.
* **As Esfinges têm de ser maiores de idade** segundo a lei do seu país
  (verificado pela nossa equipa a partir de um documento de identificação).
  Os menores nunca podem publicar enigmas
  nem receber pagamentos.
* Se considerar que uma criança com menos de 13 anos nos forneceu dados
  pessoais, contacte-nos e apagá-los-emos.

## 9. Segurança

Os dados são cifrados em trânsito (TLS) e em repouso pelo nosso fornecedor de
alojamento. As respostas esperadas são guardadas apenas sob a forma de
impressões digitais (hashes) e, tal como as localizações-alvo, nunca podem ser
lidas pelos jogadores. As regras de segurança da base de dados e do
armazenamento de ficheiros determinam quem pode ler cada dado: as fotografias
dos documentos de identidade só podem ser abertas pelos administradores do
EAST e são apagadas após a análise; os dados bancários só podem ser lidos pelo
respetivo titular e pelos administradores do EAST. O acesso aos dados de
produção é limitado às pessoas que dele necessitam e protegido por
autenticação forte. Em caso de violação de dados
suscetível de o expor a um risco, notificaremos a autoridade e, quando
exigido, a si.

## 10. Alterações

Podemos atualizar esta política, por exemplo quando acrescentarmos uma
funcionalidade. Mostraremos a nova versão na aplicação e, em caso de
alterações significativas, informá-lo-emos antes de entrarem em vigor. A data
no topo indica sempre a versão mais recente.

## 11. Contacto

Barracud'Apps SRL — Place de l'Université 16/404, 1348 Louvain-la-Neuve, Bélgica
privacy@barracudapps.com
