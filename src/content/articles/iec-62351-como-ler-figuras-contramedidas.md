Qual contramedida ajuda a atender qual necessidade de segurança? Essa é a pergunta que orienta a seção 5.3.6 da **IEC TS 62351-1:2007**. A especificação descreve as contramedidas como um conjunto de tecnologias e políticas interligadas. Aplicá-las indiscriminadamente a todos os sistemas pode prejudicar o desempenho e dificultar a operação. A seleção começa pela necessidade de proteção de cada sistema e pelas condições em que ele precisa operar.

As Figuras 3 a 7 apresentam exemplos informativos de como ameaças, tecnologias, serviços e práticas de gestão se relacionam. As setas ajudam a ler essa relação. Um mecanismo dá suporte a outro, e uma mesma contramedida pode contribuir para mais de um objetivo de segurança.

## Figura 3 — Confidencialidade

![Figura 3 — Confidencialidade. IEC TS 62351-1:2007 (rótulos em inglês)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-3.png)

A Figura 3 parte da ameaça de acesso não autorizado à informação. Ela mostra como a identificação dos usuários, a autenticação e o controle de acesso por papéis ajudam a restringir quem pode consultar dados. Também apresenta mecanismos como TLS e VPN, que podem proteger a informação em trânsito quando configurados para esse fim.

Em uma subestação, isso significa olhar tanto para quem pode abrir arquivos de engenharia quanto para como esses arquivos são transferidos. Se a proteção do canal depende de certificados, sua continuidade também depende de processos de emissão, renovação e revogação. Essa relação entre tecnologia e gestão aparece na base da figura.

## Figura 4 — Integridade

![Figura 4 — Integridade. IEC TS 62351-1:2007 (rótulos em inglês)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-4.png)

A Figura 4 reúne controles que ajudam a preservar a integridade da informação. Permissões restringem quem pode alterar dados ou configurações. Mecanismos criptográficos permitem verificar se o conteúdo recebido foi modificado. A auditoria ajuda a reconstruir o que ocorreu quando uma alteração é identificada.

Em um sistema de controle elétrico, a pergunta pode ser se a configuração carregada em um equipamento corresponde à versão aprovada. A figura também inclui o CRC, que ajuda a detectar erros acidentais. Quando a ameaça é a adulteração deliberada, a proteção exige um mecanismo apropriado de integridade autenticada, como um código de autenticação de mensagem ou uma assinatura digital, conforme a aplicação.

## Figura 5 — Disponibilidade

![Figura 5 — Disponibilidade. IEC TS 62351-1:2007 (rótulos em inglês)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-5.png)

A Figura 5 trata da negação de serviço e do impedimento de acesso autorizado. Ela relaciona medidas preventivas, como limitação de tráfego e controle de acesso, a capacidades de monitoramento, resposta a incidentes, backup e recuperação. A disponibilidade depende tanto do comportamento do sistema durante uma interrupção quanto da capacidade de restabelecer suas funções.

Se um firewall for inserido em um caminho de comunicação essencial, o efeito da medida precisa ser avaliado em operação normal e em condições de falha. Da mesma forma, o valor de um backup para a disponibilidade só pode ser avaliado quando se sabe quais funções ele permite restaurar e em quanto tempo.

## Figura 6 — Não repúdio

![Figura 6 — Não repúdio. IEC TS 62351-1:2007 (rótulos em inglês)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-6.png)

A Figura 6 aborda a capacidade de produzir evidências sobre uma ação que alguém possa negar ou alegar ter executado. Ela associa identidade, autenticação, registros de auditoria e assinaturas digitais. A qualidade da evidência depende de como esses mecanismos são combinados e administrados.

Após uma alteração em um IED de proteção, por exemplo, pode ser necessário demonstrar qual identidade executou a mudança, em que momento e qual versão foi aplicada. Uma conta compartilhada limita a atribuição a uma pessoa. Identidades individuais, registros protegidos e horários consistentes fortalecem a evidência. Quando há assinatura digital, a associação entre a chave e seu titular também precisa ser verificável.

## Figura 7 — A visão do conjunto

![Figura 7 — A visão do conjunto. IEC TS 62351-1:2007 (rótulos em inglês)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-7.png)

A Figura 7 coloca os quatro objetivos lado a lado e mostra a gestão de segurança na base da arquitetura. Avaliação de riscos, testes, monitoramento, controle de mudanças, gestão de certificados e resposta a incidentes sustentam os controles técnicos ao longo do tempo.

A presença da auditoria em várias figuras ilustra essa interdependência. O mesmo registro pode ajudar a investigar uma alteração indevida, reconstruir uma interrupção e atribuir uma ação a uma identidade. Esse benefício depende das informações que o registro contém, de sua preservação e da capacidade de recuperá-lo quando necessário.

## Da leitura das figuras à decisão de engenharia

Para aplicar a seção 5.3.6, comece pela função do sistema e pela ameaça que precisa ser tratada. Em seguida, identifique as contramedidas que contribuem para aquele objetivo e examine suas dependências. Um controle pode exigir gestão de identidades, renovação de certificados, capacidade de recuperação ou mudanças nos procedimentos da equipe. Essas condições fazem parte da decisão de arquitetura.

Uma escolha bem fundamentada deve ser capaz de responder a três perguntas. **Que necessidade esta contramedida atende? De quais tecnologias e processos ela depende? Como verificaremos que funciona nas condições reais de operação?** As respostas mostram quais controles fazem sentido para o sistema e o que será necessário para mantê-los eficazes ao longo da vida útil.

*Referência — IEC TS 62351-1:2007, seção 5.3.6, “Security countermeasures”, e Figuras 3 a 7. [Publicação no catálogo da IEC](https://webstore.iec.ch/en/publication/6903).*
