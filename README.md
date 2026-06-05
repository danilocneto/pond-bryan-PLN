# Ferramentas em nuvens comerciais que fornecem soluções de PLN

**Danilo de Castro Neto - T18**


Um dos maiores serviços de nuvem do mercado, a AWS, possui uma ferramenta chamada Amazon Comprehend. Esta ferramenta possui uma série de funcionalidades que aplicam PLN para examinar e analisar um documento ou conjunto de documentos para coletar insights sobre ele. O serviço desenvolve insights por meio do reconhecimento de entidades, frases importantes, linguagem, sentimentos e outros elementos comuns de um documento. Use o Amazon Comprehend para criar novos produtos com base na compreensão da estrutura dos documentos. Por exemplo, usando o Amazon Comprehend, você pode pesquisar menções de produtos em feeds de redes sociais ou fazer uma varredura em um repositório inteiro de documentos em busca de frases-chave.

## Tipos de insights analisados pelo Amazon Comprehend

- **Entidades:** referências aos nomes de pessoas, lugares, itens e locais contidos em um documento.
- **Frases-chave:** frases que aparecem em um documento. Por exemplo, um documento sobre um jogo de basquete pode retornar os nomes das equipes, o nome do local e o score final.
- **Informações de identificação pessoal (PII):** dados pessoais que podem identificar um indivíduo, como endereço, número de conta bancária ou número de telefone.
- **Idioma:** o idioma dominante de um documento.
- **Sentimento:** o sentimento dominante de um documento, que pode ser positivo, neutro, negativo ou misto.
- **Sentimento direcionado:** os sentimentos associados a entidades específicas em um documento. O sentimento de cada ocorrência de entidade pode ser positivo, negativo ou misto.
- **Sintaxe:** as partes do discurso de cada palavra no documento.


## 1. Case da FINRA 

Uma aplicação relevante de Comprehend dentro do mercado é a empresa FINRA, que faz uso da ferramenta para insights de Entidades, ou seja, o modelo aplica PLN para extrair rapidamente indivíduos e organizações mencionados nos documentos, cruzar as entidades extraídas com seus próprios registros internos, sinalizar indivíduos de interesse e detectar similaridades entre documentos.

A FINRA é a principal organização de autorregulação do mercado financeiro americano sem fins lucrativos e operando de forma independente. A Organização atua sob a supervisão da SEC (Securities and Exchange Commission) para proteger investidores e garantir a integridade das corretoras. A FINRA recebe milhões de documentos com dados não estruturados para apoiar processos investigativos, principalmente relacionados à questões de compliance no setor imobiliário. Investigadores e auditores precisavam revisar documentos manualmente, página por página, ou realizar buscas muito segmentadas para encontrar o que precisavam. Para agilizar estes processos, que era um grande gargalo operacional dentro da organização, a FINRA utilizou o Comprehend, de modo que os investigadores sejam capazes de extrair entidades nomeadas, cruzar com registros da FINRA e sinalizar indivíduos de interesse em segundos por documento, em vez de horas de leitura manual.

### Pipeline técnico

Para aplicar o Comprehend, os documentos não estruturados recebidos pela FINRA são armazenados no Amazon S3, onde a chegada de um novo lote dispara automaticamente, via AWS Lambda e Step Functions, um job assíncrono no Amazon Comprehend que aplica NER sobre cada documento e retorna um JSON estruturado com todas as entidades detectadas, nomes de pessoas e organizações, junto de seus scores de confiança. Essas entidades extraídas são então cruzadas contra o CRD (Central Registration Depository), o cadastro interno com dados de cerca de 640 mil corretores registrados, em um processo de entity matching que reconcilia variações de grafia como "J. Doe" e "John Doe" para determinar se se referem à mesma pessoa do mundo real. Documentos com matches positivos são priorizados e roteados automaticamente para a fila dos investigadores, enquanto todo o output é indexado no Amazon Redshift para consultas analíticas históricas e auditado via AWS CloudTrail, transformando um processo que antes exigia leitura manual página a página em um pipeline de triagem regulatória que opera em segundos por documento, em escala de milhões de arquivos.

### Requisições HTTP vs. SDK

Em relação às requisições HTTP diretas em detrimento de bibliotecas específicas do fabricante, não há informação pública disponível sobre como a FINRA implementou especificamente essa camada. O que a documentação oficial da AWS afirma é que ambas as abordagens são tecnicamente viáveis: a padrão, via SDK (boto3), abstrai toda a autenticação e é a recomendada pela AWS para a maioria dos cenários. A alternativa, via HTTP direto com AWS Signature Version 4 (SigV4), exige a implementação manual da assinatura de cada requisição e é indicada principalmente quando não existe SDK disponível para a linguagem utilizada ou quando se requer controle total sobre as requisições. Para um pipeline regulatório de alta escala como o da FINRA, a adoção de HTTP direto faria sentido em um cenário de integrações com sistemas legados, o que seria um cenário improvável uma vez que a AWS oferece SDKs maduros para as principais linguagens corporativas.


## 2. Case da ExxonMobil

A ExxonMobil é a maior empresa de capital aberto do setor de petróleo e gás do mundo. Ela atua em escala global na cadeia de energia, operando principalmente na exploração, produção, refino, petroquímica e no desenvolvimento de soluções de energia. O grupo de MRO (Manutenção, Reparo e Operações) da ExxonMobil supervisiona um volume significativo de transações de procurement globalmente. Uma parcela expressiva dessas transações é de natureza "spot", ou seja, compras pontuais de itens consumíveis de baixo custo.

O grande gargalo da companhia era que ela possuía contratos negociados com fornecedores, ou seja, preços e condições já acordados, porém os contratos ficavam subutilizados porque os compradores não conseguiam associar automaticamente o que precisavam comprar ao contrato correto. Quando um comprador descrevia um item em texto livre no sistema de eProcurement, sem uma descrição padronizada de catálogo disponível, o sistema não sabia a qual contrato de fornecedor aquela compra deveria ser roteada. Na prática, a compra acabava sendo feita fora do contrato, pagando mais caro do que o preço já negociado, ou então alguém precisava parar o que estava fazendo para identificar manualmente qual contrato se aplicava, tempo esse que claramente poderia estar sendo usado em algo mais estratégico.

O problema central de PLN era a falta de padronização nas descrições dos itens: compradores escreviam em texto livre no sistema de eProcurement (Smart by GEP) e esse texto precisava ser associado automaticamente ao contrato correto com o fornecedor.

Uma das abordagens desenvolvidas com o Amazon ML Solutions Lab usa o Amazon SageMaker para melhorar a identificação dos itens de catálogo mais adequados a partir das entradas em texto livre. Quando descrições de itens de catálogo não estavam disponíveis, o Amazon Comprehend foi usado para criar um modelo de classificação personalizado (bespoke) que mapeia entradas de texto livre para contratos com fornecedores.

### Pipeline técnico

O comprador digita uma descrição em texto livre no sistema de eProcurement da ExxonMobil (Smart by GEP) e, quando não há uma descrição de catálogo padronizada disponível, essa entrada é automaticamente capturada e enviada via Lambda ao Amazon Comprehend, que aplica o classificador customizado e treinado no histórico de compras e no vocabulário técnico de MRO da própria empresa, retornando um JSON com a categoria de contrato prevista e seu score de confiança. Esse output é então passado ao Amazon SageMaker, que executa o matching final entre a categoria identificada pelo Comprehend e o item de catálogo mais adequado dentro daquele contrato de fornecedor, completando o roteamento automático da compra. Nos casos em que o score de confiança do Comprehend fica abaixo de um limiar definido, a requisição é desviada para revisão manual, garantindo que o pipeline não force um match incorreto quando o modelo tem baixa certeza sobre a classificação.

Ao consolidar todas essas transações no novo sistema de procure-to-pay e permitir que usuários acessem o Amazon Business para compras de MRO consumível, a ExxonMobil conseguiu aumentar a automação dessas compras rotineiras e obter maior visibilidade sobre essas transações, além de redução nos custos transacionais.

### Requisições HTTP vs. SDK

Assim como no case da FINRA, não há documentação pública da ExxonMobil detalhando se a integração com o Comprehend foi implementada via SDK (boto3) ou via requisições HTTP diretas com AWS Signature Version 4.

O que se pode afirmar com base na arquitetura descrita é que, neste caso específico, a escolha entre as duas abordagens teria implicações práticas relevantes. O pipeline envolve três serviços encadeados: GEP, Comprehend e SageMaker, onde o GEP é um sistema de eProcurement de terceiros, desenvolvido por uma empresa externa à AWS. Nesse cenário, a preferência por requisições HTTP diretas faria sentido técnico concreto: sistemas legados ou plataformas de terceiros como o GEP frequentemente não têm suporte nativo ao SDK boto3, tornando a chamada HTTP com SigV4 a única forma viável de integração sem introduzir uma camada intermediária adicional.


## Conclusão

Com base nos dois cases apresentados, é possível observar um padrão consistente no uso do Amazon Comprehend como ferramenta de PLN aplicada a problemas reais de negócio: em ambos os cenários, o serviço não opera de forma isolada, mas como camada de inteligência linguística dentro de pipelines mais amplos de dados, sempre integrado a outros serviços AWS como S3, Lambda, Step Functions e SageMaker.

Os casos também evidenciam que as aplicações de PLN via Comprehend se diferenciam substancialmente conforme o problema a ser resolvido. Na FINRA, o foco está na extração de entidades nomeadas para fins regulatórios e investigativos — o modelo precisa identificar quem está mencionado em um documento e se essa pessoa é relevante para uma investigação. Na ExxonMobil, o desafio é semântico e classificatório — o modelo precisa entender o que um comprador quis dizer em linguagem informal e traduzi-lo para a taxonomia formal de contratos corporativos. São problemas linguísticos distintos, mas ambos intratáveis em escala sem PLN.
