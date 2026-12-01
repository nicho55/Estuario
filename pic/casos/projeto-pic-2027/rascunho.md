# Estuário: transcrição automática local de entrevistas de extensão universitária no Museu Virtual do Vale do Ivaí

<!-- Projeto PIC/UEM no roteiro 2026-2027. Gerado e conferido pelo autouem: `python3 pipeline/trabalho.py confere pic/projeto-pic-2027`.
Marcas: [não sei] = falta dado; [hipótese] = não conferido. Nada aqui é resultado medido: tudo o que for número sai da pesquisa. -->

## Resumo

Projetos de extensão que trabalham com memória e patrimônio gravam muitas entrevistas, mas transcrever essas gravações à mão leva horas, e os serviços de transcrição pela internet mandam a voz dos participantes para servidores de terceiros, o que pesa diante da Lei Geral de Proteção de Dados e das regras de ética em pesquisa com pessoas. Este projeto investiga se a transcrição automática feita no próprio computador, sem internet, serve como primeiro rascunho confiável para as entrevistas do Museu Virtual do Vale do Ivaí (MUVVI), ligado ao projeto de extensão Patrimônio em Diálogo do Laboratório de Arqueologia, Etnologia e Etno-história da UEM. Para isso será construído o módulo de transcrição e acervo do Estuário, um aplicativo de código aberto que roda o modelo de reconhecimento de fala Whisper localmente. A pesquisa vai medir a taxa de erro de palavras e o tempo de processamento em computadores comuns, comparando tamanhos de modelo, com atenção especial aos nomes próprios de pessoas e lugares da região, e vai medir quanto tempo uma pessoa leva para revisar a transcrição automática em comparação com transcrever do zero. O material de teste começa por um corpus público de fala em português e por gravações da própria equipe; entrevistas do museu só entram depois do parecer do comitê de ética. Espera-se entregar o software, um conjunto de teste documentado, as medidas obtidas e um protocolo de uso que mantenha os dados dentro do laboratório.

Palavras-chave: Extensão universitária. Transcrição automática. Proteção de dados.

## Introdução

A Constituição Federal estabelece que as universidades obedecem ao princípio da indissociabilidade entre ensino, pesquisa e extensão [@brasil1988]. Na extensão, o estudante aprende ao lidar com problemas reais junto da comunidade, e esse aprendizado ganha força quando a experiência faz sentido para ele, como discute [@almeida2015:n] a partir de Paulo Freire.

O Museu Virtual do Vale do Ivaí (MUVVI) é um desses espaços. Ligado ao projeto de extensão Patrimônio em Diálogo: Arqueologia Pública e Comunicação Museológica, do Laboratório de Arqueologia, Etnologia e Etno-história da UEM (LAEE-UEM), o museu reúne objetos digitalizados, mapas, entrevistas e outros registros sobre a região, e é construído pelos próprios extensionistas. As entrevistas seguem um registro de consentimento livre e esclarecido baseado nas Resoluções nº 466/2012 e nº 510/2016 do Conselho Nacional de Saúde.

Toda entrevista gravada precisa virar texto para ser lida, citada, pesquisada e publicada no acervo. Feita à mão, a transcrição consome muitas horas da equipe. Feita por serviços na internet, ela envia a voz e os relatos dos participantes para empresas de fora, o que exige cuidado diante da Lei Geral de Proteção de Dados Pessoais [@brasil2018] e do sigilo prometido aos participantes de pesquisa em Ciências Humanas e Sociais [@cns2016].

Nos últimos anos surgiram modelos abertos de reconhecimento de fala que podem rodar no computador do próprio pesquisador. O Whisper foi treinado com cerca de 680 mil horas de áudio em vários idiomas e é distribuído com os pesos abertos [@radford2022]. Versões otimizadas, como o whisper.cpp [@gerganov2022] e o faster-whisper [@systran2023], permitem usá-lo sem placa de vídeo dedicada e sem conexão com a internet.

O Estuário é a proposta de um sistema acadêmico de código aberto que junta, num só lugar, a organização dos arquivos de estudo, a logística de ações de extensão e ferramentas de inteligência artificial que rodam no próprio aparelho. Este projeto de iniciação científica trata de uma parte dele: a transcrição local de entrevistas e a organização do acervo resultante.

A pergunta da pesquisa é: a transcrição automática feita no próprio computador produz, para as entrevistas de um projeto de extensão do Vale do Ivaí, um rascunho bom o bastante para reduzir o trabalho de transcrição sem que os dados saiam do laboratório? A hipótese é que sim, mas com erros concentrados em nomes próprios de pessoas e lugares da região e em trechos com ruído ou fala sobreposta, o que exige revisão humana guiada.

## Justificativas

Primeiro, a pesquisa responde a uma necessidade prática da extensão: as entrevistas são parte central do acervo do MUVVI, e transcrevê-las é hoje um gargalo de trabalho. Uma ferramenta que entregue um primeiro rascunho, mesmo imperfeito, libera tempo dos extensionistas para a curadoria e para o contato com a comunidade.

Segundo, a pesquisa trata a proteção de dados como requisito, e não como detalhe. Ao rodar tudo no computador do laboratório, a voz e os relatos dos participantes não passam por servidores de terceiros, o que facilita cumprir a LGPD [@brasil2018] e o compromisso de sigilo das pesquisas em Ciências Humanas e Sociais [@cns2016].

Terceiro, não há medida pública de como esses modelos se saem com a fala do Vale do Ivaí, com seus nomes de lugares, de famílias e de comunidades. Medir isso com método claro, em vez de confiar em números gerais divulgados para o português, é a contribuição científica do projeto.

Quarto, o resultado é reaproveitável: o software será de código aberto, e o conjunto de teste e o protocolo de uso poderão servir a outros projetos da UEM que gravam entrevistas, como os de história oral, educação e saúde.

O projeto se vincula ao projeto de extensão Patrimônio em Diálogo (LAEE-UEM), ao qual o MUVVI pertence, e à área de atuação do orientador [não sei: orientador e vínculo formal a confirmar antes da submissão no SGP].

## Objetivos

### Geral

Avaliar se a transcrição automática executada localmente, sem internet, produz rascunhos úteis das entrevistas de um projeto de extensão universitária, construindo para isso o módulo de transcrição e acervo do sistema Estuário.

### Específicos

- Construir o módulo de transcrição e acervo do Estuário, um aplicativo de computador de código aberto escrito em Rust com Tauri 2 [@tauri2024], que transcreva áudio com o Whisper localmente e guarde o texto com marcação de tempo, permitindo busca.
- Montar um conjunto de teste com transcrições de referência feitas à mão, a partir de um corpus público de fala em português [@ardila2019], de gravações da própria equipe e, depois do parecer ético, de entrevistas do MUVVI.
- Medir a taxa de erro de palavras e o tempo de processamento de diferentes tamanhos do modelo em computadores comuns, registrando à parte os erros em nomes próprios da região.
- Comparar o tempo de revisão de uma transcrição automática com o tempo de transcrever do zero, e escrever um protocolo de uso que mantenha os dados dentro do laboratório.

## Metodologia

A pesquisa combina desenvolvimento de software com avaliação quantitativa e leitura qualitativa dos erros. O desenvolvimento parte de um protótipo de transcrição offline já escrito pelo acadêmico com o faster-whisper [@systran2023], que ainda não foi medido com fala real. Esse protótipo será levado para o aplicativo Estuário, cuja interface roda sobre o Tauri 2 [@tauri2024], com o motor de transcrição baseado no whisper.cpp [@gerganov2022] ou no faster-whisper, escolhido pelo desempenho medido na primeira etapa.

O material de estudo terá três partes, usadas nesta ordem. A primeira é um recorte em português do Common Voice, corpus público de frases lidas por voluntários [@ardila2019], que serve de linha de base. A segunda são gravações feitas pela própria equipe, em conversas semelhantes a entrevistas, com consentimento escrito de quem fala. A terceira são entrevistas do MUVVI, que só serão usadas depois do parecer favorável do Comitê Permanente de Ética em Pesquisa com Seres Humanos da UEM (COPEP), próprio ou do projeto ao qual o PIC se vincula, como exige o Termo de Ciência e Responsabilidade do programa. Todo o processamento das entrevistas será feito no computador do laboratório, sem envio a serviços externos.

Para cada áudio do conjunto de teste será feita uma transcrição de referência à mão, revisada por uma segunda pessoa. A qualidade da transcrição automática será medida pela taxa de erro de palavras, que soma as palavras trocadas, apagadas e inseridas e divide pelo total de palavras da referência. O tempo de processamento será medido como a razão entre o tempo gasto e a duração do áudio, nos computadores disponíveis ao projeto. Os erros em nomes próprios de pessoas, lugares e instituições do Vale do Ivaí serão contados à parte e lidos um a um, para entender onde o modelo falha. Por fim, membros da equipe vão transcrever trechos do zero e revisar trechos já transcritos pela máquina, e o tempo das duas tarefas será comparado.

### Plano de trabalho individual, detalhando as atividades específicas a serem desenvolvidas pelo(s) acadêmico(s)

Acadêmico 1:

| Nº atividade | Descrição da atividade |
|---|---|
| 1) | Leitura e fichamento sobre extensão universitária, história oral, proteção de dados e reconhecimento automático de fala. |
| 2) | Apoio ao orientador na preparação do pedido ao COPEP para uso das entrevistas do MUVVI. |
| 3) | Construção do módulo de transcrição e acervo do Estuário a partir do protótipo existente. |
| 4) | Montagem do conjunto de teste e das transcrições de referência (Common Voice e gravações da equipe). |
| 5) | Medição da taxa de erro de palavras, do tempo de processamento e dos erros em nomes próprios. |
| 6) | Teste com entrevistas do MUVVI e comparação entre revisar e transcrever do zero, após o parecer ético. |
| 7) | Escrita do protocolo de uso, do relatório final e apresentação dos resultados em evento científico. |

## Cronograma

CRONOGRAMA DE EXECUÇÃO (síntese das atividades a serem desenvolvidas no período de 12 meses)

| Nº da Atividade e sua descrição sucinta | 1º | 2º | 3º | 4º | 5º | 6º | 7º | 8º | 9º | 10º | 11º | 12º |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1) Leitura e fichamento | X | X | X |  |  |  |  |  |  |  |  |  |
| 2) Pedido ao COPEP | X | X |  |  |  |  |  |  |  |  |  |  |
| 3) Módulo de transcrição e acervo |  | X | X | X | X |  |  |  |  |  |  |  |
| 4) Conjunto de teste e referências |  |  | X | X | X |  |  |  |  |  |  |  |
| 5) Medições |  |  |  |  | X | X | X |  |  |  |  |  |
| 6) Teste com entrevistas do MUVVI |  |  |  |  |  |  | X | X | X |  |  |  |
| 7) Protocolo, relatório e evento |  |  |  |  |  |  |  |  | X | X | X | X |
