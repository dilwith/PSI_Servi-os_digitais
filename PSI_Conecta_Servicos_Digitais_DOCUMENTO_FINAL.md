**Disciplina:** Segurança de Sistemas e Aplicações
**Código:** CIC7019
**Tipo:** Atividade Prática Individual
**Valor:** 3,0 pontos – N2

# POLÍTICA DE SEGURANÇA DA INFORMAÇÃO
## Conecta Serviços Digitais Ltda.

Fundamentada nas Normas ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 e LGPD

**Nome:** Gabriel Dantas Roque Pesconi
**Matrícula:** 20231002801037
**Turma:** 2026.1-CIC7019/A01
**Data de Entrega:** 08/06/2026

---

# Sumário

1. Tarefa A — Declaração de Política e Objetivos
2. Tarefa B — Papéis e Responsabilidades
3. Tarefa C — Diretrizes de Controle de Acesso
4. Tarefa D — Classificação e Tratamento da Informação
5. Tarefa E — Gestão de Incidentes e Notificação à ANPD
6. Tarefa F — Conscientização e Treinamento
7. Tarefa G — Justificativa Normativa Consolidada
8. Disposições Finais — Penalidades e Vigência

---

# 1. Tarefa A — Declaração de Política e Objetivos

## 1.1. Declaração de Compromisso da Direção

A Diretoria da Conecta Serviços Digitais Ltda. ("Conecta") estabelece, aprova e formaliza a presente Política de Segurança da Informação (PSI), reconhecendo a informação como ativo estratégico e essencial à continuidade das operações da empresa, à confiança de seus aproximadamente 280 clientes e à proteção dos dados pessoais — inclusive dados pessoais sensíveis de saúde — tratados por meio do sistema ClinicOS.

Em atendimento ao requisito de estabelecimento de política previsto na ISO/IEC 27001:2022, Seção 5.2, a alta direção da Conecta declara seu compromisso formal com a segurança da informação, comprometendo-se a:

a) prover os recursos humanos, financeiros e tecnológicos necessários à implementação, manutenção e melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI);

b) assegurar que esta Política seja comunicada, compreendida e aplicada por todos os colaboradores, gestores, prestadores de serviço e demais partes interessadas que tenham acesso aos ativos de informação da Conecta, inclusive aqueles em regime de trabalho remoto;

c) assegurar que os objetivos de segurança da informação sejam estabelecidos, monitorados e alinhados aos objetivos estratégicos do negócio; e

d) promover cultura organizacional orientada à proteção da informação, em consonância com a função GOVERN (GV) do NIST Cybersecurity Framework (CSF) 2.0, que estabelece a governança de cibersegurança como base para todas as demais funções do framework (Identify, Protect, Detect, Respond e Recover).

## 1.2. Objetivos Gerais de Segurança da Informação

A presente Política tem por objetivo estabelecer as diretrizes gerais que orientam a proteção dos ativos de informação da Conecta, estruturadas com base na tríade Confidencialidade, Integridade e Disponibilidade (CID), a saber:

**Confidencialidade** — garantir que as informações da Conecta, em especial os dados pessoais e os dados pessoais sensíveis de saúde processados pelo ClinicOS, sejam acessíveis exclusivamente a pessoas devidamente autorizadas, observando-se o princípio do menor privilégio e da necessidade de conhecer (cf. ISO/IEC 27002:2022, controles 5.3 e 8.3).

**Integridade** — assegurar a exatidão, completude e confiabilidade das informações e dos métodos de processamento, prevenindo alterações indevidas, acidentais ou maliciosas em prontuários eletrônicos, registros financeiros e demais bases de dados corporativas.

**Disponibilidade** — garantir que as informações e os recursos de tecnologia da informação estejam acessíveis e utilizáveis sempre que demandados pelos processos de negócio e pelos clientes da Conecta, inclusive por meio de rotinas formalizadas de backup e testes periódicos de restauração.

A consecução desses objetivos será orientada pelas funções estruturantes do NIST CSF 2.0 — Govern, Identify, Protect, Detect, Respond e Recover —, que fundamentam, respectivamente, a governança da segurança, o mapeamento de riscos e ativos, a implementação de controles preventivos, a capacidade de detecção de eventos adversos, a resposta a incidentes e a recuperação da operação.

## 1.3. Alinhamento com Requisitos Legais — LGPD

A Conecta declara que a presente Política observa os princípios e obrigações estabelecidos pela Lei nº 13.709/2018 — Lei Geral de Proteção de Dados Pessoais (LGPD), em especial:

a) os princípios da finalidade, adequação, necessidade, segurança, prevenção e responsabilização, previstos no art. 6º, incisos I, II, III, VII, VIII e X, da LGPD, os quais permeiam todas as diretrizes desta Política;

b) o regime jurídico diferenciado e mais restritivo aplicável aos dados pessoais sensíveis, especialmente os dados referentes à saúde dos pacientes atendidos por meio do ClinicOS, nos termos do art. 5º, inciso II, e do art. 11 da LGPD;

c) a obrigação de adoção de medidas de segurança técnicas e administrativas aptas a proteger os dados pessoais de acessos não autorizados e de situações acidentais ou ilícitas de destruição, perda, alteração, comunicação ou difusão, conforme art. 46 da LGPD; e

d) o incentivo à adoção de boas práticas e de governança que estabeleçam regras de boa conduta, procedimentos de tratamento de incidentes e mecanismos de supervisão interna, conforme art. 50 da LGPD.

## 1.4. Escopo de Aplicação

Esta Política aplica-se de forma integral e obrigatória:

a) **a todos os colaboradores da Conecta**, independentemente do departamento — Desenvolvimento de Software, Infraestrutura e TI, Suporte ao Cliente, Comercial, Financeiro e Administrativo —, incluindo aqueles que atuam em regime de trabalho remoto;

b) **a todos os sistemas, processos e ativos de informação** da Conecta, incluindo, exemplificativamente: o sistema ClinicOS e suas bases de dados (dados pessoais, dados pessoais sensíveis de saúde, registros de prontuário eletrônico e dados financeiros); a infraestrutura em nuvem hospedada na AWS; os servidores físicos *on-premise* utilizados para backup e sistemas legados; as estações de trabalho com sistema operacional Windows 11; os dispositivos móveis corporativos; e os canais de acesso remoto via VPN;

c) **a terceiros, fornecedores e prestadores de serviço** que, em razão de relação contratual com a Conecta, tenham acesso a ativos de informação ou a dados pessoais sob responsabilidade da empresa, nos limites estabelecidos em instrumentos contratuais específicos.

## 1.5. Estrutura Normativa de Referência

A presente Política é fundamentada nas seguintes normas e dispositivos legais, que fornecem a base técnica e jurídica para as diretrizes específicas detalhadas nas seções subsequentes desta PSI:

- **ISO/IEC 27001:2022** — utilizada como referência para os requisitos de estabelecimento, implementação, manutenção e melhoria contínua do SGSI;
- **ISO/IEC 27002:2022** — utilizada como referência para a seleção e a implementação dos controles técnicos e organizacionais de segurança da informação;
- **NIST Cybersecurity Framework (CSF) 2.0** — utilizado como estrutura de referência para a organização das funções de cibersegurança (Govern, Identify, Protect, Detect, Respond e Recover); e
- **Lei nº 13.709/2018 (LGPD)** — utilizada como referência para os requisitos legais relativos à proteção e ao tratamento de dados pessoais.

## 1.6. Revisão Periódica

A presente Política será formalmente revisada pelo Comitê de Segurança da Informação (CSI) e submetida à aprovação da Diretoria:

a) **anualmente**, como parte do ciclo de melhoria contínua do SGSI, em atendimento ao princípio de revisão periódica estabelecido pela ISO/IEC 27001:2022; e

b) **extraordinariamente**, sempre que ocorrerem alterações relevantes no ambiente de negócio, na infraestrutura tecnológica, na legislação aplicável (incluindo eventuais atualizações da LGPD ou orientações da Autoridade Nacional de Proteção de Dados — ANPD) ou em decorrência de incidentes de segurança da informação que demandem revisão de diretrizes ou controles.

Toda revisão será registrada, datada e formalmente aprovada, assegurando-se o controle de versões e a rastreabilidade das alterações realizadas.

---

# 2. Tarefa B — Papéis e Responsabilidades

## 2.1. Disposições Gerais

A efetividade da presente Política de Segurança da Informação depende da clara definição e da formal atribuição de papéis e responsabilidades a todos os níveis da organização. Em conformidade com a ISO/IEC 27002:2022, controle 5.2 (Papéis e responsabilidades pela segurança da informação), e com a categoria "Roles, Responsibilities, and Authorities" da função GOVERN (GV) do NIST Cybersecurity Framework (CSF) 2.0, a Conecta Serviços Digitais Ltda. estabelece a seguinte estrutura de responsabilidades.

## 2.2. Comitê de Segurança da Informação (CSI)

### 2.2.1. Composição mínima

O Comitê de Segurança da Informação (CSI) é o órgão colegiado responsável pela governança da segurança da informação na Conecta, sendo composto, no mínimo, pelos seguintes representantes:

a) o Diretor de Tecnologia (CTO), que o preside;
b) um representante da área de Infraestrutura e TI;
c) um representante da área de Desenvolvimento de Software;
d) o Encarregado de Dados (DPO); e
e) um representante da Diretoria Administrativa/Financeira.

### 2.2.2. Atribuições

Compete ao CSI:

a) propor, revisar e submeter à aprovação da Diretoria a presente Política e seus documentos complementares, observando o ciclo de melhoria contínua previsto na ISO/IEC 27001:2022;

b) avaliar e aprovar diretrizes, normas e procedimentos de segurança da informação aplicáveis às diversas áreas da empresa;

c) acompanhar indicadores de segurança da informação, riscos identificados e o andamento dos planos de tratamento de risco;

d) atuar como instância de avaliação, decisão e acompanhamento no processo de gestão de incidentes de segurança da informação, em consonância com os controles 5.24 a 5.27 da ISO/IEC 27002:2022; e

e) deliberar sobre a alocação de recursos necessários à manutenção e à melhoria do Sistema de Gestão de Segurança da Informação (SGSI).

O CSI reunir-se-á ordinariamente de forma trimestral e, extraordinariamente, sempre que a gravidade de um evento de segurança da informação assim o exigir.

## 2.3. Encarregado de Dados (DPO)

### 2.3.1. Base legal

A Conecta designa Encarregado pelo Tratamento de Dados Pessoais (Data Protection Officer — DPO), em cumprimento ao disposto no art. 41, *caput*, da Lei nº 13.709/2018 (LGPD), o qual atuará como canal de comunicação entre a empresa, os titulares dos dados e a Autoridade Nacional de Proteção de Dados (ANPD).

### 2.3.2. Atribuições

Em conformidade com o art. 41, §2º, incisos I a IV, da LGPD, compete ao DPO:

a) receber e atender às comunicações e reclamações apresentadas pelos titulares de dados pessoais, prestando os esclarecimentos cabíveis;

b) receber e atender às comunicações provenientes da ANPD, prestando-lhe as informações solicitadas;

c) orientar os colaboradores e os prestadores de serviço da Conecta a respeito das práticas a serem adotadas em relação à proteção de dados pessoais; e

d) executar as demais atribuições determinadas pela Diretoria ou estabelecidas em normas complementares relativas à proteção de dados pessoais.

Adicionalmente, o DPO integra o Comitê de Segurança da Informação e exerce papel central no processo de avaliação e notificação de incidentes de segurança que envolvam dados pessoais, nos termos detalhados na Tarefa E desta Política.

A identidade e as informações de contato do Encarregado serão divulgadas publicamente, de forma clara e objetiva, preferencialmente no sítio eletrônico da Conecta, em atendimento ao art. 41, §1º, da LGPD.

## 2.4. Gestores de Tecnologia da Informação

Compete aos gestores da área de Infraestrutura e TI:

a) implementar, operar e manter os controles técnicos de segurança da informação aplicáveis aos servidores em nuvem (AWS), aos servidores físicos *on-premise*, às estações de trabalho, aos dispositivos móveis corporativos e aos canais de acesso remoto via VPN;

b) administrar os processos de concessão, revisão periódica e revogação de acessos lógicos, observando o princípio do menor privilégio (cf. ISO/IEC 27002:2022, controles 5.3 e 8.2);

c) executar e documentar as rotinas de cópia de segurança (*backup*) e os testes periódicos de restauração, de modo a assegurar a disponibilidade da informação;

d) registrar, monitorar e escalar ao CSI eventos e incidentes de segurança da informação identificados nos ambientes sob sua responsabilidade; e

e) manter atualizado o inventário de ativos de tecnologia da informação, em conformidade com a ISO/IEC 27002:2022, controle 5.9.

## 2.5. Gerentes de Departamento

Compete aos gerentes de cada departamento (Desenvolvimento de Software, Suporte ao Cliente, Comercial, Financeiro e Administrativo):

a) assegurar que os colaboradores sob sua gestão tenham conhecimento desta Política e das diretrizes de segurança da informação aplicáveis às suas funções;

b) solicitar formalmente, à área de TI, a concessão, a alteração e a revogação de acessos de seus liderados, em conformidade com as atribuições e a necessidade de cada função;

c) comunicar prontamente ao CSI e à área de TI eventos suspeitos ou incidentes de segurança da informação identificados em sua área; e

d) assegurar a participação de seus liderados nas atividades do programa de conscientização e treinamento em segurança da informação.

## 2.6. Colaboradores em Geral, Incluindo Colaboradores Remotos

Constituem responsabilidades de todos os colaboradores da Conecta, independentemente do departamento ou da modalidade de trabalho:

a) ler, compreender e cumprir integralmente as diretrizes estabelecidas nesta Política e em seus documentos complementares;

b) utilizar os ativos de informação, sistemas e recursos tecnológicos da Conecta exclusivamente para as finalidades relacionadas às suas atividades profissionais;

c) proteger as credenciais de acesso (usuário e senha, fatores de autenticação multifator) e abster-se de compartilhá-las com terceiros, sob qualquer circunstância;

d) comunicar imediatamente à área de TI e ao CSI qualquer evento suspeito, incidente de segurança da informação ou violação de dados pessoais de que tenham conhecimento;

e) participar das atividades do programa de conscientização e treinamento em segurança da informação, conforme periodicidade estabelecida nesta Política; e

f) **no caso de colaboradores em regime de trabalho remoto**, adicionalmente: (i) acessar os sistemas corporativos exclusivamente por meio de VPN corporativa; (ii) adotar medidas mínimas de segurança em sua rede doméstica (por exemplo, alteração de senhas padrão de equipamentos de rede e mantença de softwares atualizados); e (iii) abster-se de utilizar redes públicas não protegidas para acesso a sistemas ou dados da Conecta.

## 2.7. Fundamentação Normativa das Responsabilidades Contratuais

Em conformidade com a ISO/IEC 27002:2022, controle 6.2 (Termos e condições de contratação), as responsabilidades pela segurança da informação descritas nesta seção integram, formalmente, os termos e condições de contratação — ou instrumento equivalente — de todos os colaboradores da Conecta, incluindo os que atuam em regime remoto, os quais declaram ciência e concordância com tais responsabilidades no ato da admissão e, sempre que necessário, mediante termo de aditamento.

Adicionalmente, em conformidade com a ISO/IEC 27002:2022, controle 6.6 (Acordos de confidencialidade ou não divulgação), os colaboradores e prestadores de serviço com acesso a dados pessoais de pacientes — em especial dados pessoais sensíveis de saúde — firmam, de forma específica, termo de confidencialidade que reforça as obrigações de sigilo e o tratamento restrito dessas informações.

---

# 3. Tarefa C — Diretrizes de Controle de Acesso

## 3.1. Disposições Gerais

A presente seção estabelece as diretrizes de controle de acesso aos sistemas, redes e informações da Conecta Serviços Digitais Ltda., elaboradas em resposta direta aos riscos identificados na auditoria interna preliminar — em especial a ausência de controles formalizados de acesso a dados de pacientes e o uso de redes domésticas sem políticas de segurança por parte de colaboradores remotos. As diretrizes aqui descritas estão em conformidade com a categoria "Identity Management, Authentication, and Access Control" da função PROTECT (PR) do NIST Cybersecurity Framework (CSF) 2.0.

## 3.2. Princípio do Menor Privilégio e Separação de Funções

a) O acesso a sistemas, redes e informações da Conecta é concedido segundo o princípio do menor privilégio, ou seja, restrito ao mínimo necessário para o exercício das atribuições de cada função, em conformidade com a ISO/IEC 27002:2022, controle 8.2 (Direitos de acesso privilegiado).

b) É vedada a concentração, em um único colaborador, de atribuições incompatíveis entre si — em especial entre as funções de desenvolvimento de *software* e de administração de ambientes de produção do sistema ClinicOS —, em observância ao princípio da segregação de funções estabelecido na ISO/IEC 27002:2022, controle 5.3.

c) Os direitos de acesso privilegiado (administradores de sistemas, bancos de dados e infraestrutura em nuvem) são formalmente solicitados, aprovados pelo gestor responsável e pela área de Infraestrutura e TI, documentados e revisados, no mínimo, semestralmente pelo Comitê de Segurança da Informação (CSI).

## 3.3. Requisitos de Autenticação

a) O acesso a todos os sistemas corporativos da Conecta — incluindo o ClinicOS, os ambientes em nuvem AWS, os servidores *on-premise* e as estações de trabalho — exige autenticação por meio de credenciais individuais e intransferíveis, sendo vedado o uso de contas compartilhadas, em conformidade com a ISO/IEC 27002:2022, controle 8.5 (Autenticação segura).

b) A política de senhas corporativas observa, no mínimo, os seguintes requisitos: (i) comprimento mínimo de 12 caracteres, com combinação de letras maiúsculas, minúsculas, números e caracteres especiais; (ii) vedação ao reaproveitamento das últimas senhas utilizadas; e (iii) alteração obrigatória em caso de suspeita de comprometimento.

c) É obrigatória a utilização de autenticação multifator (MFA) para: (i) acessos remotos à rede corporativa; (ii) acessos privilegiados a sistemas, bancos de dados e infraestrutura em nuvem; e (iii) acessos a sistemas que processem dados pessoais sensíveis de saúde, incluindo o ClinicOS.

## 3.4. Controle de Acesso Remoto via VPN

Considerando que parte da equipe de desenvolvimento e de suporte da Conecta atua em regime de trabalho remoto, e em resposta ao risco identificado de utilização de redes domésticas sem políticas de segurança, ficam estabelecidos os seguintes requisitos mínimos, em conformidade com a ISO/IEC 27002:2022, controles 6.7 (Trabalho remoto) e 8.20 (Segurança de redes):

a) o acesso aos sistemas e às redes corporativas a partir de localidades externas às instalações da Conecta é realizado exclusivamente por meio de VPN corporativa, com tráfego protegido por criptografia, sendo vedado o acesso direto a sistemas internos por outros meios;

b) é vedada a utilização de redes públicas não protegidas (por exemplo, redes Wi-Fi abertas em locais públicos) para o acesso a sistemas ou dados da Conecta, salvo quando associada ao uso da VPN corporativa;

c) os colaboradores em regime remoto devem adotar medidas mínimas de proteção em sua rede doméstica, incluindo a alteração de credenciais padrão de equipamentos de rede (roteadores) e a manutenção de sistemas operacionais e aplicativos atualizados; e

d) os dispositivos utilizados para acesso remoto — corporativos ou, quando expressamente autorizados, pessoais — devem possuir solução de proteção contra ameaças (*antivírus*/EDR) ativa e atualizada, sob pena de bloqueio automático do acesso à rede corporativa.

## 3.5. Acesso a Dados Pessoais de Pacientes

Em razão da natureza sensível dos dados de saúde processados pelo ClinicOS, ficam estabelecidas as seguintes diretrizes específicas, fundamentadas no art. 46 da Lei nº 13.709/2018 (LGPD) e na ISO/IEC 27002:2022, controle 8.3 (Restrição de acesso à informação):

a) o acesso a registros de prontuário eletrônico e demais dados pessoais de pacientes é restrito exclusivamente aos colaboradores cuja atribuição funcional o exija, segundo o princípio da necessidade de conhecer (*need-to-know*);

b) todo acesso a dados pessoais de pacientes é registrado em log de auditoria, contendo, no mínimo, a identificação do usuário, a data e a hora do acesso e a operação realizada, de modo a permitir a rastreabilidade exigida pelo art. 46 da LGPD;

c) os registros de auditoria de acesso são preservados pelo prazo mínimo definido em norma complementar desta Política e periodicamente revisados pela área de Infraestrutura e TI, com apoio do Encarregado de Dados (DPO); e

d) é vedado o acesso a dados pessoais de pacientes para finalidades diversas das estritamente relacionadas à prestação dos serviços contratados pelos clientes da Conecta, sob pena de apuração disciplinar e das sanções legais cabíveis.

## 3.6. Revogação de Acessos em Caso de Desligamento ou Mudança de Função

Em conformidade com a ISO/IEC 27002:2022, controle 6.5 (Responsabilidades após o encerramento ou mudança da contratação):

a) o setor de Recursos Humanos — ou equivalente administrativo — comunica formal e imediatamente à área de Infraestrutura e TI todo desligamento, afastamento ou mudança de função de colaborador;

b) a área de Infraestrutura e TI procede à revogação de todos os acessos lógicos (sistemas, redes, VPN, contas de e-mail corporativo, ambientes em nuvem) e, quando aplicável, físicos do colaborador desligado, em prazo não superior a 24 (vinte e quatro) horas a contar da comunicação formal;

c) em caso de mudança de função, os acessos do colaborador são revisados e ajustados de modo a refletir, exclusivamente, as necessidades da nova atribuição, sendo revogados os acessos anteriormente concedidos que não mais se justifiquem; e

d) a revogação de acessos é formalmente registrada e está sujeita à verificação periódica pelo CSI, como parte do processo de revisão de direitos de acesso previsto no controle 8.2 da ISO/IEC 27002:2022.

---

# 4. Tarefa D — Classificação e Tratamento da Informação

## 4.1. Disposições Gerais

A presente seção estabelece o esquema de classificação da informação adotado pela Conecta Serviços Digitais Ltda., com o objetivo de assegurar que cada ativo de informação receba o nível de proteção compatível com seu valor, sua confidencialidade e as exigências legais aplicáveis — em especial em razão da natureza do negócio, que envolve o processamento de dados pessoais, dados pessoais sensíveis de saúde e registros de prontuário eletrônico por meio do sistema ClinicOS.

O esquema de classificação ora estabelecido está em conformidade com a categoria "Asset Management" da função IDENTIFY (ID) do NIST Cybersecurity Framework (CSF) 2.0, que orienta a identificação, o inventário e a classificação dos ativos organizacionais segundo seu grau de criticidade, e pressupõe a manutenção de inventário atualizado dos ativos de informação, conforme a ISO/IEC 27002:2022, controle 5.9 (Inventário de informações e outros ativos associados).

## 4.2. Níveis de Classificação

A informação produzida, recebida, armazenada ou transmitida pela Conecta é classificada, em conformidade com a ISO/IEC 27002:2022, controle 5.12 (Classificação da informação), em quatro níveis, descritos a seguir:

### 4.2.1. Pública

Informação cuja divulgação não acarreta qualquer risco à Conecta, a seus clientes ou aos titulares de dados pessoais, podendo ser livremente acessada por qualquer pessoa, interna ou externa à organização.

**Exemplos:** materiais institucionais e de marketing; conteúdo do sítio eletrônico corporativo; comunicados de imprensa; vagas de emprego divulgadas publicamente.

### 4.2.2. Interna

Informação destinada à circulação entre colaboradores da Conecta, cuja divulgação externa não autorizada pode causar transtornos operacionais ou prejuízo de imagem, ainda que de baixo impacto.

**Exemplos:** comunicados internos; organogramas e ramais; procedimentos operacionais não sensíveis; atas de reuniões administrativas de rotina.

### 4.2.3. Confidencial

Informação cujo acesso não autorizado pode causar prejuízo financeiro, operacional, concorrencial ou reputacional relevante à Conecta ou a seus clientes.

**Exemplos:** contratos com clientes e fornecedores; informações financeiras e contábeis da empresa; código-fonte e documentação técnica do ClinicOS; relatórios de auditoria interna; planos estratégicos e de negócio.

### 4.2.4. Sensível

Informação sujeita a regime de proteção reforçado, por envolver dados pessoais sensíveis ou cuja exposição indevida pode causar dano significativo aos titulares de dados ou grave violação legal.

**Exemplos:** dados pessoais de pacientes tratados por meio do ClinicOS, incluindo registros de prontuário eletrônico, históricos clínicos, resultados de exames e demais dados pessoais sensíveis de saúde, nos termos do art. 5º, inciso II, e do art. 11 da Lei nº 13.709/2018 (LGPD); credenciais de acesso privilegiado; chaves criptográficas.

## 4.3. Regras de Tratamento, Armazenamento e Descarte por Nível

Em conformidade com a ISO/IEC 27002:2022, controles 5.10 (Uso aceitável da informação e de outros ativos associados), 5.13 (Rotulagem da informação) e 5.14 (Transferência de informação), aplicam-se as seguintes regras a cada nível de classificação:

| Nível | Rotulagem | Armazenamento | Transmissão/Compartilhamento | Descarte |
|---|---|---|---|---|
| **Pública** | Dispensada | Sem restrições especiais | Livre, por quaisquer canais | Descarte comum, sem exigências especiais |
| **Interna** | Identificação como "Uso Interno" quando aplicável | Em ambientes corporativos, com acesso restrito a colaboradores | Restrita ao ambiente corporativo (e-mail institucional, sistemas internos); vedada a divulgação externa não autorizada | Descarte por meio de mecanismos que impeçam a recomposição de documentos físicos (ex.: fragmentação) |
| **Confidencial** | Identificação obrigatória como "Confidencial", em meio físico ou digital | Armazenamento em ambientes controlados, com criptografia em repouso e controle de acesso baseado em função | Transmissão exclusivamente por canais corporativos seguros e criptografados; vedado o envio para contas pessoais ou serviços de terceiros não homologados | Descarte seguro, com eliminação irreversível de mídias digitais e fragmentação de documentos físicos, mediante registro do procedimento |
| **Sensível** | Identificação obrigatória como "Sensível — Dado Pessoal de Saúde", com controles adicionais de rastreabilidade | Armazenamento segregado, com criptografia em repouso e em trânsito, controle de acesso por necessidade de conhecer e registro em log de auditoria (cf. ISO/IEC 27002:2022, controle 8.3) | Transmissão exclusivamente por canais criptografados e homologados pela área de Infraestrutura e TI, mediante autorização e registro; vedado qualquer compartilhamento que não decorra de finalidade legítima e amparada em base legal da LGPD | Descarte seguro e auditável, com eliminação criptográfica ou física irreversível, formalmente registrado e validado pelo Encarregado de Dados (DPO) |

## 4.4. Tratamento Especial para Dados Pessoais Sensíveis de Saúde

Em razão da natureza da operação da Conecta — processamento de dados pessoais de pacientes, inclusive dados sensíveis de saúde, por meio do ClinicOS —, a presente Política estabelece tratamento diferenciado e mais restritivo para essa categoria de informação, em conformidade com o art. 11 da Lei nº 13.709/2018 (LGPD), que condiciona o tratamento de dados pessoais sensíveis a hipóteses legais específicas, tais como o consentimento destacado do titular ou a tutela da saúde, em procedimento realizado por profissionais de saúde ou por entidades sanitárias.

Nesse sentido, ficam estabelecidas as seguintes diretrizes adicionais:

a) os dados pessoais sensíveis de saúde recebem, obrigatoriamente, classificação "Sensível", sendo vedado seu rebaixamento de nível sem deliberação formal do CSI e manifestação do DPO;

b) o acesso a esses dados é restrito aos colaboradores cuja atribuição funcional o exija, segundo o princípio da necessidade de conhecer, com autenticação multifator obrigatória e registro integral em log de auditoria, conforme já estabelecido na Tarefa C desta Política;

c) o tratamento desses dados observa, sempre que aplicável, criptografia de ponta a ponta, segregação lógica das demais bases de dados da empresa e mecanismos de anonimização ou pseudonimização em ambientes de desenvolvimento, teste e homologação do ClinicOS, de modo a reduzir a exposição de dados reais de pacientes; e

d) qualquer evento que envolva acesso indevido, perda, alteração ou divulgação não autorizada de dados pessoais sensíveis de saúde é tratado como incidente de segurança da informação de criticidade elevada, sujeito ao fluxo de gestão de incidentes e, quando cabível, ao procedimento de notificação à Autoridade Nacional de Proteção de Dados (ANPD), conforme detalhado na Tarefa E desta Política.

## 4.5. Responsabilidade pela Classificação

A classificação inicial da informação é de responsabilidade do colaborador ou da área que a produz ou recebe, cabendo à área de Infraestrutura e TI, em conjunto com o DPO, a validação da classificação atribuída a bases de dados e sistemas corporativos — em especial o ClinicOS — e a revisão periódica do esquema de classificação, em conformidade com o ciclo de melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI) previsto na ISO/IEC 27001:2022.

---

# 5. Tarefa E — Gestão de Incidentes e Notificação à ANPD

## 5.1. Disposições Gerais

A presente seção estabelece as diretrizes para a gestão de incidentes de segurança da informação na Conecta Serviços Digitais Ltda., supre a lacuna identificada na auditoria interna preliminar — ausência de processo documentado de gestão de incidentes e de notificação à Autoridade Nacional de Proteção de Dados (ANPD) — e estrutura-se segundo a lógica das funções DETECT (DE) e RESPOND (RS) do NIST Cybersecurity Framework (CSF) 2.0, em suas categorias "Adverse Event Analysis" e "Incident Management".

## 5.2. Definições

### 5.2.1. Incidente de segurança da informação

Para os fins desta Política, considera-se **incidente de segurança da informação** todo evento, confirmado ou suspeito, que comprometa ou ameace comprometer a confidencialidade, a integridade ou a disponibilidade dos ativos de informação da Conecta — incluindo, exemplificativamente: acessos não autorizados a sistemas ou bases de dados (em especial o ClinicOS); infecção por código malicioso; indisponibilidade de sistemas críticos por ataque ou falha; perda, furto ou extravio de dispositivos corporativos; e uso indevido de credenciais de acesso.

### 5.2.2. Violação de dados pessoais

Para os fins desta Política e em conformidade com a Lei nº 13.709/2018 (LGPD), considera-se **violação de dados pessoais** (incidente de segurança que afeta dados pessoais) todo incidente de segurança da informação que resulte, ou possa resultar, em destruição, perda, alteração, comunicação, vazamento ou acesso não autorizado, acidental ou ilícito, a dados pessoais — em particular dados pessoais sensíveis de saúde de pacientes tratados por meio do ClinicOS —, sob a guarda ou responsabilidade da Conecta, na qualidade de operadora ou controladora.

## 5.3. Fluxo de Tratamento de Incidentes

O processo de tratamento de incidentes de segurança da informação da Conecta observa as seguintes etapas, fundamentadas, respectivamente, nos controles 5.24 a 5.27 da ISO/IEC 27002:2022:

### 5.3.1. Planejamento e preparação (cf. ISO/IEC 27002:2022, controle 5.24)

A Conecta mantém plano formal de gestão de incidentes de segurança da informação, definindo previamente papéis, responsabilidades, canais de comunicação e procedimentos de resposta, os quais são periodicamente testados e atualizados pelo Comitê de Segurança da Informação (CSI), assegurando capacidade de resposta tempestiva e organizada diante de eventos adversos.

### 5.3.2. Registro do evento

Todo colaborador que identificar um evento suspeito ou um incidente de segurança da informação deve registrá-lo de imediato junto à área de Infraestrutura e TI ou por meio do canal formal de comunicação de incidentes estabelecido pela Conecta, descrevendo, na medida do possível, a natureza do evento, os sistemas e informações potencialmente afetados e o momento de sua identificação.

### 5.3.3. Avaliação e classificação (cf. ISO/IEC 27002:2022, controle 5.25)

O evento registrado é avaliado pelo CSI — com apoio da área de Infraestrutura e TI e do Encarregado de Dados (DPO), quando houver indício de envolvimento de dados pessoais — quanto à sua natureza, abrangência, criticidade e potencial impacto sobre os ativos de informação e sobre os titulares de dados pessoais, no prazo máximo de 24 (vinte e quatro) horas a contar do registro, sendo classificado em níveis de severidade (baixa, média, alta ou crítica) que orientam a intensidade e a urgência da resposta.

### 5.3.4. Comunicação interna

Confirmada a ocorrência de incidente, o CSI promove a comunicação interna às áreas e aos gestores impactados, à Diretoria — nos casos de criticidade alta ou crítica — e ao DPO, sempre que houver possibilidade de envolvimento de dados pessoais, assegurando-se o registro formal de todas as comunicações realizadas.

### 5.3.5. Resposta ao incidente (cf. ISO/IEC 27002:2022, controle 5.26)

A área de Infraestrutura e TI, sob coordenação do CSI, executa as ações de contenção (isolamento de sistemas ou contas comprometidas), erradicação (remoção da causa do incidente) e recuperação (restabelecimento da operação normal, inclusive por meio de procedimentos de *backup* e restauração, quando aplicável), em conformidade com a função RESPOND do NIST CSF 2.0, registrando-se todas as ações adotadas e seus respectivos responsáveis e horários.

### 5.3.6. Avaliação de impacto sobre dados pessoais e decisão sobre notificação

Sempre que o incidente envolver, ainda que potencialmente, dados pessoais — em especial dados pessoais sensíveis de saúde —, o DPO avalia, em conjunto com o CSI, a existência de risco ou de dano relevante aos titulares, decidindo motivadamente sobre a necessidade de notificação à ANPD e aos titulares afetados, nos termos do art. 48 da LGPD.

### 5.3.7. Notificação à ANPD e aos titulares (cf. art. 48 da LGPD)

Constatada a ocorrência de incidente de segurança que possa acarretar risco ou dano relevante aos titulares de dados pessoais, o DPO comunica o fato à ANPD e aos titulares afetados em **prazo razoável**, recomendando-se, como parâmetro de boa prática e de diligência — à luz do princípio da prevenção (art. 6º, VIII, da LGPD) —, prazo não superior a **2 (dois) dias úteis** a contar da confirmação do incidente, observadas as orientações complementares eventualmente expedidas pela ANPD.

A comunicação contempla, no mínimo, em conformidade com o art. 48, §1º, da LGPD:

a) a descrição da natureza dos dados pessoais afetados;
b) as informações sobre os titulares envolvidos;
c) a indicação das medidas técnicas e de segurança utilizadas para a proteção dos dados, observados os segredos comercial e industrial;
d) os riscos relacionados ao incidente;
e) os motivos da eventual demora na comunicação, quando for o caso; e
f) as medidas que foram ou que serão adotadas para reverter ou mitigar os efeitos do prejuízo.

### 5.3.8. Encerramento, registro e aprendizado pós-incidente (cf. ISO/IEC 27002:2022, controle 5.27)

Encerrado o incidente, o CSI elabora relatório de encerramento e de lições aprendidas, contendo a descrição do evento, as ações adotadas, os prazos observados, os impactos verificados e as recomendações de melhoria. Com base nesse relatório, são atualizados os controles, os procedimentos e, quando necessário, a presente Política, em consonância com o ciclo de melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI) previsto na ISO/IEC 27001:2022, assegurando-se que os incidentes constituam oportunidade de fortalecimento da postura de segurança da Conecta.

## 5.4. Papel do Encarregado de Dados (DPO) no Processo de Gestão de Incidentes

O DPO exerce papel central e transversal na gestão de incidentes que envolvam, ainda que potencialmente, dados pessoais, competindo-lhe, em especial:

a) integrar a avaliação inicial do incidente, auxiliando na identificação de eventual envolvimento de dados pessoais e na análise dos riscos aos titulares;

b) decidir, em conjunto com o CSI, sobre a necessidade e a oportunidade da comunicação à ANPD e aos titulares, bem como sobre o conteúdo dessa comunicação, nos termos do art. 48 da LGPD;

c) atuar como canal de comunicação com a ANPD e com os titulares de dados afetados durante todo o processo; e

d) acompanhar a implementação das medidas corretivas e preventivas decorrentes do incidente, com vistas à conformidade contínua com a LGPD.

## 5.5. Fluxograma Simplificado do Processo de Tratamento de Incidentes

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

# 6. Tarefa F — Conscientização e Treinamento

## 6.1. Objetivo e Público-Alvo do Programa

A Conecta Serviços Digitais Ltda. institui o Programa de Conscientização e Treinamento em Segurança da Informação, com o objetivo de desenvolver, manter e fortalecer, de forma contínua, a cultura organizacional de proteção da informação e de proteção de dados pessoais, reduzindo a exposição da empresa a riscos decorrentes de erro humano, falhas de procedimento e ataques de engenharia social — fator agravado pela ausência, identificada na auditoria interna preliminar, de programa formal de conscientização.

O programa é estruturado em conformidade com a ISO/IEC 27002:2022, controle 6.3 (Conscientização, educação e treinamento em segurança da informação), e concretiza, no contexto da Conecta, a categoria "Awareness and Training" da função PROTECT (PR) do NIST Cybersecurity Framework (CSF) 2.0, que estabelece a capacitação dos colaboradores como medida preventiva essencial à postura de segurança da organização.

O público-alvo do programa compreende:

a) **todos os colaboradores da Conecta**, de todos os departamentos — Desenvolvimento de Software, Infraestrutura e TI, Suporte ao Cliente, Comercial, Financeiro e Administrativo —, independentemente do cargo ou do nível hierárquico;

b) **colaboradores em regime de trabalho remoto**, para os quais o programa contempla módulos específicos relacionados aos riscos do ambiente externo às instalações da empresa; e

c) **novos colaboradores**, que participam de módulo introdutório obrigatório como parte do processo de integração (*onboarding*), antes ou imediatamente após a concessão de seus primeiros acessos a sistemas corporativos.

## 6.2. Temas Obrigatórios

Em conformidade com o controle 6.3 da ISO/IEC 27002:2022 e com a categoria de Conscientização e Capacitação da função PROTECT do NIST CSF 2.0, o programa aborda, no mínimo, os seguintes temas, todos diretamente relacionados aos riscos identificados no diagnóstico da Conecta:

**1. Política de senhas e autenticação multifator (MFA)** — capacitação dos colaboradores quanto à criação e à proteção de credenciais seguras e à correta utilização dos mecanismos de autenticação multifator exigidos para acesso a sistemas corporativos e a dados de pacientes (cf. ISO/IEC 27002:2022, controle 8.5).

**2. Identificação de phishing e engenharia social** — desenvolvimento da capacidade dos colaboradores de reconhecer tentativas de fraude eletrônica, mensagens fraudulentas e técnicas de manipulação que visem à obtenção indevida de credenciais ou de informações sensíveis (cf. ISO/IEC 27002:2022, controle 6.3; NIST CSF 2.0 — função PROTECT).

**3. Tratamento de dados pessoais e de dados pessoais sensíveis de saúde** — orientação quanto às obrigações legais decorrentes da Lei nº 13.709/2018 (LGPD), com ênfase no regime diferenciado aplicável aos dados de saúde dos pacientes do ClinicOS, em especial os arts. 11 e 46 da LGPD, e nas consequências do tratamento inadequado dessas informações.

**4. Boas práticas em trabalho remoto e uso de VPN** — capacitação dos colaboradores em regime remoto quanto à utilização correta da VPN corporativa, à proteção de equipamentos e redes domésticas e à vedação ao uso de redes públicas não protegidas para acesso a sistemas da Conecta (cf. ISO/IEC 27002:2022, controles 6.7 e 8.20).

**5. Identificação e comunicação de incidentes de segurança da informação** — orientação quanto à definição de incidente de segurança e de violação de dados pessoais, aos canais formais de registro e comunicação, e à importância da comunicação tempestiva para a efetividade do processo de resposta (cf. ISO/IEC 27002:2022, controle 5.24; NIST CSF 2.0 — função DETECT).

A definição do conteúdo programático de cada tema observa, ainda, as responsabilidades específicas atribuídas a cada papel na Tarefa B desta Política, assegurando-se a coerência entre o que é exigido de cada colaborador e o que lhe é ensinado.

## 6.3. Frequência Mínima e Forma de Registro da Participação

### 6.3.1. Frequência

O programa observa a seguinte periodicidade mínima:

a) **módulo introdutório obrigatório**, no momento da admissão (*onboarding*), para todos os novos colaboradores, antes ou imediatamente após a concessão de seus primeiros acessos a sistemas corporativos;

b) **reciclagem geral anual**, obrigatória para todos os colaboradores, contemplando, no mínimo, os cinco temas estabelecidos nesta seção; e

c) **capacitações extraordinárias**, sempre que: (i) forem identificadas mudanças relevantes nos riscos, nos sistemas ou na legislação aplicável; (ii) o CSI, com base em relatório de lições aprendidas decorrente de incidente de segurança da informação (cf. ISO/IEC 27002:2022, controle 5.27), identificar a necessidade de reforço em determinado tema; ou (iii) forem identificadas, em avaliações periódicas, lacunas relevantes de conhecimento entre os colaboradores.

### 6.3.2. Registro da participação

A participação dos colaboradores no programa é formalmente registrada e mantida sob a guarda da área responsável pela gestão de pessoas, em conjunto com a área de Infraestrutura e TI, contemplando, no mínimo:

a) identificação do colaborador e do departamento a que pertence;
b) tema(s) e módulo(s) cursados, com data de realização;
c) resultado de eventual avaliação de aproveitamento, quando aplicável; e
d) registro de eventuais pendências e do respectivo prazo para regularização.

Os registros de participação são periodicamente reportados ao Comitê de Segurança da Informação (CSI), que os utiliza como indicador de efetividade do programa e como subsídio para o planejamento de capacitações futuras, em conformidade com o ciclo de melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI) previsto na ISO/IEC 27001:2022.

A não participação injustificada nas atividades obrigatórias do programa sujeita o colaborador às medidas cabíveis, nos termos das disposições desta Política relativas a penalidades por descumprimento e dos respectivos termos de contratação (cf. ISO/IEC 27002:2022, controle 6.2).

---

# 7. Tarefa G — Justificativa Normativa Consolidada

## 7.1. Tabela-Resumo de Mapeamento Normativo da PSI

A tabela a seguir mapeia cada seção da Política de Segurança da Informação da Conecta Serviços Digitais Ltda. às normas e aos dispositivos legais que a fundamentam, em conformidade com a ISO/IEC 27001:2022, a ISO/IEC 27002:2022, o NIST Cybersecurity Framework (CSF) 2.0 e a Lei nº 13.709/2018 (LGPD). Em cada seção constam, no mínimo, dois controles da ISO/IEC 27002:2022 e uma função do NIST CSF 2.0, conforme exigido.

| Seção da PSI | Norma/Dispositivo | Trecho ou Controle Específico |
|---|---|---|
| **A — Declaração de Política e Objetivos** | ISO/IEC 27001:2022 | Seção 5.2 — Política (estabelecimento e aprovação da PSI pela alta direção) |
| A — Declaração de Política e Objetivos | ISO/IEC 27002:2022 | Controle 5.1 — Políticas de segurança da informação |
| A — Declaração de Política e Objetivos | NIST CSF 2.0 | Função GOVERN (GV) — categoria "Organizational Context" |
| A — Declaração de Política e Objetivos | LGPD | Arts. 6º (princípios), 5º, II e 11 (dados sensíveis), 46 (medidas de segurança) e 50 (governança e boas práticas) |
| **B — Papéis e Responsabilidades** | ISO/IEC 27002:2022 | Controle 5.2 — Papéis e responsabilidades pela segurança da informação |
| B — Papéis e Responsabilidades | ISO/IEC 27002:2022 | Controle 6.2 — Termos e condições de contratação |
| B — Papéis e Responsabilidades | ISO/IEC 27002:2022 | Controle 6.6 — Acordos de confidencialidade ou não divulgação |
| B — Papéis e Responsabilidades | NIST CSF 2.0 | Função GOVERN (GV) — categoria "Roles, Responsibilities, and Authorities" |
| B — Papéis e Responsabilidades | LGPD | Art. 41, *caput* e §§1º e 2º, incisos I a IV (designação e atribuições do Encarregado/DPO) |
| **C — Diretrizes de Controle de Acesso** | ISO/IEC 27002:2022 | Controles 5.3 (Segregação de funções) e 8.2 (Direitos de acesso privilegiado) |
| C — Diretrizes de Controle de Acesso | ISO/IEC 27002:2022 | Controle 8.5 — Autenticação segura (política de senhas e MFA) |
| C — Diretrizes de Controle de Acesso | ISO/IEC 27002:2022 | Controles 6.7 (Trabalho remoto) e 8.20 (Segurança de redes) |
| C — Diretrizes de Controle de Acesso | ISO/IEC 27002:2022 | Controles 8.3 (Restrição de acesso à informação) e 6.5 (Responsabilidades após o encerramento ou mudança da contratação) |
| C — Diretrizes de Controle de Acesso | NIST CSF 2.0 | Função PROTECT (PR) — categoria "Identity Management, Authentication, and Access Control" |
| C — Diretrizes de Controle de Acesso | LGPD | Art. 46, *caput* e §1º (medidas técnicas e administrativas de segurança) |
| **D — Classificação e Tratamento da Informação** | ISO/IEC 27002:2022 | Controle 5.9 — Inventário de informações e outros ativos associados |
| D — Classificação e Tratamento da Informação | ISO/IEC 27002:2022 | Controle 5.12 — Classificação da informação |
| D — Classificação e Tratamento da Informação | ISO/IEC 27002:2022 | Controles 5.10 (Uso aceitável), 5.13 (Rotulagem) e 5.14 (Transferência da informação) |
| D — Classificação e Tratamento da Informação | NIST CSF 2.0 | Função IDENTIFY (ID) — categoria "Asset Management" |
| D — Classificação e Tratamento da Informação | LGPD | Arts. 5º, II (definição de dado pessoal sensível) e 11 (tratamento de dados sensíveis de saúde) |
| **E — Gestão de Incidentes e Notificação à ANPD** | ISO/IEC 27002:2022 | Controles 5.24 (Planejamento e preparação) e 5.25 (Avaliação e decisão sobre eventos) |
| E — Gestão de Incidentes e Notificação à ANPD | ISO/IEC 27002:2022 | Controles 5.26 (Resposta a incidentes) e 5.27 (Aprendizado com incidentes) |
| E — Gestão de Incidentes e Notificação à ANPD | NIST CSF 2.0 | Funções DETECT (DE) e RESPOND (RS) — categorias "Adverse Event Analysis" e "Incident Management" |
| E — Gestão de Incidentes e Notificação à ANPD | LGPD | Art. 48, *caput* e §1º, incisos I a VI (notificação à ANPD e aos titulares) |
| **F — Conscientização e Treinamento** | ISO/IEC 27002:2022 | Controle 6.3 — Conscientização, educação e treinamento em segurança da informação |
| F — Conscientização e Treinamento | ISO/IEC 27002:2022 | Controle 6.2 — Termos e condições de contratação (consequências por não participação) |
| F — Conscientização e Treinamento | ISO/IEC 27002:2022 (referências cruzadas dos temas) | Controles 8.5, 6.7, 8.20 e 5.24 (conteúdo dos temas obrigatórios do programa) |
| F — Conscientização e Treinamento | NIST CSF 2.0 | Função PROTECT (PR) — categoria "Awareness and Training" |
| F — Conscientização e Treinamento | LGPD | Arts. 11 e 46 (capacitação sobre tratamento de dados pessoais sensíveis de saúde) |

## 7.2. Síntese da Cobertura Normativa

A elaboração da presente Política observou, de forma transversal e consistente, as quatro referências normativas exigidas:

- **ISO/IEC 27001:2022** — utilizada como base para os requisitos de estabelecimento, aprovação, comunicação e revisão periódica da política (Seção 5.2), bem como para o ciclo de melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI), citado de forma recorrente nas seções B, D, E e F.
- **ISO/IEC 27002:2022** — utilizada como base para a seleção e a justificativa de, no mínimo, dois controles técnicos e organizacionais por seção, totalizando a referência a 19 controles distintos ao longo da PSI (5.1, 5.2, 5.3, 5.9, 5.10, 5.12, 5.13, 5.14, 5.24, 5.25, 5.26, 5.27, 6.2, 6.3, 6.5, 6.6, 6.7, 8.2, 8.3, 8.5 e 8.20).
- **NIST Cybersecurity Framework 2.0** — todas as seis funções do framework (GOVERN, IDENTIFY, PROTECT, DETECT, RESPOND e RECOVER) foram referenciadas, com pelo menos uma função citada e justificada por seção, assegurando que a estrutura da PSI espelhe a lógica do CSF 2.0.
- **Lei nº 13.709/2018 (LGPD)** — referenciada por meio de artigos específicos (5º, 6º, 11, 41, 46, 48 e 50), com ênfase no regime diferenciado aplicável aos dados pessoais sensíveis de saúde, na atuação do Encarregado de Dados (DPO) e no procedimento de notificação de incidentes à ANPD.

---

# 8. Disposições Finais — Penalidades e Vigência

## 8.1. Penalidades por Descumprimento

O descumprimento, total ou parcial, das diretrizes estabelecidas na presente Política de Segurança da Informação constitui infração às obrigações assumidas no âmbito da relação de trabalho ou de prestação de serviços, sujeitando o responsável às medidas disciplinares e legais cabíveis, em conformidade com a ISO/IEC 27002:2022, controle 6.4 (Processo disciplinar), e com os termos e condições de contratação previstos no controle 6.2 da mesma norma, referenciado na Tarefa B desta Política.

Ficam estabelecidas as seguintes diretrizes para a apuração e a aplicação de penalidades:

a) toda suspeita de descumprimento desta Política é apurada por meio de processo disciplinar formal, conduzido com observância do contraditório e da ampla defesa, e instruído com o apoio do Comitê de Segurança da Informação (CSI) e, quando envolver dados pessoais, do Encarregado de Dados (DPO);

b) as penalidades aplicáveis são graduadas conforme a gravidade da conduta, a reincidência e o impacto causado aos ativos de informação, aos titulares de dados pessoais ou à operação da Conecta, podendo compreender, isolada ou cumulativamente: advertência formal, suspensão, restrição ou revogação de acessos a sistemas e informações, e demais medidas previstas na legislação trabalhista e nos termos de contratação aplicáveis, sem prejuízo das sanções civis, administrativas e penais cabíveis, inclusive aquelas previstas na Lei nº 13.709/2018 (LGPD) em caso de violação de dados pessoais decorrente de conduta dolosa ou de negligência grave;

c) a apuração e a aplicação de penalidades observam, em qualquer hipótese, os princípios da proporcionalidade e da razoabilidade, bem como o sigilo necessário à proteção dos envolvidos; e

d) os casos apurados são registrados e considerados, juntamente com os relatórios de incidentes (cf. Tarefa E desta Política) e os registros de participação no programa de conscientização (cf. Tarefa F desta Política), como insumo para a revisão periódica desta Política e para o aprimoramento contínuo da cultura de segurança da informação da Conecta.

## 8.2. Vigência

A presente Política de Segurança da Informação entra em vigor na data de sua aprovação formal pela Diretoria da Conecta Serviços Digitais Ltda., conforme registro de aprovação constante do controle de versões do documento, e permanece vigente por prazo indeterminado, observadas as seguintes condições:

a) esta Política substitui, a partir de sua entrada em vigor, quaisquer diretrizes ou orientações informais de segurança da informação eventualmente praticadas anteriormente pela Conecta, suprindo a lacuna identificada no diagnóstico organizacional quanto à ausência de política formal documentada;

b) a vigência desta Política condiciona-se à sua revisão periódica — anual ou extraordinária —, nos termos e critérios estabelecidos na Tarefa A desta Política (Seção 1.6 — Revisão Periódica), de modo a assegurar sua atualidade e sua aderência ao ambiente de riscos, à infraestrutura tecnológica e à legislação aplicável; e

c) eventuais alterações de conteúdo serão objeto de nova aprovação formal pela Diretoria, com data de vigência própria, indicação das alterações promovidas e preservação do histórico de versões anteriores, em conformidade com o ciclo de melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI) previsto na ISO/IEC 27001:2022.

---

*Documento elaborado como parte da Política de Segurança da Informação da Conecta Serviços Digitais Ltda., em conformidade com a ISO/IEC 27001:2022 (ciclo de melhoria contínua do SGSI), a ISO/IEC 27002:2022 (controles 6.2 e 6.4) e a Lei nº 13.709/2018 (LGPD).*

---

# Referências Normativas

- ISO/IEC 27001:2022 — *Information security, cybersecurity and privacy protection — Information security management systems — Requirements.*
- ISO/IEC 27002:2022 — *Information security, cybersecurity and privacy protection — Information security controls.*
- NIST Cybersecurity Framework 2.0 (fev. 2024). Disponível em: https://doi.org/10.6028/NIST.CSWP.29
- BRASIL. Lei nº 13.709, de 14 de agosto de 2018 — Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Presidência da República, 2018.
- ABNT NBR ISO/IEC 27001:2023 — Versão brasileira da norma internacional.
