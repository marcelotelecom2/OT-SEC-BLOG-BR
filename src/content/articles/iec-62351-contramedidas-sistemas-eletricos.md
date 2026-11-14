Imagine que o cliente exige que os equipamentos de uma subestação gerem registros de eventos de segurança. Os switches e firewalls já oferecem essa capacidade. O projeto também precisa de um servidor dedicado de syslog? A resposta depende de uma segunda pergunta: existe um requisito de coleta centralizada, retenção ou análise desses eventos? Se existir, a engenharia precisa verificar se a infraestrutura do cliente consegue atender à demanda ou se há uma lacuna a cobrir.

Essa decisão ilustra o ponto de partida da seção 5.3.6 da **IEC TS 62351-1:2007**. A especificação apresenta as contramedidas como um conjunto interligado de tecnologias e políticas. Aplicar indiscriminadamente todas as medidas pode tornar o sistema lento ou difícil de operar. A primeira decisão de engenharia é identificar quais controles ajudam a atender cada necessidade de segurança. As Figuras 3 a 7 mostram essas relações de forma informativa.

## Figura 3 — Confidencialidade

![Figura 3 da IEC TS 62351-1:2007 — contramedidas de confidencialidade (rótulos em inglês).](/images/articles/iec-62351-contramedidas-figura-3.png)

**Como limitar o acesso a informações sensíveis?** A figura reúne dois grupos de medidas. Identidades, senhas, certificados e controle de acesso baseado em papéis (RBAC) ajudam a definir quem pode consultar a informação. Mecanismos como TLS e VPN podem proteger os dados durante a comunicação. A figura também mostra que a proteção depende de atividades contínuas, como emitir, renovar e revogar certificados e administrar chaves.

Em uma estação de engenharia, por exemplo, o perfil de operação pode ter acesso à supervisão, enquanto a equipe de manutenção autorizada pode consultar arquivos de configuração. Se esses arquivos precisarem trafegar entre redes, o canal protegido cobre a exposição durante o trânsito. Já as permissões da estação determinam quem pode abrir ou exportar os arquivos. São duas decisões de projeto para a mesma informação.

## Figura 4 — Integridade

![Figura 4 da IEC TS 62351-1:2007 — contramedidas de integridade (rótulos em inglês).](/images/articles/iec-62351-contramedidas-figura-4.png)

**Como garantir que comandos, dados e configurações permaneçam íntegros?** A figura associa controle de acesso, proteção criptográfica, assinaturas digitais e auditoria a diferentes partes do problema. Restringir quem pode alterar um parâmetro reduz a possibilidade de mudança indevida. Verificar criptograficamente uma configuração ajuda a identificar alterações no conteúdo. Registrar a mudança permite investigá-la depois.

Em um sistema FACTS, uma aplicação prática é controlar a alteração de parâmetros do controlador e verificar se a configuração carregada corresponde à versão aprovada. A figura também inclui o **CRC**, útil para detectar erros acidentais. Para detectar adulteração deliberada, é preciso um mecanismo de integridade com autenticação, como um código de autenticação de mensagem (MAC) ou uma assinatura digital, conforme a aplicação. As referências criptográficas da figura refletem a edição de 2007. Projetos atuais devem seguir os requisitos e perfis aplicáveis à implantação.

## Figura 5 — Disponibilidade

![Figura 5 da IEC TS 62351-1:2007 — contramedidas de disponibilidade (rótulos em inglês).](/images/articles/iec-62351-contramedidas-figura-5.png)

**Como manter as funções essenciais operando e recuperá-las após uma interrupção?** A figura relaciona limitação de tráfego, controle de acesso, monitoramento, backup e recuperação. Também inclui a gestão do incidente durante e depois da ocorrência. Em OT, a avaliação precisa considerar o efeito do próprio controle sobre o desempenho, a confiabilidade e a segurança operacional.

Se um firewall ficar no caminho de uma comunicação crítica, o projeto precisa verificar o comportamento da comunicação durante falhas, reinicializações e, quando houver redundância, a comutação entre equipamentos. Em paralelo, um teste de restauração deve demonstrar quais funções podem ser recuperadas com os backups disponíveis e em quanto tempo. A posição do controle na arquitetura e o teste de recuperação dão significado prático à disponibilidade.

## Figura 6 — Não repúdio

![Figura 6 da IEC TS 62351-1:2007 — contramedidas de não repúdio (rótulos em inglês).](/images/articles/iec-62351-contramedidas-figura-6.png)

**Que evidências permitem atribuir uma ação a seu autor?** A figura conecta identidade, autenticação, trilhas de auditoria e assinaturas digitais. Cada elemento responde a uma parte da pergunta. Uma identidade individual indica qual conta foi usada. O registro descreve a ação e seu horário. Uma assinatura digital pode vincular o conteúdo assinado a uma chave, cuja associação ao responsável depende da gestão de identidades, certificados e chaves.

Após uma alteração em um IED de proteção, por exemplo, a investigação pode exigir a identificação de quem aprovou e de quem executou a mudança, além da versão instalada e do horário. Uma conta compartilhada pode indicar que houve uma ação de engenharia, mas limita a atribuição a uma pessoa. Contas individuais, sincronização de tempo e proteção dos registros tornam essa evidência mais confiável.

## Figura 7 — Como os controles se sustentam ao longo do ciclo de vida

![Figura 7 da IEC TS 62351-1:2007 — requisitos, ameaças, contramedidas e gestão da segurança (rótulos em inglês).](/images/articles/iec-62351-contramedidas-figura-7.png)

A Figura 7 reúne os quatro objetivos de segurança e mostra a gestão na base do conjunto. Ali estão a avaliação de riscos, a gestão de chaves e certificados, os testes, o controle de mudanças, a resposta a incidentes e o reporte de conformidade. Algumas medidas aparecem em várias figuras porque podem apoiar objetivos diferentes. Uma trilha de auditoria, por exemplo, pode ajudar a investigar uma alteração indevida e a atribuir a ação a uma identidade.

A leitura para um projeto de subestação é direta. Uma capacidade pode ser oferecida pelo próprio equipamento, por uma infraestrutura compartilhada ou por um componente dedicado. A escolha depende de onde o controle precisa atuar, de quem vai operá-lo e de como ele se comporta quando uma dependência falha. Um serviço de logs existente pode atender a vários sistemas se for compatível com a segregação, a retenção e a disponibilidade requeridas. Um serviço dedicado passa a fazer sentido quando existe uma lacuna demonstrável.

## Do requisito à arquitetura

Na revisão de um projeto, quatro perguntas ajudam a justificar cada contramedida:

1. **Qual capacidade é exigida e qual risco ela cobre?** Gerar eventos, centralizá-los e correlacioná-los são capacidades distintas.
2. **O que a arquitetura existente já oferece?** Verifique os recursos nativos dos equipamentos e os serviços disponíveis no ambiente do cliente.
3. **Qual lacuna permanece?** A lacuna pode exigir uma configuração, uma integração, uma mudança de processo ou um novo componente.
4. **Como o atendimento será demonstrado e mantido?** Defina a evidência de teste e quem ficará responsável pela operação, manutenção e recuperação.

Uma linha do *Bill of Materials* (BoM) pode, assim, ser rastreada até o requisito que motivou sua inclusão. E a mesma análise permite reconhecer quando o requisito já está coberto por uma configuração ou por um serviço existente. Essa rastreabilidade ajuda a manter a arquitetura proporcional ao risco e viável para quem vai operá-la.

*Referência principal — IEC TS 62351-1:2007, seção 5.3.6 e Figuras 3 a 7. [Consultar a publicação no catálogo da IEC](https://webstore.iec.ch/en/publication/6903).*
