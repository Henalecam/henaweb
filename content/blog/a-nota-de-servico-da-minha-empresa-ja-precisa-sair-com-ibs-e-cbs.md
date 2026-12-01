---
title: A nota de serviço da minha empresa já precisa sair com IBS e CBS?
description: O calendário da NFS-e com IBS e CBS mudou em novembro de 2026. Veja em que data a sua empresa entra, o que vale para o Simples e o que o sistema precisa fazer.
answer: Depende do que a empresa vende. Serviços comuns do ISS, no regime normal, já precisam desde 1º de outubro de 2026. Locação, condomínio e os demais entram em 1º de janeiro de 2027; software, hospedagem, streaming e plataformas digitais, em 1º de março de 2027. Simples Nacional só a partir de janeiro de 2027.
date: 2026-12-01
tags: [NFS-e, reforma tributária, IBS, CBS, Simples Nacional, nota fiscal]
service: sistemas-sob-medida
draft: false
---

O dia 1º de dezembro de 2026 era a data em que a segunda leva de empresas de serviços passaria a emitir nota com IBS e CBS. Em 11 de novembro, a menos de três semanas do prazo, Receita Federal e Comitê Gestor do IBS adiaram. Se o contador diz uma coisa e o fornecedor do sistema diz outra, este é o mapa.

## O que mudou no calendário da NFS-e em novembro de 2026?

O **Ato Conjunto RFB/CGIBS nº 4**, de 30 de julho de 2026, fixou duas datas para a nota fiscal de serviço eletrônica (NFS-e) do padrão nacional: 1º de outubro de 2026 para os serviços comuns da lista do ISS e 1º de dezembro para o resto. Simples Nacional, 1º de janeiro de 2027.

O **Ato Conjunto RFB/CGIBS nº 7**, de 11 de novembro de 2026, publicado no Diário Oficial de 13 de novembro, mexeu na segunda data. O que estava marcado para 1º de dezembro foi dividido em duas levas, 1º de janeiro e 1º de março de 2027, "escalonando as entregas", nas palavras do Comitê Gestor da NFS-e. Outubro não mudou: "permanecem inalterados os prazos já vigentes".

## Minha empresa está em qual grupo?

O critério é o tipo de serviço, pela lista da Lei Complementar 116/2003, e o regime da empresa.

- **Serviços comuns do ISS, empresa fora do Simples: desde 1º de outubro de 2026.** Consultoria, contabilidade, advocacia, clínica: tudo da lista do ISS que não cai nos grupos abaixo. Se a nota ainda sai sem os campos, você já está atrasado.
- **Locação, condomínio, bens imateriais e "demais serviços": 1º de janeiro de 2027.**
- **Software, dados, hospedagem, streaming, plataformas digitais e transporte coletivo: 1º de março de 2027.** São os subitens 1.03 ("processamento, armazenamento ou hospedagem de dados", páginas, aplicativos e sistemas), 1.05 ("licenciamento ou cessão de direito de uso de programas de computação") e 1.09 (conteúdo de áudio, vídeo, imagem e texto pela internet) da lista do ISS, o 16.01 (transporte coletivo municipal) e as plataformas digitais do art. 22 da Lei Complementar 214/2025.
- **Simples Nacional: 1º de janeiro de 2027** para os dois primeiros grupos e **1º de março de 2027** para o grupo de software, plataformas e transporte. O Perguntas Frequentes do portal da NFS-e resume: "para ME, EPP e MEI, o preenchimento de IBS/CBS só é obrigatório a partir de 1º de janeiro de 2027".

Quem vende licença de software e consultoria tem duas datas na mesma nota: o sistema precisa saber a diferença por item.

## A nota sem IBS e CBS é rejeitada?

Em 2026, não. O Comitê Gestor da NFS-e informou em 7 de agosto que, até 31 de dezembro de 2026, a ausência das informações de IBS e CBS "não acarretará a rejeição do documento fiscal pelo sistema nacional". No mesmo aviso: "a falta dessas informações evidenciará a desconformidade do documento fiscal", "sujeitando o emitente às sanções e aos prazos definidos no Ato Conjunto RFB/CGIBS nº 4/2026".

Ou seja, **nota autorizada não é nota correta**: o sistema aceita o documento incompleto, mas o registro fica. É a mesma lógica da NF-e, que explicamos em [meu sistema está pronto para a reforma tributária de 2027?](/blog/meu-sistema-esta-pronto-para-a-reforma-tributaria-de-2027): a autorização não retira a obrigação.

Para 2027 não há regra publicada sobre quando a validação passa a rejeitar. O Perguntas Frequentes de 18 de novembro de 2026 diz que as atualizações do leiaute com IBS e CBS "entrarão no ambiente de Produção nas próximas semanas".

## O Emissor Nacional virou obrigatório para o Simples?

Sim, e é um calendário separado. Desde 1º de novembro de 2026, as micro e pequenas empresas do Simples "devem emitir a NFS-e exclusivamente pelo Emissor Nacional (Web ou API)", segundo as diretrizes publicadas pelo comitê em 29 de outubro. A obrigação era para 1º de setembro e foi adiada pela Resolução CGSN nº 191, de 4 de agosto de 2026, segundo a Receita Federal. Vale "independentemente de o município possuir emissor próprio e de o contribuinte constar ou não no cadastro municipal".

O **Emissor Nacional** é o sistema do governo federal para emitir nota de serviço, no lugar dos emissores de cada prefeitura. O que decide é a data de competência: nota do Simples com competência a partir de 1º de novembro enviada pelo sistema municipal é recusada: o arquivo "será rejeitado automaticamente por uma regra de layout".

Em 5 de janeiro de 2026, a Convergência Digital noticiava, com dados da Receita, 106 dos 5.571 municípios sem aderir; hoje o portal diz que a plataforma "conta com a adesão de todos os 5.571 entes federados".

São duas obrigações: emitir pelo Emissor Nacional vale desde novembro de 2026; preencher IBS e CBS, para o Simples, "só se torna obrigatório em 2027", diz o Perguntas Frequentes.

## O que o sistema da empresa precisa fazer?

Se a empresa emite à mão pelo portal, a adaptação é do governo. Se a nota nasce no ERP, por API, a adaptação é sua. Pelo Perguntas Frequentes:

- **Certificado digital ICP-Brasil**, A1 ou A3, do emitente. Se a software house transmite com certificado próprio, precisa de procuração eletrônica na Receita; sem ela, "a nota é rejeitada com o erro E0718".
- **Série por canal.** Notas por API usam as séries 00001 a 49999; série errada é rejeitada.
- **Lotes de até 50 notas** por envio. Desde 3 de agosto de 2026 a API do governo não gera mais o PDF da nota (DANFSe): cabe ao seu sistema montá-lo.
- **Classificação por item.** Cada serviço leva um código de situação tributária (CST) e um de classificação (cClassTrib). A decisão é do contador; aplicar a tabela é do sistema.
- **Produção Restrita**, o ambiente de testes, antes de emitir de verdade.

E pesa no bolso: pelo Perguntas Frequentes, falha do sistema não abona a multa de mora de tributo federal recolhido com atraso, de 0,33% ao dia até 20%, nem os juros.

Num ERP desenhado em volta da operação, como o [ERP contábil da Diconta](/casos/diconta), que reúne notas fiscais e vários CNPJs num painel, o calendário por tipo de serviço e por regime cabe no módulo fiscal. Num sistema pronto, você espera a versão do fornecedor. Se ele sumiu, leia [o código do sistema é meu?](/blog/o-codigo-do-sistema-que-a-minha-empresa-pagou-e-meu) antes de janeiro.

## Roteiro para dezembro

1. **Classifique o que a empresa vende** pelos subitens da lista do ISS: isso define a data de cada item.
2. **Descubra onde a nota nasce**: portal, aplicativo, API do sistema ou emissor da prefeitura. Para o Simples, só o Emissor Nacional vale.
3. **Peça ao contador a tabela de CST e cClassTrib** e cadastre no sistema.
4. **Emita em Produção Restrita** as dez operações mais comuns e confira com o contador, como em [testar antes de aceitar a entrega](/blog/como-testar-o-sistema-antes-de-aceitar-a-entrega-e-pagar).
5. **Trate "não rejeita" como "ainda não rejeita".** A desconformidade fica registrada desde a data do grupo.

Se não sabe em que grupo a empresa cai ou se o sistema dá conta, [fale com a gente](/#contato): mapeamos os pontos de emissão e o que muda no [sistema sob medida](/servicos/sistemas-sob-medida) ou na integração com o emissor atual.

## Perguntas frequentes

### A NFS-e sem IBS e CBS será rejeitada em dezembro de 2026?

Não. Até 31 de dezembro de 2026, a ausência dos campos não acarreta a rejeição pelo sistema nacional, segundo o Comitê Gestor da NFS-e. Mas a falta evidencia a desconformidade do documento e sujeita o emitente às sanções do Ato Conjunto nº 4/2026.

### Sou do Simples Nacional: já preciso destacar IBS e CBS na nota de serviço?

Não. Para ME, EPP e MEI, o preenchimento de IBS e CBS só é obrigatório a partir de 1º de janeiro de 2027 (serviços comuns, locação e condomínio) ou de 1º de março de 2027 (software, dados e plataformas digitais). O que já vale desde 1º de novembro de 2026 é emitir pelo Emissor Nacional.

### Minha empresa vende software ou hospedagem: quando entra?

Em 1º de março de 2027. O Ato Conjunto RFB/CGIBS nº 7/2026 adiou para essa data os subitens 1.03, 1.05 e 1.09 da lista do ISS (dados e hospedagem, software e conteúdo pela internet) e as plataformas digitais. No Simples, a data é a mesma.

### O que é o Emissor Nacional da NFS-e?

É o sistema do governo federal para emitir a nota fiscal de serviço no padrão nacional, por portal web, aplicativo ou API, no lugar dos emissores municipais. Desde 1º de novembro de 2026, ME e EPP do Simples só podem emitir por ele.

---

### Fontes

- [Ato Conjunto RFB/CGIBS nº 7, de 11 de novembro de 2026](https://www.cgibs.gov.br/upload/arquivos/202611/13061456-ato-conjunto-7-rfb-cgibs-alteracao-ato-4.pdf).
- [Ato Conjunto RFB/CGIBS nº 4, de 30 de julho de 2026](https://www.cgibs.gov.br/upload/arquivos/202607/31091735-20260730-16h30-ato-conjunto-rfb-cgibs-na-c2-ba-4-260731-090909.pdf).
- [CGNFS-e informa: Ato Conjunto nº 7/2026 atualiza o cronograma](https://www.gov.br/nfse/pt-br/noticias/cgnfs-e-informa-ato-conjunto-rfb-cgibs-no-7-2026-atualiza-o-cronograma-de-obrigatoriedade-de-emissao-da-nfs-e-para-ibs-e-cbs), 13/11/2026.
- [CGNFS-e orienta sobre os prazos para destaque de IBS/CBS](https://www.gov.br/nfse/pt-br/noticias/cgnfs-e-orienta-sobre-os-prazos-para%20destaque-de-ibs-cbs-nas-notas-fiscais-de-servico), 07/08/2026.
- [Perguntas frequentes NFS-e, versão 1.4](https://www.gov.br/nfse/pt-br/perguntas-frequentes/perguntas-frequentes-nfs-e-v1-4-20261118.pdf), 18/11/2026 (PDF).
- [Diretrizes sobre a obrigatoriedade do Emissor Nacional para o Simples](https://www.gov.br/nfse/pt-br/noticias/nfs-e-informa-diretrizes-sobre-a-obrigatoriedade-da-emissao-da-nfs-e-nacional-para-optantes-do-simples-nacional), 29/10/2026.
- [NFS-e Nacional será obrigatória para ME e EPP a partir de 1º de novembro](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/agosto/simples-nacional-nfs-e-nacional-sera-obrigatoria-para-me-e-epp-a-partir-de-1o-de-novembro-de-2026), Receita Federal, 14/08/2026.
- [Monitoramento das adesões à NFS-e](https://www.gov.br/nfse/pt-br/municipios/monitoramento-adesoes), gov.br/nfse.
- [Receita: uso nacional da NFS-e é o mais atrasado](https://convergenciadigital.com.br/governo/receita-uso-nacional-da-nfs-e-e-o-mais-atrasado-106-municipios-nao-aderiram/), Convergência Digital, 05/01/2026.
- [Lei Complementar 116/2003, lista de serviços](https://www2.camara.leg.br/legin/fed/leicom/2003/leicomplementar-116-31-julho-2003-492028-normaatualizada-pl.html), Câmara dos Deputados.
