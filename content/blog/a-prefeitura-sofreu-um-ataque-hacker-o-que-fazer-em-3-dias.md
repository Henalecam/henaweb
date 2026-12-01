---
title: A prefeitura sofreu um ataque hacker: o que fazer em 3 dias?
description: Isolar sem desligar, anotar a hora, registrar ocorrência e avisar a ANPD em 3 dias úteis, mesmo se o ataque foi no fornecedor. Casos de Sergipe e Santos.
answer: Isole as máquinas da rede sem desligá-las, anote a hora da detecção, registre boletim de ocorrência e exija do fornecedor um relato por escrito. Se dados pessoais foram afetados, quem tem 3 dias úteis para comunicar a ANPD e os titulares é a prefeitura, não o fornecedor (Resolução CD/ANPD 15/2024).
date: 2026-12-01
tags: [ransomware, LGPD, ANPD, incidente de segurança, prefeitura, backup]
service: sistemas-publicos
draft: false
---

Na última semana de novembro de 2026, o sistema contábil usado por pelo menos 18 prefeituras de Sergipe parou. O alvo não foi nenhuma prefeitura: foram os servidores da empresa que fornece o sistema. Mesmo assim, foram as prefeituras que ficaram sem fechar a folha, registraram boletim de ocorrência e tiveram de avisar os servidores que o pagamento de 30 de novembro dependia do sistema voltar. O roteiro, para quando acontecer com a sua.

## O ataque foi no fornecedor: a prefeitura ainda responde?

Sim. Pela LGPD, a prefeitura é a **controladora** dos dados, "a quem competem as decisões referentes ao tratamento de dados pessoais" (art. 5º, VI), e a empresa do sistema é a operadora, que trata os dados "em nome do controlador" (art. 5º, VII). O dever de comunicar o incidente à ANPD e às pessoas afetadas é do controlador (art. 48). A operadora deve seguir as instruções da controladora (art. 39) e responde solidariamente quando descumpre as obrigações da lei (art. 42, § 1º, I). Segundo orientação da ANPD reproduzida pelo Serpro em 2025, a operadora informa a controladora "sem demora injustificada".

Em Sergipe, a fornecedora declarou que "não há indícios de acesso não autorizado ou vazamento de informações". No mesmo dia, a Prefeitura de Tomar do Geru relatou "registros indevidos de dados cadastrais e movimentações não reconhecidas" e suspendeu a folha; Barra dos Coqueiros avisou que os pagamentos de 30 de novembro só sairiam depois do restabelecimento; Nossa Senhora do Socorro falou em "indícios de uma possível invasão cibernética". Quem decide se houve incidente e o que comunicar é a prefeitura, com os fatos que ela apurou, não a nota da empresa.

## Sistema fora do ar já conta como incidente de segurança?

Conta. O regulamento da ANPD (Resolução CD/ANPD 15/2024, art. 3º, XII) define **incidente de segurança** como "qualquer evento adverso confirmado, relacionado à violação das propriedades de confidencialidade, integridade, disponibilidade e autenticidade" dos dados pessoais. Disponibilidade está na lista: uma folha que não roda é incidente mesmo sem vazamento, e dado alterado sem autorização, como o relatado em Tomar do Geru, é violação de integridade.

Nem todo incidente precisa ser comunicado. A comunicação é obrigatória quando ele pode causar "risco ou dano relevante" (arts. 4º e 5º): afetar significativamente direitos dos titulares e envolver ao menos um destes: dados sensíveis, de crianças, adolescentes ou idosos, dados financeiros, dados de autenticação em sistemas, dados sob sigilo legal, judicial ou profissional, ou dados em larga escala. Uma folha de pagamento reúne dados financeiros de todos os servidores: dificilmente escapa dos critérios. O registro do incidente, inclusive do que não for comunicado, deve ser mantido por no mínimo cinco anos (art. 10).

## Quanto tempo a prefeitura tem para avisar a ANPD?

**Três dias úteis**, contados do momento em que a controladora soube que o incidente afetou dados pessoais (art. 6º, caput e § 1º). As informações que faltarem podem ser complementadas em até 20 dias úteis (§ 3º). A comunicação é feita pela controladora, por meio do encarregado de dados ou de representante constituído, em formulário eletrônico (§§ 4º e 5º): a prefeitura precisa ter um encarregado indicado antes do ataque (LGPD, art. 23, III).

O formulário pede, entre outros itens (art. 6º, § 2º), natureza dos dados, número de titulares, medidas adotadas, riscos, datas da ocorrência e do conhecimento, identificação da operadora e a causa. As pessoas afetadas também devem ser avisadas em três dias úteis (art. 9º), em linguagem simples e, quando der para identificá-las, de forma direta e individualizada; se isso for inviável, por divulgação pública durante pelo menos três meses (art. 9º, § 3º). O guia de ransomware do governo federal resume o primeiro passo em uma linha: "Registrar o horário exato da detecção (o relógio regulatório da LGPD começa a contar)".

## O que fazer nas primeiras horas, antes de qualquer relatório

O **Guia de Referência de Prevenção e Resposta a Ransomware** do Ministério da Gestão e da Inovação (versão 1.1, junho de 2026) é escrito para órgãos federais, mas o roteiro de contenção serve para qualquer prefeitura:

- Isolar, não desligar. "A regra de ouro é: isole da rede, mas mantenha o equipamento ligado."
- Desconectar os sistemas atingidos, derrubar túneis VPN e acessos remotos.
- "Não tente 'limpar' os sistemas antes da análise forense."
- Registrar ocorrência: em Sergipe, Barra dos Coqueiros e Tomar do Geru foram à Polícia Civil; no Porto de Santos, a Polícia Federal abriu inquérito quatro dias depois do ataque.
- Não pagar. "A orientação é o NÃO PAGAMENTO", diz o guia, que cita o CERT.br: "O pagamento de resgate não impede novas tentativas de extorsão".
- Se o sistema é do fornecedor, pedir por escrito no primeiro dia: o que foi atacado, quando, quais dados, se o backup foi atingido e a previsão. Sem isso não há como preencher o formulário da ANPD no prazo.

Se o sistema guarda [histórico de auditoria](/casos/diconta), a resposta à pergunta "o que mudou?" sai do próprio sistema; sem log, só comparando a folha com a do mês anterior, linha a linha.

## Quanto tempo leva para o sistema voltar?

Mais do que a primeira nota oficial promete. O Porto de Santos foi atacado em 6 de novembro de 2026. Em 12 de novembro, a autoridade portuária dizia ter recuperado "cerca de 70% dos backups"; em 30 de novembro, "mais de 20 dias" depois, estimava "cerca de 40% dos sistemas" de volta. Em Jaboatão dos Guararapes, em 2024, a previsão inicial era normalizar os principais serviços "em até 72 horas".

O guia do MGI explica por quê. "Recuperar não é apenas 'voltar o backup'. É reconstruir a confiança na rede." "Reconstruir é mais seguro do que restaurar." Antes de qualquer cópia voltar à produção, o guia manda "Montar os backups em ambiente isolado (Sandbox) e realizar varredura completa". Ou seja: mesmo com [backup que funciona](/blog/como-saber-se-o-backup-da-minha-empresa-funciona-de-verdade), a folha, os empenhos e o [portal da transparência](/blog/o-que-e-tempo-real-no-portal-da-transparencia-da-prefeitura) precisam de um caminho manual combinado antes, não durante.

## O que o contrato com o fornecedor precisa prever

O guia do MGI pede "Descrever os requisitos mínimos de segurança da informação no contrato do provedor de serviços" e, na resposta, manda: "Acione provedores de serviços para que eles atuem na erradicação em ambientes fora do seu controle direto". No contrato de uma [prefeitura sem equipe de TI](/blog/prefeitura-pequena-sem-equipe-de-ti-como-contratar-um-sistema), são cinco cláusulas:

1. Prazo, em horas, para o fornecedor avisar a prefeitura: os três dias úteis só começam quando ela sabe.
2. Cópia periódica dos dados fora da infraestrutura do fornecedor, em formato aberto, com teste de restauração documentado.
3. Tempo máximo de recuperação por escrito, com penalidade, e plano de contingência para a folha.
4. Trilha de auditoria: cada lançamento com quem, quando e o quê.
5. Relatório de incidente com os itens do formulário da ANPD, a tempo de cumprir os três dias úteis.

É assim que desenhamos [sistemas públicos](/servicos/sistemas-publicos): trilha de auditoria desde o protótipo, dados exportáveis e acesso por perfil. Se a sua prefeitura não sabe restaurar o sistema sem o fornecedor, [fale com a gente](/#contato) antes do próximo ataque.

## Perguntas frequentes

### O fornecedor disse que não houve vazamento. A prefeitura ainda precisa avisar a ANPD?

A decisão é da prefeitura, controladora dos dados. Se o incidente afetou disponibilidade ou integridade de dados pessoais com risco relevante, como a folha de pagamento, a comunicação é devida mesmo sem vazamento, em três dias úteis.

### A prefeitura pode pagar o resgate?

O guia de ransomware do governo federal orienta o não pagamento, lembra que pagar não impede novas extorsões e aponta que, no setor público, o pagamento esbarra na legislação de contratações e de responsabilidade fiscal.

### Quem assina a comunicação à ANPD: o prefeito, o TI ou o fornecedor?

A controladora, por meio do encarregado de dados, em formulário eletrônico da ANPD. O fornecedor entrega as informações técnicas, mas não comunica no lugar da prefeitura.

### A ANPD pode multar uma prefeitura?

As multas (simples e diária) do art. 52 da LGPD não se aplicam a órgãos públicos, mas as outras sanções podem: advertência, publicização da infração, bloqueio e eliminação dos dados, suspensão do tratamento.

---

### Fontes

- [Sistema contábil usado por prefeituras de Sergipe fica fora do ar; ao menos 18 municípios são afetados](https://fanf1.com.br/2026/11/27/sistema-contabil-usado-por-prefeituras-de-sergipe-fica-fora-do-ar-apos-tentativa-de-ataque-cibernetico-ao-menos-18-municipios-sao-afetados/), Fan F1, 27/11/2026
- [Ataque cibernético tira do ar sistemas financeiros de 18 prefeituras em Sergipe](https://ajn1.com.br/ataque-cibernetico-tira-do-ar-sistemas-financeiros-de-18-prefeituras-em-sergipe/), AJN1, 28/11/2026
- [Suspeita de ataque cibernético afeta pagamentos de servidores da Barra dos Coqueiros e Tomar de Geru](https://fanf1.com.br/2026/11/27/suspeita-de-ataque-cibernetico-afeta-pagamentos-de-servidores-da-barra-dos-coqueiros-e-tomar-de-geru/), Fan F1, 27/11/2026
- [Problemas cibernéticos afetam folha salarial de três prefeituras de SE](https://infonet.com.br/noticias/economia/problemas-ciberneticos-afetam-folha-salarial-de-duas-prefeituras-de-se/), Infonet, 27/11/2026
- [Resolução CD/ANPD nº 15/2024 (Regulamento de Comunicação de Incidente de Segurança)](https://sintse.tse.jus.br/documentos/2024/Abr/26/diario-oficial-da-uniao-secao-1/autoridade-nacional-de-protecao-de-dados-resolucao-no-15-de-24-de-abril-de-2024-aprova-o-regulamento), DOU de 26/04/2024
- [Lei nº 13.709/2018 (LGPD), texto atualizado](https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.html), Câmara dos Deputados
- [Incidentes de segurança com dados pessoais: comunicar é preciso, mas nem sempre](https://www.serpro.gov.br/menu/noticias/noticias-2025/incidentes-seguranca-dados-pessoais), Serpro, 16/07/2025
- [Guia de Referência de Prevenção e Resposta a Ransomware, versão 1.1](https://www.gov.br/governodigital/pt-br/privacidade-e-seguranca/ppsi-2.0/arquivos/guia_ransomware_v1-3.pdf), MGI/PPSI, junho de 2026
- [Porto de Santos diz que recuperou 70% de cópias de arquivos](https://diariodocomercio.com.br/tecnologia/porto-santos-ataque-hacker/), Diário do Comércio/Folhapress, 12/11/2026
- [Porto de Santos recuperou 40% dos sistemas mais de 20 dias após ataque](https://tmc.com.br/brasil/aps-porto-santos-ataque-hacker-sistemas-recuperados/), TMC, 30/11/2026
- [Prefeitura de Jaboatão sofre ataque hacker e serviços são suspensos por 72h](https://www.folhape.com.br/noticias/prefeitura-jaboatao-ataque-hacker/347822/), Folha de Pernambuco, 10/07/2024
