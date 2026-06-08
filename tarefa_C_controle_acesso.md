# Tarefa C — Diretrizes de Controle de Acesso

## 1. Disposições Gerais

A presente seção estabelece as diretrizes de controle de acesso aos sistemas, redes e informações da Conecta Serviços Digitais Ltda., elaboradas em resposta direta aos riscos identificados na auditoria interna preliminar — em especial a ausência de controles formalizados de acesso a dados de pacientes e o uso de redes domésticas sem políticas de segurança por parte de colaboradores remotos. As diretrizes aqui descritas estão em conformidade com a categoria "Identity Management, Authentication, and Access Control" da função PROTECT (PR) do NIST Cybersecurity Framework (CSF) 2.0.

## 2. Princípio do Menor Privilégio e Separação de Funções

a) O acesso a sistemas, redes e informações da Conecta é concedido segundo o princípio do menor privilégio, ou seja, restrito ao mínimo necessário para o exercício das atribuições de cada função, em conformidade com a ISO/IEC 27002:2022, controle 8.2 (Direitos de acesso privilegiado).

b) É vedada a concentração, em um único colaborador, de atribuições incompatíveis entre si — em especial entre as funções de desenvolvimento de *software* e de administração de ambientes de produção do sistema ClinicOS —, em observância ao princípio da segregação de funções estabelecido na ISO/IEC 27002:2022, controle 5.3.

c) Os direitos de acesso privilegiado (administradores de sistemas, bancos de dados e infraestrutura em nuvem) são formalmente solicitados, aprovados pelo gestor responsável e pela área de Infraestrutura e TI, documentados e revisados, no mínimo, semestralmente pelo Comitê de Segurança da Informação (CSI).

## 3. Requisitos de Autenticação

a) O acesso a todos os sistemas corporativos da Conecta — incluindo o ClinicOS, os ambientes em nuvem AWS, os servidores *on-premise* e as estações de trabalho — exige autenticação por meio de credenciais individuais e intransferíveis, sendo vedado o uso de contas compartilhadas, em conformidade com a ISO/IEC 27002:2022, controle 8.5 (Autenticação segura).

b) A política de senhas corporativas observa, no mínimo, os seguintes requisitos: (i) comprimento mínimo de 12 caracteres, com combinação de letras maiúsculas, minúsculas, números e caracteres especiais; (ii) vedação ao reaproveitamento das últimas senhas utilizadas; e (iii) alteração obrigatória em caso de suspeita de comprometimento.

c) É obrigatória a utilização de autenticação multifator (MFA) para: (i) acessos remotos à rede corporativa; (ii) acessos privilegiados a sistemas, bancos de dados e infraestrutura em nuvem; e (iii) acessos a sistemas que processem dados pessoais sensíveis de saúde, incluindo o ClinicOS.

## 4. Controle de Acesso Remoto via VPN

Considerando que parte da equipe de desenvolvimento e de suporte da Conecta atua em regime de trabalho remoto, e em resposta ao risco identificado de utilização de redes domésticas sem políticas de segurança, ficam estabelecidos os seguintes requisitos mínimos, em conformidade com a ISO/IEC 27002:2022, controles 6.7 (Trabalho remoto) e 8.20 (Segurança de redes):

a) o acesso aos sistemas e às redes corporativas a partir de localidades externas às instalações da Conecta é realizado exclusivamente por meio de VPN corporativa, com tráfego protegido por criptografia, sendo vedado o acesso direto a sistemas internos por outros meios;

b) é vedada a utilização de redes públicas não protegidas (por exemplo, redes Wi-Fi abertas em locais públicos) para o acesso a sistemas ou dados da Conecta, salvo quando associada ao uso da VPN corporativa;

c) os colaboradores em regime remoto devem adotar medidas mínimas de proteção em sua rede doméstica, incluindo a alteração de credenciais padrão de equipamentos de rede (roteadores) e a manutenção de sistemas operacionais e aplicativos atualizados; e

d) os dispositivos utilizados para acesso remoto — corporativos ou, quando expressamente autorizados, pessoais — devem possuir solução de proteção contra ameaças (*antivírus*/EDR) ativa e atualizada, sob pena de bloqueio automático do acesso à rede corporativa.

## 5. Acesso a Dados Pessoais de Pacientes

Em razão da natureza sensível dos dados de saúde processados pelo ClinicOS, ficam estabelecidas as seguintes diretrizes específicas, fundamentadas no art. 46 da Lei nº 13.709/2018 (LGPD) e na ISO/IEC 27002:2022, controle 8.3 (Restrição de acesso à informação):

a) o acesso a registros de prontuário eletrônico e demais dados pessoais de pacientes é restrito exclusivamente aos colaboradores cuja atribuição funcional o exija, segundo o princípio da necessidade de conhecer (*need-to-know*);

b) todo acesso a dados pessoais de pacientes é registrado em log de auditoria, contendo, no mínimo, a identificação do usuário, a data e a hora do acesso e a operação realizada, de modo a permitir a rastreabilidade exigida pelo art. 46 da LGPD;

c) os registros de auditoria de acesso são preservados pelo prazo mínimo definido em norma complementar desta Política e periodicamente revisados pela área de Infraestrutura e TI, com apoio do Encarregado de Dados (DPO); e

d) é vedado o acesso a dados pessoais de pacientes para finalidades diversas das estritamente relacionadas à prestação dos serviços contratados pelos clientes da Conecta, sob pena de apuração disciplinar e das sanções legais cabíveis.

## 6. Revogação de Acessos em Caso de Desligamento ou Mudança de Função

Em conformidade com a ISO/IEC 27002:2022, controle 6.5 (Responsabilidades após o encerramento ou mudança da contratação):

a) o setor de Recursos Humanos — ou equivalente administrativo — comunica formal e imediatamente à área de Infraestrutura e TI todo desligamento, afastamento ou mudança de função de colaborador;

b) a área de Infraestrutura e TI procede à revogação de todos os acessos lógicos (sistemas, redes, VPN, contas de e-mail corporativo, ambientes em nuvem) e, quando aplicável, físicos do colaborador desligado, em prazo não superior a 24 (vinte e quatro) horas a contar da comunicação formal;

c) em caso de mudança de função, os acessos do colaborador são revisados e ajustados de modo a refletir, exclusivamente, as necessidades da nova atribuição, sendo revogados os acessos anteriormente concedidos que não mais se justifiquem; e

d) a revogação de acessos é formalmente registrada e está sujeita à verificação periódica pelo CSI, como parte do processo de revisão de direitos de acesso previsto no controle 8.2 da ISO/IEC 27002:2022.

---

*Documento elaborado como parte da Política de Segurança da Informação da Conecta Serviços Digitais Ltda., em conformidade com a ISO/IEC 27002:2022 (controles 5.3, 6.5, 6.7, 8.2, 8.3, 8.5 e 8.20), o NIST Cybersecurity Framework 2.0 (função PROTECT) e o art. 46 da Lei nº 13.709/2018 (LGPD).*
