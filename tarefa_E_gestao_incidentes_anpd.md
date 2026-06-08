# Tarefa E — Gestão de Incidentes e Notificação à ANPD

## 1. Disposições Gerais

A presente seção estabelece as diretrizes para a gestão de incidentes de segurança da informação na Conecta Serviços Digitais Ltda., supre a lacuna identificada na auditoria interna preliminar — ausência de processo documentado de gestão de incidentes e de notificação à Autoridade Nacional de Proteção de Dados (ANPD) — e estrutura-se segundo a lógica das funções DETECT (DE) e RESPOND (RS) do NIST Cybersecurity Framework (CSF) 2.0, em suas categorias "Adverse Event Analysis" e "Incident Management".

## 2. Definições

### 2.1 Incidente de segurança da informação

Para os fins desta Política, considera-se **incidente de segurança da informação** todo evento, confirmado ou suspeito, que comprometa ou ameace comprometer a confidencialidade, a integridade ou a disponibilidade dos ativos de informação da Conecta — incluindo, exemplificativamente: acessos não autorizados a sistemas ou bases de dados (em especial o ClinicOS); infecção por código malicioso; indisponibilidade de sistemas críticos por ataque ou falha; perda, furto ou extravio de dispositivos corporativos; e uso indevido de credenciais de acesso.

### 2.2 Violação de dados pessoais

Para os fins desta Política e em conformidade com a Lei nº 13.709/2018 (LGPD), considera-se **violação de dados pessoais** (incidente de segurança que afeta dados pessoais) todo incidente de segurança da informação que resulte, ou possa resultar, em destruição, perda, alteração, comunicação, vazamento ou acesso não autorizado, acidental ou ilícito, a dados pessoais — em particular dados pessoais sensíveis de saúde de pacientes tratados por meio do ClinicOS —, sob a guarda ou responsabilidade da Conecta, na qualidade de operadora ou controladora.

## 3. Fluxo de Tratamento de Incidentes

O processo de tratamento de incidentes de segurança da informação da Conecta observa as seguintes etapas, fundamentadas, respectivamente, nos controles 5.24 a 5.27 da ISO/IEC 27002:2022:

### 3.1 Planejamento e preparação (cf. ISO/IEC 27002:2022, controle 5.24)

A Conecta mantém plano formal de gestão de incidentes de segurança da informação, definindo previamente papéis, responsabilidades, canais de comunicação e procedimentos de resposta, os quais são periodicamente testados e atualizados pelo Comitê de Segurança da Informação (CSI), assegurando capacidade de resposta tempestiva e organizada diante de eventos adversos.

### 3.2 Registro do evento

Todo colaborador que identificar um evento suspeito ou um incidente de segurança da informação deve registrá-lo de imediato junto à área de Infraestrutura e TI ou por meio do canal formal de comunicação de incidentes estabelecido pela Conecta, descrevendo, na medida do possível, a natureza do evento, os sistemas e informações potencialmente afetados e o momento de sua identificação.

### 3.3 Avaliação e classificação (cf. ISO/IEC 27002:2022, controle 5.25)

O evento registrado é avaliado pelo CSI — com apoio da área de Infraestrutura e TI e do Encarregado de Dados (DPO), quando houver indício de envolvimento de dados pessoais — quanto à sua natureza, abrangência, criticidade e potencial impacto sobre os ativos de informação e sobre os titulares de dados pessoais, no prazo máximo de 24 (vinte e quatro) horas a contar do registro, sendo classificado em níveis de severidade (baixa, média, alta ou crítica) que orientam a intensidade e a urgência da resposta.

### 3.4 Comunicação interna

Confirmada a ocorrência de incidente, o CSI promove a comunicação interna às áreas e aos gestores impactados, à Diretoria — nos casos de criticidade alta ou crítica — e ao DPO, sempre que houver possibilidade de envolvimento de dados pessoais, assegurando-se o registro formal de todas as comunicações realizadas.

### 3.5 Resposta ao incidente (cf. ISO/IEC 27002:2022, controle 5.26)

A área de Infraestrutura e TI, sob coordenação do CSI, executa as ações de contenção (isolamento de sistemas ou contas comprometidas), erradicação (remoção da causa do incidente) e recuperação (restabelecimento da operação normal, inclusive por meio de procedimentos de *backup* e restauração, quando aplicável), em conformidade com a função RESPOND do NIST CSF 2.0, registrando-se todas as ações adotadas e seus respectivos responsáveis e horários.

### 3.6 Avaliação de impacto sobre dados pessoais e decisão sobre notificação

Sempre que o incidente envolver, ainda que potencialmente, dados pessoais — em especial dados pessoais sensíveis de saúde —, o DPO avalia, em conjunto com o CSI, a existência de risco ou de dano relevante aos titulares, decidindo motivadamente sobre a necessidade de notificação à ANPD e aos titulares afetados, nos termos do art. 48 da LGPD.

### 3.7 Notificação à ANPD e aos titulares (cf. art. 48 da LGPD)

Constatada a ocorrência de incidente de segurança que possa acarretar risco ou dano relevante aos titulares de dados pessoais, o DPO comunica o fato à ANPD e aos titulares afetados em **prazo razoável**, recomendando-se, como parâmetro de boa prática e de diligência — à luz do princípio da prevenção (art. 6º, VIII, da LGPD) —, prazo não superior a **2 (dois) dias úteis** a contar da confirmação do incidente, observadas as orientações complementares eventualmente expedidas pela ANPD.

A comunicação contempla, no mínimo, em conformidade com o art. 48, §1º, da LGPD:

a) a descrição da natureza dos dados pessoais afetados;
b) as informações sobre os titulares envolvidos;
c) a indicação das medidas técnicas e de segurança utilizadas para a proteção dos dados, observados os segredos comercial e industrial;
d) os riscos relacionados ao incidente;
e) os motivos da eventual demora na comunicação, quando for o caso; e
f) as medidas que foram ou que serão adotadas para reverter ou mitigar os efeitos do prejuízo.

### 3.8 Encerramento, registro e aprendizado pós-incidente (cf. ISO/IEC 27002:2022, controle 5.27)

Encerrado o incidente, o CSI elabora relatório de encerramento e de lições aprendidas, contendo a descrição do evento, as ações adotadas, os prazos observados, os impactos verificados e as recomendações de melhoria. Com base nesse relatório, são atualizados os controles, os procedimentos e, quando necessário, a presente Política, em consonância com o ciclo de melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI) previsto na ISO/IEC 27001:2022, assegurando-se que os incidentes constituam oportunidade de fortalecimento da postura de segurança da Conecta.

## 4. Papel do Encarregado de Dados (DPO) no Processo de Gestão de Incidentes

O DPO exerce papel central e transversal na gestão de incidentes que envolvam, ainda que potencialmente, dados pessoais, competindo-lhe, em especial:

a) integrar a avaliação inicial do incidente, auxiliando na identificação de eventual envolvimento de dados pessoais e na análise dos riscos aos titulares;

b) decidir, em conjunto com o CSI, sobre a necessidade e a oportunidade da comunicação à ANPD e aos titulares, bem como sobre o conteúdo dessa comunicação, nos termos do art. 48 da LGPD;

c) atuar como canal de comunicação com a ANPD e com os titulares de dados afetados durante todo o processo; e

d) acompanhar a implementação das medidas corretivas e preventivas decorrentes do incidente, com vistas à conformidade contínua com a LGPD.

## 5. Fluxograma Simplificado do Processo de Tratamento de Incidentes

| Etapa | Ação | Responsável | Prazo de referência | Base normativa |
|---|---|---|---|---|
| 1 | Identificação e registro do evento | Colaborador / Área de TI | Imediato, ao ser identificado | ISO/IEC 27002:2022, §5.24; NIST CSF 2.0 — função DETECT |
| 2 | Avaliação e classificação de criticidade | CSI (com apoio do DPO, se aplicável) | Até 24 horas após o registro | ISO/IEC 27002:2022, §5.25 |
| 3 | Comunicação interna (gestores, Diretoria, DPO) | CSI | Imediatamente após a classificação | Disposições internas desta Política |
| 4 | Contenção, erradicação e recuperação | Área de Infraestrutura e TI / CSI | Conforme criticidade, com prioridade máxima para incidentes críticos | ISO/IEC 27002:2022, §5.26; NIST CSF 2.0 — função RESPOND |
| 5 | Avaliação de impacto sobre dados pessoais e decisão sobre notificação | DPO + CSI | Até 48 horas após a confirmação do incidente | LGPD, art. 48 |
| 6 | Notificação à ANPD e aos titulares (quando cabível) | DPO | Prazo razoável — recomenda-se até 2 dias úteis após a confirmação | LGPD, art. 48 e §1º |
| 7 | Encerramento, registro e lições aprendidas | CSI | Até 15 dias úteis após o encerramento das ações de resposta | ISO/IEC 27002:2022, §5.27 |

---

*Documento elaborado como parte da Política de Segurança da Informação da Conecta Serviços Digitais Ltda., em conformidade com a ISO/IEC 27002:2022 (controles 5.24, 5.25, 5.26 e 5.27), o NIST Cybersecurity Framework 2.0 (funções DETECT e RESPOND) e o art. 48, *caput* e §1º, da Lei nº 13.709/2018 (LGPD).*
