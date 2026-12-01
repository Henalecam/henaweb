---
title: Como saber se o site da minha empresa foi invadido?
description: Um site invadido costuma parecer normal para o dono e mostrar spam só ao Google. Os sinais, a conferência de 10 minutos e o que fazer primeiro.
answer: Quase nunca pelo visual. O site invadido costuma mostrar a página normal ao dono e servir spam ou páginas falsas só ao Google e a quem vem dele. Os sinais confiáveis: o relatório "Problemas de segurança" do Search Console, a busca site:seudominio.com.br, administradores que você não criou e páginas que não escreveu.
date: 2026-12-01
tags: [segurança, site institucional, google, seo, manutenção]
service: sites-e-produtos
draft: true
---

Um cliente diz que o Google mostrou "Este site pode ter sido invadido" ao lado do nome da sua empresa. Você abre o site, está tudo normal, e conclui que foi um erro. É exatamente isso que o invasor quer que você conclua.

## Por que o dono do site é o último a saber?

Porque o invasor que quer ganhar dinheiro com o seu site precisa que ele continue no ar. O nome disso é **cloaking**: mostrar conteúdo diferente para visitantes diferentes. A documentação do Google descreve o caso típico: a página parece normal no navegador, mas, quando o robô de busca acessa o mesmo endereço, "ele encontra palavras e links de spam". A mesma documentação avisa que "alguns malwares só são ativados quando os usuários vêm dos resultados da Pesquisa Google": quem digita o endereço vê o site; quem vem do Google é redirecionado.

Foi assim no caso que contamos em [site em WordPress é seguro?](/blog/site-em-wordpress-e-seguro-para-a-minha-empresa): plugins vendidos a um comprador anônimo passaram a servir spam só para o robô do Google.

E foi assim em 2026 com o governo brasileiro. Em 2 de setembro de 2026 a Check Point Research publicou o relatório sobre o grupo que batizou de *Gambling Goblin*, de língua chinesa e monitorado desde meados de 2025: ele instalava módulos maliciosos no servidor web (Apache) de órgãos públicos, disfarçados de módulos legítimos, e fazia com que **só alguns caminhos do site**, como `/jogos` e `/nova`, entregassem páginas do invasor, "sem o conhecimento dos donos", nas palavras do relatório. Nesses caminhos, dezenas de domínios reais, a maioria `.gov.br`, exibiam páginas falsas imitando a Google Play, a Microsoft Store e a Amazon, com avaliações inventadas. O objetivo provável, diz o relatório, é "manipulação de SEO em escala"; as apostas são a monetização. Segundo o relatório, foram atingidos um ministério, uma agência federal, uma assembleia legislativa, tribunais de contas, uma estatal e prefeituras em vários estados, além de sites `.com.br` de jornais, clínicas e associações empresariais.

Não era novidade: em novembro de 2024 o Canaltech já tinha contado mais de 200 URLs redirecionando para sites de apostas, a maioria em domínio `gov.br`, e o Google lembrando que combate o "spam hackeado que pode aparecer quando há vulnerabilidades na segurança de um site".

## O que os invasores fazem com o site de uma empresa?

Raramente picham a página. O relatório anual de segurança da GoDaddy de junho de 2026, com dados de 2025, contou **834.661 sites infectados** entre os que a empresa analisou. Das detecções, 41,5% eram malware, 35,2% spam de SEO (páginas e links que usam a autoridade do seu domínio para rankear produtos de terceiros), 21,7% redirecionamentos e só 0,5% pichações. O relatório da Sucuri sobre 2023 acrescenta o dado mais incômodo: em 49,21% dos sites comprometidos que a empresa limpou havia um **backdoor**, uma porta deixada pelo invasor para voltar depois da limpeza.

Para a empresa, o estrago vem em três contas: o cliente que caiu num golpe no seu endereço, o Google que marca ou rebaixa o site, e a LGPD, se o formulário guarda dados de clientes, como explicamos em [posso colar dados de clientes no ChatGPT](/blog/posso-colar-dados-de-clientes-no-chatgpt-o-que-diz-a-lgpd).

## Quais são os sinais de que o site foi invadido?

A documentação do Google lista os sinais que aparecem sem procurar:

- **Um aviso do próprio Google**: mensagem no Search Console, ou "Este site pode danificar seu computador" e "Este site pode ter sido invadido" nos resultados da busca e em telas de bloqueio do navegador.
- **"Picos de tráfego incomuns, especialmente de termos de pesquisa não relacionados"**: a loja de uniformes passa a receber visitas por remédio ou aposta.
- **"Visitantes relatando malware"**: um cliente avisa que o antivírus barrou o site.
- **"Contas recém-criadas com privilégios de administrador"** no painel do site.
- **"Novas páginas suspeitas adicionadas ao seu site"**, muitas vezes em pastas de nome aleatório.

O que não é sinal: abrir o site e ver tudo normal. O Google diz que o cloaking "dificulta a limpeza de um site" justamente porque o dono não reproduz o que o visitante vê.

## Como conferir em 10 minutos se o site foi invadido?

Cinco conferências que qualquer pessoa faz, sem programador:

1. **Busque `site:seudominio.com.br` no Google.** É a recomendação do Google: "Caso apareçam páginas desconhecidas ou tópicos que não foram escritos por você, talvez seu site tenha sido invadido."
2. **Abra o Search Console e o relatório "Problemas de segurança".** Segundo o Google, ele "mostra as páginas do site que foram invadidas e identificadas pelo Google". Se ninguém da empresa tem acesso a ele, esse é o primeiro problema a resolver.
3. **Clique no seu site a partir do Google**, de preferência no celular e fora da rede do escritório. É assim que o cliente chega, e é nesse caminho que o redirecionamento atua.
4. **Confira a lista de usuários do painel.** Um administrador que ninguém reconhece é motivo para trocar todas as senhas hoje.
5. **Compare o tamanho do site entre dois backups.** Foi assim que a Anchor Hosting, no caso dos plugins vendidos, viu o arquivo de configuração quase triplicar e achou o dia exato da invasão. Se não existe backup fora do servidor, leia [como saber se o backup funciona de verdade](/blog/como-saber-se-o-backup-da-minha-empresa-funciona-de-verdade).

## Descobri que o site foi invadido: o que fazer primeiro?

Nesta ordem, porque a ordem errada apaga pistas:

1. **Guarde uma cópia do site como está.** A documentação do Google pede backup antes de remover arquivos; é com essa cópia que alguém técnico descobre por onde o invasor entrou.
2. **Troque todas as senhas** (site, hospedagem, banco de dados, domínio), remova os usuários desconhecidos e ative a autenticação em dois fatores.
3. **Limpe e feche a porta.** Apagar só o conteúdo injetado não resolve: a documentação do Google cita um estudo em que "20% dos sites invadidos são invadidos novamente em um dia". Atualize tudo, remova o que abriu a brecha e, na dúvida, restaure um backup anterior à invasão.
4. **Peça a revisão ao Google** pelo Search Console. O relatório "Problemas de segurança" informa quando os avisos são removidos.
5. **Avalie a LGPD.** Se o site guardava dados de clientes, trate como incidente e registre o que aconteceu, quando foi detectado e o que foi feito.

Quem não controla [o domínio](/blog/o-dominio-do-meu-site-e-meu-como-conferir-e-nao-perder) e o Search Console do próprio site não consegue nem pedir a revisão.

## Como diminuir a chance de o site ser invadido sem perceber?

Três coisas valem mais que antivírus: **menos superfície**, **alguém olhando** e **backup fora do servidor**.

Menos superfície é arquitetura com menos coisa para invadir. Nos [sites e produtos](/servicos/sites-e-produtos) que fazemos, o site é gerado antes de alguém acessar e entregue como páginas prontas, sem painel de login, banco de dados ou plugins expostos no servidor público; é a mesma arquitetura que faz [o site aguentar um pico de acessos](/blog/meu-site-aguenta-um-pico-de-acessos-como-saber-antes-que-caia). O site do [Contacerta](/casos/contacerta) e a landing do [Camargo Legal](/casos/camargo-legal) seguem esse modelo: o que é interativo (quiz, calculadora) não depende de um painel de administração aberto na internet.

Alguém olhando é o Search Console com alerta por e-mail para uma pessoa nomeada, a busca `site:` uma vez por mês e um responsável no contrato de quem fez ou hospeda o site. Sem nome, ninguém olha.

Se o site da sua empresa foi entregue e nunca mais ninguém conferiu, [fale com a gente](/#contato): a conferência é curta e o que ela encontra decide o resto.

## Perguntas frequentes

### O Google avisa quando o site é invadido?

Nem sempre. O Google envia mensagens pelo Search Console e marca resultados com "Este site pode ter sido invadido" quando detecta o problema, mas só quem tem o Search Console configurado recebe o aviso, e invasões com cloaking podem passar tempo sem detecção.

### Meu site abre normalmente. Pode estar invadido mesmo assim?

Pode. A técnica mais comum é mostrar a página normal ao dono e servir spam ou páginas falsas só ao robô do Google ou a quem chega pela busca. Por isso a conferência começa pela busca `site:seudominio.com.br` e pelo Search Console, não pelo navegador.

### Basta apagar as páginas estranhas para resolver?

Não. Segundo a Sucuri, em 49,21% dos sites comprometidos limpos em 2023 havia um backdoor, e a documentação do Google cita que 20% dos sites invadidos são invadidos de novo em um dia. É preciso trocar senhas, atualizar tudo, fechar a brecha e, na dúvida, restaurar um backup limpo.

---

### Fontes

- Check Point Research, [Gaming the system: how a Chinese-speaking actor turned Brazilian government sites into an SEO weapon](https://research.checkpoint.com/2026/gaming-the-system-how-a-chinese-speaking-actor-turned-brazilian-government-sites-into-an-seo-weapon/), 2 de setembro de 2026, e o [resumo no blog da Check Point](https://blog.checkpoint.com/research/gambling-goblin-a-chinese-speaking-actor-hijacks-brazilian-government-sites-to-fuel-a-global-seo-fraud-machine/).
- Canaltech, [Bets ilegais se "escondem" em sites do governo para aparecer no Google](https://canaltech.com.br/internet/bets-ilegais-se-escondem-em-sites-do-governo-para-aparecer-no-google/), 25 de novembro de 2024.
- GoDaddy, [Annual Cybersecurity Report](https://www.godaddy.com/resources/news/godaddy-annual-cybersecurity-report), 16 de junho de 2026 (dados de 2025).
- Sucuri, [2023 Hacked Website & Malware Threat Report](https://sucuri.net/reports/2023-hacked-website-report/), 2024.
- Anchor Hosting, [Someone bought 30 WordPress plugins and planted a backdoor in all of them](https://anchor.host/someone-bought-30-wordpress-plugins-and-planted-a-backdoor-in-all-of-them/), 9 de abril de 2026.
- Google, [Como saber se meu site foi invadido?](https://web.dev/articles/how-do-i-know-if-my-site-was-hacked?hl=pt-br), [Perguntas frequentes sobre sites invadidos](https://web.dev/articles/faq-for-hacked-sites?hl=pt), [Corrigir a invasão de conteúdo sem sentido](https://web.dev/articles/fix-the-gibberish-hack?hl=pt), [Invasão com malware](https://web.dev/articles/hacked-with-malware?hl=pt-br) e [Como evitar uma infecção por malware](https://developers.google.com/search/docs/monitor-debug/security/prevent-malware?hl=pt-br).
