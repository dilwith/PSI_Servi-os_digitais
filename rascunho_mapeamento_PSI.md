# Rascunho de Mapeamento Normativo — PSI Conecta Serviços Digitais

Versão aprofundada: para cada tarefa, agora há **pelo menos dois controles da ISO/IEC 27002:2022 + uma função do NIST CSF 2.0** (exigência explícita da Tarefa G), com o **nome oficial do controle**, o dispositivo legal pertinente e um gancho de redação já em tom técnico-normativo. Use isso como espinha dorsal de cada seção — depois é desenvolver o parágrafo em cima da justificativa.

---

## Tarefa A — Declaração de Política e Objetivos

| Norma/Dispositivo | Controle/Artigo (nome oficial) | Por que se aplica ao cenário | Gancho de redação |
|---|---|---|---|
| ISO/IEC 27001:2022 | Seção 5.2 — Política (requisitos de estabelecimento, comunicação e disponibilização da política pela alta direção) | É a base normativa que exige formalização e aprovação pela direção — exatamente a lacuna apontada no diagnóstico ("a empresa não possui PSI documentada") | "A Diretoria da Conecta Serviços Digitais Ltda. estabelece, aprova e compromete-se a manter a presente Política..." |
| ISO/IEC 27002:2022 | Controle 5.1 — Políticas de segurança da informação | Reforça 27001 §5.2 no nível operacional: exige que a política seja revisada e comunicada a todas as partes interessadas | Estrutura de aprovação, divulgação e revisão da PSI |
| NIST CSF 2.0 | Função GOVERN (GV) — em especial a categoria "Organizational Context" | É a função do CSF 2.0 dedicada a estabelecer estratégia, expectativas e política de cibersegurança — alinha a declaração de objetivos a um framework de governança reconhecido | "A função GOVERN do NIST CSF 2.0 orienta o estabelecimento dos objetivos estratégicos de segurança alinhados ao contexto de negócio da Conecta" |
| LGPD | Art. 6º (princípios, em especial finalidade, segurança e prevenção) e art. 50 (boas práticas e governança) | Fundamenta a declaração de alinhamento legal — art. 50 inclusive prevê explicitamente a adoção de políticas de segurança | "Em conformidade com os princípios do art. 6º e com as boas práticas de governança previstas no art. 50 da Lei nº 13.709/2018..." |

**Reforço de profundidade:** ao redigir o escopo, cite explicitamente os ativos do cenário (ClinicOS, dados de prontuário eletrônico, infraestrutura AWS, servidores on-premise, dispositivos móveis corporativos, VPN) — isso demonstra que a política foi "desenhada sob medida" e não copiada de modelo genérico.

---

## Tarefa B — Papéis e Responsabilidades

| Norma/Dispositivo | Controle/Artigo (nome oficial) | Por que se aplica | Gancho de redação |
|---|---|---|---|
| ISO/IEC 27002:2022 | Controle 5.2 — Papéis e responsabilidades pela segurança da informação | Controle citado diretamente no enunciado; fundamenta a criação formal do CSI | "Compete ao Comitê de Segurança da Informação (CSI), composto por representantes da Diretoria, da Infraestrutura e TI e do Encarregado de Dados..." |
| ISO/IEC 27002:2022 | Controle 6.2 — Termos e condições de contratação | Determina que responsabilidades de segurança constem formalmente nos contratos/termos de trabalho — relevante diante dos 95 colaboradores e do regime remoto | "As responsabilidades pela segurança da informação integram os termos e condições de contratação de todos os colaboradores, inclusive os que atuam em regime remoto" |
| ISO/IEC 27002:2022 | Controle 6.6 — Acordos de confidencialidade ou não divulgação (apoio) | Reforça B ao tratar de cláusulas específicas para quem acessa dados sensíveis de pacientes — soma um terceiro controle, dando mais robustez à seção | Cláusulas de confidencialidade específicas para profissionais com acesso a prontuários eletrônicos |
| NIST CSF 2.0 | Função GOVERN (GV) — categoria "Roles, Responsibilities and Authorities" | Categoria do CSF 2.0 dedicada exatamente à definição e comunicação de papéis — espelha estruturalmente a Tarefa B | "Em consonância com a categoria 'Roles, Responsibilities, and Authorities' da função GOVERN do NIST CSF 2.0..." |
| LGPD | Art. 41, *caput* e §§1º a 3º | Base legal expressa para a designação do Encarregado (DPO), suas atribuições (receber reclamações, orientar funcionários, interagir com a ANPD) e a possibilidade de divulgação de sua identidade | "Nos termos do art. 41 da Lei nº 13.709/2018, a Conecta designa Encarregado pelo Tratamento de Dados Pessoais (DPO), ao qual compete..." |

---

## Tarefa C — Diretrizes de Controle de Acesso

| Norma/Dispositivo | Controle/Artigo (nome oficial) | Por que se aplica | Gancho de redação |
|---|---|---|---|
| ISO/IEC 27002:2022 | Controle 5.3 — Segregação de funções | Evita que uma única pessoa concentre poderes incompatíveis (ex.: desenvolvimento + produção do ClinicOS) — risco real numa equipe de 32 desenvolvedores | "É vedada a concentração, em um mesmo colaborador, de atribuições de desenvolvimento e de administração de ambientes de produção..." |
| ISO/IEC 27002:2022 | Controle 8.2 — Direitos de acesso privilegiado | Trata especificamente da concessão, revisão e restrição de acessos privilegiados — central para times de TI/Infraestrutura | "Os direitos de acesso privilegiado aos servidores em nuvem AWS e aos sistemas on-premise são concedidos mediante aprovação formal e revisados trimestralmente" |
| ISO/IEC 27002:2022 | Controle 8.5 — Autenticação segura | Fundamenta a exigência de senhas robustas e MFA, citada no enunciado | "O acesso a sistemas corporativos exige autenticação multifator (MFA), especialmente para acessos remotos e a dados de pacientes" |
| ISO/IEC 27002:2022 | Controles 6.7 (Trabalho remoto) e 8.20 (Segurança de redes) | Tratam, respectivamente, das condições organizacionais do trabalho remoto e dos requisitos técnicos de proteção do tráfego — cobrem o risco "colaboradores remotos em redes domésticas sem política" apontado no diagnóstico | "O acesso remoto aos sistemas corporativos é realizado exclusivamente por VPN corporativa com criptografia de ponta a ponta, sendo vedado o uso de redes públicas não protegidas..." |
| ISO/IEC 27002:2022 | Controle 8.3 — Restrição de acesso à informação | Base técnica para restringir o acesso aos prontuários eletrônicos por necessidade de conhecimento (*need-to-know*) | "O acesso aos registros de prontuário eletrônico é restringido segundo o princípio da necessidade de conhecer e formalmente registrado em log de auditoria" |
| ISO/IEC 27002:2022 | Controle 6.5 — Responsabilidades após o encerramento ou mudança da contratação | Base do processo de revogação de acessos no desligamento | "Em caso de desligamento ou mudança de função, todos os acessos lógicos e físicos do colaborador são revogados em até [prazo definido] horas" |
| NIST CSF 2.0 | Função PROTECT (PR) — categoria "Identity Management, Authentication, and Access Control" | É a categoria do CSF 2.0 que trata diretamente de gestão de identidade, autenticação e controle de acesso — espelha toda a Tarefa C | "Em alinhamento com a categoria de gestão de identidade e controle de acesso da função PROTECT do NIST CSF 2.0..." |
| LGPD | Art. 46, *caput* e §1º (medidas de segurança técnicas e administrativas) c/c art. 6º, VII (princípio da segurança) | Fundamenta a obrigação legal de adotar controles técnicos proporcionais ao risco no tratamento de dados de pacientes | "Em observância ao art. 46 da Lei nº 13.709/2018, a Conecta adota medidas técnicas e administrativas aptas a proteger os dados pessoais de acessos não autorizados..." |

---

## Tarefa D — Classificação e Tratamento da Informação

| Norma/Dispositivo | Controle/Artigo (nome oficial) | Por que se aplica | Gancho de redação |
|---|---|---|---|
| ISO/IEC 27002:2022 | Controle 5.9 — Inventário de informações e outros ativos associados (apoio) | Pré-requisito lógico da classificação — não se classifica o que não está inventariado; reforça que a PSI segue a lógica da norma na ordem correta | "Previamente à classificação, a Conecta mantém inventário atualizado dos ativos de informação, incluindo bases de dados do ClinicOS, backups e dispositivos móveis corporativos" |
| ISO/IEC 27002:2022 | Controle 5.12 — Classificação da informação | Controle nuclear da seção: define os critérios e níveis de classificação | "A informação é classificada nos níveis Pública, Interna, Confidencial e Sensível, considerando os critérios de confidencialidade, valor e exigência legal" |
| ISO/IEC 27002:2022 | Controles 5.10 (Uso aceitável), 5.13 (Rotulagem) e 5.14 (Transferência da informação) | Detalham, respectivamente, regras de uso, identificação visual/lógica e regras de transmissão/compartilhamento por nível — aprofundam tecnicamente o esquema de classificação além do mínimo pedido | "Cada nível de classificação possui regras específicas de rotulagem, manuseio, armazenamento, transmissão e descarte, conforme tabela constante do Anexo I" |
| NIST CSF 2.0 | Função IDENTIFY (ID) — categoria "Asset Management" | É a função/categoria do CSF 2.0 que trata de inventariar e classificar ativos por criticidade — fundamenta estruturalmente a lógica da Tarefa D | "Em conformidade com a categoria de Gestão de Ativos da função IDENTIFY do NIST CSF 2.0, os ativos de informação são identificados, inventariados e classificados conforme seu grau de criticidade" |
| LGPD | Art. 5º, II (definição de dado pessoal sensível) c/c art. 11 (hipóteses e condições de tratamento de dados sensíveis) | Base legal para o tratamento diferenciado e mais restritivo dos dados de saúde dos pacientes do ClinicOS | "Os dados pessoais sensíveis relativos à saúde dos pacientes, conforme art. 5º, II, e art. 11 da Lei nº 13.709/2018, recebem classificação 'Sensível' e tratamento sujeito a controles adicionais de criptografia, segregação e auditoria de acesso" |

---

## Tarefa E — Gestão de Incidentes e Notificação à ANPD

| Norma/Dispositivo | Controle/Artigo (nome oficial) | Por que se aplica | Gancho de redação |
|---|---|---|---|
| ISO/IEC 27002:2022 | Controle 5.24 — Planejamento e preparação para gestão de incidentes de segurança da informação | Estabelece a necessidade de processo formal e papéis definidos antes do incidente ocorrer — preenche a lacuna "nenhum processo documentado" do diagnóstico | "A Conecta mantém plano formal de gestão de incidentes, definindo papéis, responsabilidades e procedimentos de resposta previamente testados" |
| ISO/IEC 27002:2022 | Controle 5.25 — Avaliação e decisão sobre eventos de segurança da informação | Fundamenta a etapa de triagem/classificação do incidente (criticidade, tipo, impacto sobre dados pessoais) | "Todo evento reportado é avaliado pelo CSI quanto à sua natureza, criticidade e potencial impacto sobre dados pessoais, no prazo máximo de [x] horas" |
| ISO/IEC 27002:2022 | Controle 5.26 — Resposta a incidentes de segurança da informação | Base da etapa de contenção, erradicação e comunicação do incidente | "Confirmado o incidente, são acionados os procedimentos de contenção, erradicação, comunicação às partes interessadas e, quando cabível, notificação às autoridades" |
| ISO/IEC 27002:2022 | Controle 5.27 — Aprendizado com incidentes de segurança da informação | Fecha o ciclo com melhoria contínua — explicitamente citado no enunciado para a etapa pós-incidente | "Encerrado o incidente, o CSI elabora relatório de lições aprendidas, atualizando controles e procedimentos para mitigar recorrências" |
| NIST CSF 2.0 | Funções DETECT (DE) e RESPOND (RS) — categorias "Adverse Event Analysis" e "Incident Management" | São as funções do CSF 2.0 especificamente dedicadas a detectar anomalias e estruturar a resposta — espelham diretamente o fluxo pedido | "O fluxo de tratamento de incidentes da Conecta segue a lógica das funções DETECT e RESPOND do NIST CSF 2.0, contemplando análise de eventos adversos e gestão estruturada da resposta" |
| LGPD | Art. 48, *caput* e §1º (comunicação à ANPD e ao titular em prazo razoável, com conteúdo mínimo informativo) | Base legal direta e obrigatória para o procedimento de notificação de incidentes com dados pessoais — item central da Tarefa E | "Constatado incidente de segurança que possa acarretar risco ou dano relevante aos titulares, o Encarregado comunica o fato à ANPD e aos titulares afetados em prazo razoável, conforme art. 48 da Lei nº 13.709/2018, informando, no mínimo, a natureza dos dados afetados, as medidas técnicas adotadas e os riscos relacionados" |

**Fluxograma sugerido (em tabela de etapas, conforme permitido no enunciado):**

| Etapa | Ação | Responsável | Base normativa |
|---|---|---|---|
| 1 | Identificação/registro do evento | Colaborador / Suporte / SOC | ISO 27002 §5.24, NIST DETECT |
| 2 | Triagem e classificação de criticidade | CSI | ISO 27002 §5.25 |
| 3 | Contenção e resposta técnica | TI/Infraestrutura | ISO 27002 §5.26, NIST RESPOND |
| 4 | Avaliação de impacto sobre dados pessoais | DPO + CSI | LGPD art. 48 |
| 5 | Notificação à ANPD e aos titulares (se aplicável) | DPO | LGPD art. 48, §1º |
| 6 | Encerramento, registro e lições aprendidas | CSI | ISO 27002 §5.27 |

---

## Tarefa F — Conscientização e Treinamento

| Norma/Dispositivo | Controle/Artigo (nome oficial) | Por que se aplica | Gancho de redação |
|---|---|---|---|
| ISO/IEC 27002:2022 | Controle 6.3 — Conscientização, educação e treinamento em segurança da informação | Controle nuclear, citado no enunciado; fundamenta o programa como um todo | "Todos os colaboradores, incluindo os que atuam remotamente, participam de programa contínuo de conscientização em segurança da informação" |
| ISO/IEC 27002:2022 | Controle 5.2 — Papéis e responsabilidades pela segurança da informação (apoio, reforço cruzado com a Tarefa B) | Demonstra coerência interna da PSI: o programa de treinamento decorre das responsabilidades já atribuídas | "O conteúdo do programa decorre diretamente das responsabilidades atribuídas a cada papel definido na Seção [B] desta Política" |
| ISO/IEC 27002:2022 | Controle 6.6 — Acordos de confidencialidade ou não divulgação (apoio) | Justifica um módulo específico de treinamento sobre confidencialidade de dados de pacientes | Módulo obrigatório sobre tratamento confidencial de prontuários eletrônicos e dados sensíveis de saúde |
| NIST CSF 2.0 | Função PROTECT (PR) — categoria "Awareness and Training" | Categoria do CSF 2.0 dedicada exatamente à capacitação como medida preventiva — citada no enunciado | "O programa concretiza, no contexto da Conecta, a categoria de Conscientização e Capacitação da função PROTECT do NIST CSF 2.0" |
| LGPD | Art. 50, §2º, I (incentivo à adoção de boas práticas, incluindo programas de educação e capacitação) | Fundamenta legalmente a obrigatoriedade de capacitação periódica em proteção de dados pessoais | "Em consonância com o art. 50, §2º, I, da Lei nº 13.709/2018, a Conecta institui programa permanente de capacitação em proteção de dados pessoais" |

**Sugestão de 5 temas obrigatórios** (todos com lastro normativo, conforme exigido):
1. Política de senhas e autenticação multifator (ISO 27002 §8.5)
2. Phishing e engenharia social (ISO 27002 §6.3 / NIST PROTECT)
3. Tratamento de dados pessoais e dados sensíveis de saúde (LGPD arts. 11 e 46)
4. Boas práticas em trabalho remoto e uso de VPN (ISO 27002 §6.7 e §8.20)
5. Identificação e comunicação de incidentes de segurança (ISO 27002 §5.24 / NIST DETECT)

---

## Por que essa versão é "mais difícil de reprovar"

1. **Cada seção tem ≥ 2 controles ISO 27002 + 1 função NIST**, exatamente como a Tarefa G exige — não fica faltando nada para montar a tabela final.
2. **Cada referência legal vem com o dispositivo específico** (artigo, inciso, parágrafo), não só "LGPD" genericamente — é isso que separa "cita a norma" de "fundamenta tecnicamente".
3. **Os ganchos já usam vocabulário de PSI real** ("é vedado...", "compete a...", "em observância a..."), reduzindo o risco de o texto final soar como resumo acadêmico em vez de documento normativo.
4. **Cada justificativa conecta o controle a um fato específico do cenário** (95 colaboradores, 32 devs, AWS, trabalho remoto, dados de saúde) — atende à exigência de "adequação ao contexto" e evita texto genérico.

## Próximos passos sugeridos
1. Revisar/ajustar prazos e nomes de papéis entre colchetes `[...]` — você decide os valores (ex.: prazo de revogação de acesso, prazo de avaliação de incidente).
2. Escrever o texto corrido da Tarefa A usando a tabela acima como roteiro de parágrafos.
3. Repetir tarefa por tarefa — a base normativa e os ganchos já estão prontos.
4. No fechamento, consolidar tudo na tabela formal da Tarefa G (este documento já está praticamente nesse formato).
