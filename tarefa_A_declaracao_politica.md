# Tarefa A — Declaração de Política e Objetivos

## 1. Declaração de Compromisso da Direção

A Diretoria da Conecta Serviços Digitais Ltda. ("Conecta") estabelece, aprova e formaliza a presente Política de Segurança da Informação (PSI), reconhecendo a informação como ativo estratégico e essencial à continuidade das operações da empresa, à confiança de seus aproximadamente 280 clientes e à proteção dos dados pessoais — inclusive dados pessoais sensíveis de saúde — tratados por meio do sistema ClinicOS.

Em atendimento ao requisito de estabelecimento de política previsto na ISO/IEC 27001:2022, Seção 5.2, a alta direção da Conecta declara seu compromisso formal com a segurança da informação, comprometendo-se a:

a) prover os recursos humanos, financeiros e tecnológicos necessários à implementação, manutenção e melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI);

b) assegurar que esta Política seja comunicada, compreendida e aplicada por todos os colaboradores, gestores, prestadores de serviço e demais partes interessadas que tenham acesso aos ativos de informação da Conecta, inclusive aqueles em regime de trabalho remoto;

c) assegurar que os objetivos de segurança da informação sejam estabelecidos, monitorados e alinhados aos objetivos estratégicos do negócio; e

d) promover cultura organizacional orientada à proteção da informação, em consonância com a função GOVERN (GV) do NIST Cybersecurity Framework (CSF) 2.0, que estabelece a governança de cibersegurança como base para todas as demais funções do framework (Identify, Protect, Detect, Respond e Recover).

## 2. Objetivos Gerais de Segurança da Informação

A presente Política tem por objetivo estabelecer as diretrizes gerais que orientam a proteção dos ativos de informação da Conecta, estruturadas com base na tríade Confidencialidade, Integridade e Disponibilidade (CID), a saber:

**Confidencialidade** — garantir que as informações da Conecta, em especial os dados pessoais e os dados pessoais sensíveis de saúde processados pelo ClinicOS, sejam acessíveis exclusivamente a pessoas devidamente autorizadas, observando-se o princípio do menor privilégio e da necessidade de conhecer (cf. ISO/IEC 27002:2022, controles 5.3 e 8.3).

**Integridade** — assegurar a exatidão, completude e confiabilidade das informações e dos métodos de processamento, prevenindo alterações indevidas, acidentais ou maliciosas em prontuários eletrônicos, registros financeiros e demais bases de dados corporativas.

**Disponibilidade** — garantir que as informações e os recursos de tecnologia da informação estejam acessíveis e utilizáveis sempre que demandados pelos processos de negócio e pelos clientes da Conecta, inclusive por meio de rotinas formalizadas de backup e testes periódicos de restauração.

A consecução desses objetivos será orientada pelas funções estruturantes do NIST CSF 2.0 — Govern, Identify, Protect, Detect, Respond e Recover —, que fundamentam, respectivamente, a governança da segurança, o mapeamento de riscos e ativos, a implementação de controles preventivos, a capacidade de detecção de eventos adversos, a resposta a incidentes e a recuperação da operação.

## 3. Alinhamento com Requisitos Legais — LGPD

A Conecta declara que a presente Política observa os princípios e obrigações estabelecidos pela Lei nº 13.709/2018 — Lei Geral de Proteção de Dados Pessoais (LGPD), em especial:

a) os princípios da finalidade, adequação, necessidade, segurança, prevenção e responsabilização, previstos no art. 6º, incisos I, II, III, VII, VIII e X, da LGPD, os quais permeiam todas as diretrizes desta Política;

b) o regime jurídico diferenciado e mais restritivo aplicável aos dados pessoais sensíveis, especialmente os dados referentes à saúde dos pacientes atendidos por meio do ClinicOS, nos termos do art. 5º, inciso II, e do art. 11 da LGPD;

c) a obrigação de adoção de medidas de segurança técnicas e administrativas aptas a proteger os dados pessoais de acessos não autorizados e de situações acidentais ou ilícitas de destruição, perda, alteração, comunicação ou difusão, conforme art. 46 da LGPD; e

d) o incentivo à adoção de boas práticas e de governança que estabeleçam regras de boa conduta, procedimentos de tratamento de incidentes e mecanismos de supervisão interna, conforme art. 50 da LGPD.

## 4. Escopo de Aplicação

Esta Política aplica-se de forma integral e obrigatória:

a) **a todos os colaboradores da Conecta**, independentemente do departamento — Desenvolvimento de Software, Infraestrutura e TI, Suporte ao Cliente, Comercial, Financeiro e Administrativo —, incluindo aqueles que atuam em regime de trabalho remoto;

b) **a todos os sistemas, processos e ativos de informação** da Conecta, incluindo, exemplificativamente: o sistema ClinicOS e suas bases de dados (dados pessoais, dados pessoais sensíveis de saúde, registros de prontuário eletrônico e dados financeiros); a infraestrutura em nuvem hospedada na AWS; os servidores físicos *on-premise* utilizados para backup e sistemas legados; as estações de trabalho com sistema operacional Windows 11; os dispositivos móveis corporativos; e os canais de acesso remoto via VPN;

c) **a terceiros, fornecedores e prestadores de serviço** que, em razão de relação contratual com a Conecta, tenham acesso a ativos de informação ou a dados pessoais sob responsabilidade da empresa, nos limites estabelecidos em instrumentos contratuais específicos.

## 5. Estrutura Normativa de Referência

A presente Política é fundamentada nas seguintes normas e dispositivos legais, que fornecem a base técnica e jurídica para as diretrizes específicas detalhadas nas seções subsequentes desta PSI:

- **ISO/IEC 27001:2022** — utilizada como referência para os requisitos de estabelecimento, implementação, manutenção e melhoria contínua do SGSI;
- **ISO/IEC 27002:2022** — utilizada como referência para a seleção e a implementação dos controles técnicos e organizacionais de segurança da informação;
- **NIST Cybersecurity Framework (CSF) 2.0** — utilizado como estrutura de referência para a organização das funções de cibersegurança (Govern, Identify, Protect, Detect, Respond e Recover); e
- **Lei nº 13.709/2018 (LGPD)** — utilizada como referência para os requisitos legais relativos à proteção e ao tratamento de dados pessoais.

## 6. Revisão Periódica

A presente Política será formalmente revisada pelo Comitê de Segurança da Informação (CSI) e submetida à aprovação da Diretoria:

a) **anualmente**, como parte do ciclo de melhoria contínua do SGSI, em atendimento ao princípio de revisão periódica estabelecido pela ISO/IEC 27001:2022; e

b) **extraordinariamente**, sempre que ocorrerem alterações relevantes no ambiente de negócio, na infraestrutura tecnológica, na legislação aplicável (incluindo eventuais atualizações da LGPD ou orientações da Autoridade Nacional de Proteção de Dados — ANPD) ou em decorrência de incidentes de segurança da informação que demandem revisão de diretrizes ou controles.

Toda revisão será registrada, datada e formalmente aprovada, assegurando-se o controle de versões e a rastreabilidade das alterações realizadas.

---

*Documento elaborado como parte da Política de Segurança da Informação da Conecta Serviços Digitais Ltda., em conformidade com a ISO/IEC 27001:2022 (Seção 5.2), a ISO/IEC 27002:2022, o NIST Cybersecurity Framework 2.0 e a Lei nº 13.709/2018 (LGPD).*
