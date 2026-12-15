# Certificações: Anthropic e Google

Este capítulo lista as credenciais que importam agora para quem está saindo de backend Java ou Kotlin e indo para AI Engineer. O recorte é Anthropic e Google. Taxa, validade e catálogo mudam. O número abaixo é o que a página oficial publicava quando o capítulo foi escrito. Antes de pagar, abra o link.

Há dois papéis diferentes, e os nomes se parecem.

- **Certificação** é prova fiscalizada, com identidade conferida, nota e prazo de validade. É o que uma empresa reconhece como credencial.
- **Badge de conclusão** registra que você terminou um curso e passou no quiz. Serve para estudar e para mostrar o percurso. Não substitui a prova.

O caminho de estudo abaixo começa pelo material público. A prova entra quando o escopo do guia bate com o trabalho que você já faz.

## Anthropic

A Anthropic separa o estudo aberto da prova.

A [Claude Academy](https://academy.claude.com/) é pública e gratuita. Dá para ver o catálogo sem login. Com uma conta Claude, gratuita, o progresso fica salvo e o quiz aprovado emite um badge de conclusão. O [FAQ da Academy](https://academy.claude.com/help) deixa o contraste explícito: esse badge não é a certificação, não expira e não exige nova prova quando sai uma versão nova do modelo.

A certificação Claude é outra coisa. O [FAQ do programa](https://anthropic-partners.skilljar.com/page/faq-certifications) descreve cinco exames, para três papéis: Associate, Developer e Architect. A inscrição exige e-mail de uma empresa do Claude Partner Network. Cliente e quem está fora da rede de parceiros não marca a prova. A entrega é pela Pearson VUE, online com fiscal ou num centro. Idade mínima de 18 anos e documento oficial. A nota vai de 100 a 1.000. A aprovação é 720, nos cinco exames. A credencial vale 12 meses. Prova e material de preparo estão em inglês e japonês.

| Exame | Para quem | Taxa publicada |
| --- | --- | --- |
| Claude Certified Associate – Foundations | Consultoria, vendas e liderança de entrega. Orienta o caso de uso. Não conta para o nível da empresa no Partner Network. | US$ 99 |
| Claude Certified Developer – Foundations | Engenharia que integra a API do Claude, tool use e agentes. | US$ 125 |
| Claude Certified Developer – Professional | O exame seguinte de desenvolvimento. Foundations não vira Professional sozinho. O escopo está no guia daquele exame. | US$ 175 |
| Claude Certified Architect – Foundations | Desenho da solução: plataforma, arquitetura de agentes, avaliação, custo e segurança. | US$ 125 |
| Claude Certified Architect – Professional | Desenho e governança em escala de empresa. É outra prova. Não há pré-requisito formal, e Foundations não converte em Professional. | US$ 175 |

Os valores estão em dólar, antes de imposto e antes do desconto de parceiro. Associate – Foundations, os dois Developer e Architect – Professional têm 70 questões (60 valem nota, 10 não). Architect – Foundations tem 60. A lista de inscrição e o guia de cada exame ficam na [página de certificações da Partner Academy](https://anthropic-partners.skilljar.com/page/partner-certifications). Quem pode prestar está na [página de elegibilidade](https://anthropic-partners.skilljar.com/page/certification-eligibility).

Para este ebook, o exame que combina com o trabalho de construir é **Developer – Foundations**. Architect entra quando o trabalho passa a ser desenhar a solução de ponta a ponta para outra empresa. Associate é o papel de quem conduz a conversa de negócio, não o de quem implementa a API.

### Por onde estudar

A Academy já ordena um percurso de engenharia no [catálogo](https://academy.claude.com/courses). A duração aparece em cada curso e muda quando o curso muda. A ordem que conversa com esta trilha:

1. **AI capabilities and limitations.** O modelo de "prever o próximo token", memória de trabalho e limite de contexto. É o mesmo chão do capítulo de [tokens e janela](../fundamentos/tokens-janela-contexto.md).
2. **Claude Platform 101.** O mapa do produto: API, console e o que é plataforma, distinto do chat.
3. **Building with the Claude API.** A chamada, de fato.
4. **Tool use with the Messages API.** O contrato do capítulo de agentes: o modelo pede a ferramenta, o seu código executa.
5. **Introduction to Model Context Protocol.** Como uma ferramenta sua aparece para o Claude fora de um SDK único.
6. **Introduction to evals.** O hábito de medir a resposta antes de trocar modelo ou prompt. A seção de produção deste ebook ainda vai detalhar isso.

Cada um desses cursos, no catálogo, tem quiz e badge de conclusão. Passe no quiz. O badge registra o curso. A prova, se a sua empresa for parceira, começa pelo guia daquele exame na Partner Academy, não por um resumo de blog. O FAQ manda isso: o guia lista os domínios e é a fonte do que cai.

## Google

Duas credenciais cobrem o recorte. As duas são do Google Cloud, sem pré-requisito formal, com prova fiscalizada online ou em centro. Skill badge de laboratório não é essa credencial. É o equivalente, no Google, ao badge de conclusão: prova que você fez um lab, não que passou no exame.

### Generative AI Leader

É a porta de entrada, e a prova existe em português.

O [exame](https://cloud.google.com/learn/certification/generative-ai-leader) é para qualquer função, com ou sem prática técnica. Mede quatro blocos: fundamentos de IA generativa, a oferta de IA generativa do Google Cloud, técnicas para melhorar a saída do modelo, e estratégia de negócio para uma solução. Dura 90 minutos, tem 50 a 60 questões de múltipla escolha e a taxa publicada é US$ 99, mais imposto onde houver. Idiomas: inglês, japonês, espanhol e português. Vale 3 anos. A renovação por trilha no Google Skills, quando usada, vale 1 ano e segue a regra da própria página.

O jeito de estudar está na mesma página, nesta ordem:

1. O [guia do exame](https://services.google.com/fh/files/misc/generative_ai_leader_exam_guide_english.pdf), que é a lista do que pode cair.
2. A trilha Generative AI Leader, linkada no passo de preparação da página.
3. O guia de estudo e as questões de exemplo, também linkados ali. A página avisa que o simulado não prevê a nota.

Essa credencial organiza o vocabulário e a oferta do Google. Ela não substitui a de engenharia.

### Professional Machine Learning Engineer

É a credencial de quem constrói, avalia, coloca em produção e monitora solução de ML e de IA generativa no Google Cloud.

O [exame](https://cloud.google.com/learn/certification/machine-learning-engineer) cobre arquitetura de solução de IA, dados e modelos, escala, serviço, pipeline e monitoramento. A página descreve a atualização para a Gemini Enterprise Agent Platform e para a stack de dados do Google Cloud. O [guia vigente](https://services.google.com/fh/files/misc/professional_machine_learning_engineer_exam_guide_english_new.pdf) é a fonte do escopo. A prova não cobra código direto. Python e SQL bastam para ler um trecho que apareça na questão.

Dura 2 horas, tem 50 a 60 questões e a taxa publicada é US$ 200, mais imposto onde houver. Idiomas: inglês e japonês. Vale 2 anos. Não há pré-requisito. A experiência que o Google recomenda é de 3 anos ou mais na indústria, incluindo 1 ano ou mais desenhando e operando solução no Google Cloud.

A preparação publicada na página da certificação:

1. O guia do exame, antes de abrir curso.
2. A trilha Professional Machine Learning Engineer no Google Skills, linkada nessa página. Ela junta curso, lab e skill badge. Completar a trilha não emite a certificação.
3. As questões de exemplo.
4. Prática no Free Tier do Google Cloud, porque o exame fala o nome do produto. Sem um pipeline pequeno de verdade, o guia vira lista de marcas.

## Por onde começar

Para quem lê este ebook e quer uma credencial, a ordem é esta.

1. Feche o mecanismo no capítulo de tokens e o mapa na [arquitetura de referência](../arquitetura/referencia.md). As provas cobram produto em cima desse desenho.
2. Na Anthropic, siga os seis cursos da Academy na ordem acima. Se a empresa entrar no Partner Network, abra o guia de **Developer – Foundations** e só então marque a prova.
3. No Google, faça a trilha e o guia de **Generative AI Leader**. Se quiser a credencial em português logo, essa é a prova. Em seguida entre na trilha de **Professional Machine Learning Engineer** junto com um projeto curto no Google Cloud. Essa é a prova que conversa com o cargo de AI Engineer.

!!! question "Para fixar"

    1. Qual exame da Anthropic descreve o trabalho de integrar API, ferramenta e agente, e o que a página de elegibilidade exige para você poder marcá-lo?
    2. Qual exame do Google dá para fazer em português, e qual é o de engenharia de ML e IA generativa?
    3. O que o badge da Claude Academy registra, e o que a prova da Pearson registra de diferente?

## Referências

- [Claude Academy](https://academy.claude.com/) e o [catálogo de cursos](https://academy.claude.com/courses). Estudo público e gratuito.
- [FAQ da Claude Academy](https://academy.claude.com/help). Badge de conclusão e certificação são programas diferentes.
- [Certificações de parceiros](https://anthropic-partners.skilljar.com/page/partner-certifications), [FAQ do programa](https://anthropic-partners.skilljar.com/page/faq-certifications) e [elegibilidade](https://anthropic-partners.skilljar.com/page/certification-eligibility). Catálogo, taxa, nota, validade e quem pode prestar.
- [Generative AI Leader](https://cloud.google.com/learn/certification/generative-ai-leader) e o [guia do exame](https://services.google.com/fh/files/misc/generative_ai_leader_exam_guide_english.pdf).
- [Professional Machine Learning Engineer](https://cloud.google.com/learn/certification/machine-learning-engineer) e o [guia do exame](https://services.google.com/fh/files/misc/professional_machine_learning_engineer_exam_guide_english_new.pdf).
