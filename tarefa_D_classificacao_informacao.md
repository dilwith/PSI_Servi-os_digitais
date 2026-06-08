# Tarefa D — Classificação e Tratamento da Informação

## 1. Disposições Gerais

A presente seção estabelece o esquema de classificação da informação adotado pela Conecta Serviços Digitais Ltda., com o objetivo de assegurar que cada ativo de informação receba o nível de proteção compatível com seu valor, sua confidencialidade e as exigências legais aplicáveis — em especial em razão da natureza do negócio, que envolve o processamento de dados pessoais, dados pessoais sensíveis de saúde e registros de prontuário eletrônico por meio do sistema ClinicOS.

O esquema de classificação ora estabelecido está em conformidade com a categoria "Asset Management" da função IDENTIFY (ID) do NIST Cybersecurity Framework (CSF) 2.0, que orienta a identificação, o inventário e a classificação dos ativos organizacionais segundo seu grau de criticidade, e pressupõe a manutenção de inventário atualizado dos ativos de informação, conforme a ISO/IEC 27002:2022, controle 5.9 (Inventário de informações e outros ativos associados).

## 2. Níveis de Classificação

A informação produzida, recebida, armazenada ou transmitida pela Conecta é classificada, em conformidade com a ISO/IEC 27002:2022, controle 5.12 (Classificação da informação), em quatro níveis, descritos a seguir:

### 2.1 Pública

Informação cuja divulgação não acarreta qualquer risco à Conecta, a seus clientes ou aos titulares de dados pessoais, podendo ser livremente acessada por qualquer pessoa, interna ou externa à organização.

**Exemplos:** materiais institucionais e de marketing; conteúdo do sítio eletrônico corporativo; comunicados de imprensa; vagas de emprego divulgadas publicamente.

### 2.2 Interna

Informação destinada à circulação entre colaboradores da Conecta, cuja divulgação externa não autorizada pode causar transtornos operacionais ou prejuízo de imagem, ainda que de baixo impacto.

**Exemplos:** comunicados internos; organogramas e ramais; procedimentos operacionais não sensíveis; atas de reuniões administrativas de rotina.

### 2.3 Confidencial

Informação cujo acesso não autorizado pode causar prejuízo financeiro, operacional, concorrencial ou reputacional relevante à Conecta ou a seus clientes.

**Exemplos:** contratos com clientes e fornecedores; informações financeiras e contábeis da empresa; código-fonte e documentação técnica do ClinicOS; relatórios de auditoria interna; planos estratégicos e de negócio.

### 2.4 Sensível

Informação sujeita a regime de proteção reforçado, por envolver dados pessoais sensíveis ou cuja exposição indevida pode causar dano significativo aos titulares de dados ou grave violação legal.

**Exemplos:** dados pessoais de pacientes tratados por meio do ClinicOS, incluindo registros de prontuário eletrônico, históricos clínicos, resultados de exames e demais dados pessoais sensíveis de saúde, nos termos do art. 5º, inciso II, e do art. 11 da Lei nº 13.709/2018 (LGPD); credenciais de acesso privilegiado; chaves criptográficas.

## 3. Regras de Tratamento, Armazenamento e Descarte por Nível

Em conformidade com a ISO/IEC 27002:2022, controles 5.10 (Uso aceitável da informação e de outros ativos associados), 5.13 (Rotulagem da informação) e 5.14 (Transferência de informação), aplicam-se as seguintes regras a cada nível de classificação:

| Nível | Rotulagem | Armazenamento | Transmissão/Compartilhamento | Descarte |
|---|---|---|---|---|
| **Pública** | Dispensada | Sem restrições especiais | Livre, por quaisquer canais | Descarte comum, sem exigências especiais |
| **Interna** | Identificação como "Uso Interno" quando aplicável | Em ambientes corporativos, com acesso restrito a colaboradores | Restrita ao ambiente corporativo (e-mail institucional, sistemas internos); vedada a divulgação externa não autorizada | Descarte por meio de mecanismos que impeçam a recomposição de documentos físicos (ex.: fragmentação) |
| **Confidencial** | Identificação obrigatória como "Confidencial", em meio físico ou digital | Armazenamento em ambientes controlados, com criptografia em repouso e controle de acesso baseado em função | Transmissão exclusivamente por canais corporativos seguros e criptografados; vedado o envio para contas pessoais ou serviços de terceiros não homologados | Descarte seguro, com eliminação irreversível de mídias digitais e fragmentação de documentos físicos, mediante registro do procedimento |
| **Sensível** | Identificação obrigatória como "Sensível — Dado Pessoal de Saúde", com controles adicionais de rastreabilidade | Armazenamento segregado, com criptografia em repouso e em trânsito, controle de acesso por necessidade de conhecer e registro em log de auditoria (cf. ISO/IEC 27002:2022, controle 8.3) | Transmissão exclusivamente por canais criptografados e homologados pela área de Infraestrutura e TI, mediante autorização e registro; vedado qualquer compartilhamento que não decorra de finalidade legítima e amparada em base legal da LGPD | Descarte seguro e auditável, com eliminação criptográfica ou física irreversível, formalmente registrado e validado pelo Encarregado de Dados (DPO) |

## 4. Tratamento Especial para Dados Pessoais Sensíveis de Saúde

Em razão da natureza da operação da Conecta — processamento de dados pessoais de pacientes, inclusive dados sensíveis de saúde, por meio do ClinicOS —, a presente Política estabelece tratamento diferenciado e mais restritivo para essa categoria de informação, em conformidade com o art. 11 da Lei nº 13.709/2018 (LGPD), que condiciona o tratamento de dados pessoais sensíveis a hipóteses legais específicas, tais como o consentimento destacado do titular ou a tutela da saúde, em procedimento realizado por profissionais de saúde ou por entidades sanitárias.

Nesse sentido, ficam estabelecidas as seguintes diretrizes adicionais:

a) os dados pessoais sensíveis de saúde recebem, obrigatoriamente, classificação "Sensível", sendo vedado seu rebaixamento de nível sem deliberação formal do CSI e manifestação do DPO;

b) o acesso a esses dados é restrito aos colaboradores cuja atribuição funcional o exija, segundo o princípio da necessidade de conhecer, com autenticação multifator obrigatória e registro integral em log de auditoria, conforme já estabelecido na seção desta Política referente ao Controle de Acesso;

c) o tratamento desses dados observa, sempre que aplicável, criptografia de ponta a ponta, segregação lógica das demais bases de dados da empresa e mecanismos de anonimização ou pseudonimização em ambientes de desenvolvimento, teste e homologação do ClinicOS, de modo a reduzir a exposição de dados reais de pacientes; e

d) qualquer evento que envolva acesso indevido, perda, alteração ou divulgação não autorizada de dados pessoais sensíveis de saúde é tratado como incidente de segurança da informação de criticidade elevada, sujeito ao fluxo de gestão de incidentes e, quando cabível, ao procedimento de notificação à Autoridade Nacional de Proteção de Dados (ANPD), conforme detalhado na seção desta Política referente à Gestão de Incidentes.

## 5. Responsabilidade pela Classificação

A classificação inicial da informação é de responsabilidade do colaborador ou da área que a produz ou recebe, cabendo à área de Infraestrutura e TI, em conjunto com o DPO, a validação da classificação atribuída a bases de dados e sistemas corporativos — em especial o ClinicOS — e a revisão periódica do esquema de classificação, em conformidade com o ciclo de melhoria contínua do Sistema de Gestão de Segurança da Informação (SGSI) previsto na ISO/IEC 27001:2022.

---

*Documento elaborado como parte da Política de Segurança da Informação da Conecta Serviços Digitais Ltda., em conformidade com a ISO/IEC 27002:2022 (controles 5.9, 5.10, 5.12, 5.13 e 5.14), o NIST Cybersecurity Framework 2.0 (função IDENTIFY) e os arts. 5º, inciso II, e 11 da Lei nº 13.709/2018 (LGPD).*
