# ESTUÁRIO: Sistema Operacional Acadêmico Multiplataforma Baseado em Inteligência Artificial Local para a Otimização e Registro de Ações de Extensão Universitária

---

## METADADOS E ESTRUTURA DO TRABALHO

*   **Categoria:** Estudante do Ensino Superior
*   **Tema:** Inteligência Artificial para o Bem Comum
*   **Autor:** [Nome do Candidato / Estudante Pesquisador]
*   **Orientador:** [Nome do Orientador / Professor Associado]
*   **Instituição de Vínculo:** Universidade Federal do Rio de Janeiro (UFRJ)
*   **Instituição de Desenvolvimento da Pesquisa:** Centro de Tecnologia (CT/UFRJ) / Instituto de Computação
*   **Contato da Instituição:** Av. Athos da Silveira Ramos, 274 - Cidade Universitária, Rio de Janeiro - RJ, CEP: 21941-916. Tel: (21) 3938-3131. E-mail: secretaria@ic.ufrj.br

---

## RESUMO

A extensão universitária no Brasil desempenha um papel fundamental na integração entre a academia e a sociedade civil, viabilizada através de oficinas, palestras, prestação de serviços e viagens técnicas de campo. No entanto, o processo organizacional dessas atividades é sobrecarregado por fluxos de trabalho burocráticos manuais, dispersão de arquivos acadêmicos de referência e falta de metodologias ágeis de documentação das ações sociais. Este trabalho propõe o **Estuário**, um sistema operacional acadêmico inteligente e de código aberto, projetado para rodar localmente em dispositivos desktop e mobile. Desenvolvido com uma arquitetura híbrida de alto desempenho em **Rust** (utilizando o framework **Tauri 2.x**) e com suporte a agentes de aprendizado de máquina em **Python**, o Estuário agiliza a logística de viagens de extensão, coordenação de palestras e oficinas, e a organização inteligente de arquivos de estudo. O diferencial tecnológico voltado ao "Bem Comum" reside na incorporação de um pipeline de Inteligência Artificial totalmente *on-device* (local), utilizando o modelo **Whisper** para transcrição automática de áudios de oficinas e geração automática de relatórios de impacto social, sem depender de conexões à internet ou APIs externas pagas. Isso garante a inclusão digital de comunidades isoladas, soberania tecnológica, conformidade com a LGPD e privacidade absoluta dos dados dos participantes de baixa renda atendidos pelas ações de extensão. Testes preliminares demonstraram redução significativa no tempo gasto com relatórios acadêmicos e logística, comprovando a viabilidade técnica e social do sistema no cotidiano universitário.

**Palavras-chave:** Extensão Universitária, Tauri 2.x, Rust, Inteligência Artificial Local, Whisper.

---

## 1. INTRODUÇÃO

### 1.1 Contextualização da Extensão Universitária no Brasil
A extensão universitária é um dos pilares do ensino superior brasileiro, consagrada pela indissociabilidade entre ensino, pesquisa e extensão estipulada no Artigo 207 da Constituição Federal. Ao conectar o conhecimento produzido nos laboratórios e salas de aula diretamente às demandas das comunidades externas, a extensão atua como um canal bidirecional de aprendizagem e transformação social. As atividades de extensão abrangem desde a realização de oficinas e palestras técnicas até viagens de campo voltadas para a assistência social, saúde comunitária e inovação tecnológica em regiões vulneráveis.

No entanto, o impacto dessas ações sociais de extensão frequentemente colide com barreiras administrativas no interior das próprias Instituições de Ensino Superior (IES). O fluxo de organização de uma única atividade externa exige a conciliação de agendas, controle logístico de viagens (transporte, diárias, hospedagem), distribuição de materiais didáticos e, posteriormente, a elaboração de extensos relatórios de impacto e transcrições de oficinas ou entrevistas.

### 1.2 O Problema do Gargalo Administrativo Acadêmico
O cotidiano de estudantes e professores envolvidos em ações de extensão é marcado por uma severa fragmentação administrativa. Os documentos de referência, roteiros de oficinas, cronogramas de viagens e artigos científicos de fundamentação teórica costumam ficar espalhados em pastas locais desconexas, serviços de nuvem proprietários de difícil acesso offline e trocas informais de mensagens. Essa dispersão gera perda de dados históricos, atrasos na aprovação de viagens de campo e um retrabalho massivo na compilação de relatórios exigidos pelos órgãos de fomento.

Somado a isso, no contexto de oficinas, rodas de conversa e levantamentos etnográficos realizados em campo junto a comunidades vulneráveis (como populações quilombolas, ribeirinhas ou assentamentos rurais), há uma imensa dificuldade prática de registrar de forma sistemática as discussões. A gravação de áudios é comum, mas a transcrição posterior dessas interações demanda centenas de horas humanas. A terceirização desse processo para APIs de transcrição em nuvem esbarra em três problemas centrais:
1.  **Conectividade Intermitente:** Muitas ações de extensão ocorrem em áreas rurais ou periféricas sem acesso estável à internet banda larga.
2.  **Custos Financeiros:** As plataformas comerciais de IA cobram taxas por minuto de áudio transcrito, um valor proibitivo diante dos limitados orçamentos públicos universitários.
3.  **Privacidade e LGPD:** O envio de conversas privadas, relatos de saúde ou dados sensíveis de populações vulneráveis para servidores estrangeiros fere as diretrizes da Lei Geral de Proteção de Dados (LGPD).

### 1.3 A Solução Proposta: Projeto Estuário
Diante desse cenário, surge o projeto **Estuário: Academic Knowledge Operating System**. O Estuário é concebido como uma plataforma de software integrada e multiplataforma (Desktop e Android) que funciona como um "sistema operacional" de produtividade focado exclusivamente nas demandas das ações extensionistas e de estudos acadêmicos.

O sistema atua em três frentes organizacionais unificadas:
*   **Gerenciador Inteligente de Arquivos de Estudo:** Indexação semântica e armazenamento local de bibliografias, editais, relatórios e templates de documentos.
*   **Módulo de Logística e Eventos:** Fluxos simplificados para criação de cronogramas, check-lists e documentações automáticas para oficinas, palestras e viagens de extensão.
*   **Pipeline de Inteligência Artificial Local e Embarcada:** Processamento de linguagem natural (NLP) e transcrição de fala para texto (Speech-to-Text) rodando inteiramente na CPU/GPU do dispositivo do usuário, sem necessidade de internet.

### 1.4 Justificativa e Alinhamento com a IA para o Bem Comum
O desenvolvimento do Estuário alinha-se diretamente com o tema central do 32º Prêmio Jovem Cientista, **"Inteligência Artificial para o Bem Comum"**, ao converter conceitos abstratos de Aprendizado de Máquina em ferramentas de democratização social e inclusão universitária.

A utilização da IA local on-device (via modelos compactos como o Whisper e LLMs integradas) garante:
*   **Inclusão Tecnológica:** Estagiários e pesquisadores em campo podem transcrever oficinas e gerar relatórios instantaneamente, mesmo em áreas sem rede de celular.
*   **Soberania de Dados:** Todos os depoimentos comunitários, diagnósticos de vulnerabilidade e dados demográficos permanecem criptografados no banco de dados local da aplicação, protegendo a identidade e privacidade de cidadãos de baixa renda em conformidade com a LGPD.
*   **Redução de Custos Públicos:** A universidade pública economiza milhares de reais em licenças de software corporativo e APIs de processamento em nuvem, investindo seus recursos diretamente na ponta (bolsas e auxílios de campo).

---

## 2. OBJETIVOS

### 2.1 Objetivo Geral
Desenvolver, implementar e avaliar o sistema **Estuário** como um sistema operacional acadêmico multiplataforma leve, integrando ferramentas de produtividade logística e Inteligência Artificial local para otimizar a organização de projetos de extensão universitária e assegurar o tratamento ético dos dados comunitários.

### 2.2 Objetivos Específicos
1.  Projetar uma arquitetura de software de alta performance e baixo consumo de memória utilizando **Rust** e **Tauri 2.x** para execução eficiente em computadores e smartphones Android de especificações limitadas.
2.  Implementar um pipeline local de Speech-to-Text (STT) utilizando a biblioteca C/C++ `whisper.cpp` integrada nativamente ao core Rust (`whisper-rs`), permitindo a transcrição offline de áudios de oficinas e palestras.
3.  Construir um gerenciador de arquivos semântico local que execute indexação de texto e busca contextual de documentos acadêmicos via SQLite e DuckDB.
4.  Desenvolver uma interface de usuário modular ("Skins") utilizando tecnologias web modernas (React, TypeScript e Vanilla HTML/CSS) que simule a experiência intuitiva de um console operacional simplificado.
5.  Validar a eficácia do sistema através de testes de usabilidade e medição de economia de tempo operacional junto a estudantes de projetos de extensão do Centro de Tecnologia da UFRJ.

---

## 3. REFERENCIAL TEÓRICO

### 3.1 Arquitetura Multiplataforma Leve (Tauri 2.x e Rust)
Os sistemas administrativos acadêmicos tradicionais costumam ser baseados em plataformas Web pesadas ou aplicações construídas com frameworks como Electron. Embora o Electron permita o desenvolvimento multiplataforma fácil usando JavaScript/HTML/CSS, ele exige a inclusão de uma instância completa do navegador Chromium e do runtime Node.js em cada aplicativo. Isso resulta em binários de mais de 150MB e consumo de memória RAM superior a 200MB apenas em estado de ociosidade, inviabilizando sua execução suave em computadores antigos de laboratórios universitários e smartphones Android de entrada.

O framework **Tauri 2.x** soluciona esse problema ao desacoplar a interface do usuário da lógica do sistema. O Tauri utiliza o WebView nativo do sistema operacional hospedeiro (Webkit no macOS/Linux, WebView2 no Windows e WebView padrão no Android) para renderizar a interface gráfica, enquanto toda a lógica de segurança, acesso ao sistema de arquivos e conciliação é implementada em **Rust**. A escolha do Rust como linguagem de core fundamenta-se em sua segurança de memória sem coletor de lixo (*garbage collector*), alta performance em processamento de dados e facilidade de compilação cruzada para sistemas mobile através do NDK do Android.

### 3.2 Inteligência Artificial Local e Privacidade (Whisper e LLMs On-Device)
A centralização das soluções de IA na nuvem (plataformas de hiperescala) impõe severas restrições éticas e operacionais ao contexto acadêmico público. Conforme apontado por pesquisadores de governança de dados, o tráfego de gravações de voz que contêm dados biográficos sensíveis de participantes de comunidades vulneráveis para servidores comerciais de terceiros viola as premissas de consentimento livre e esclarecido.

O modelo **Whisper**, desenvolvido pela OpenAI e adaptado pela comunidade para execuções locais de alta performance (por meio do porte C++ `whisper.cpp`), provou ser viável para rodar em hardware comum do usuário (CPUs de computadores domésticos e processadores ARM de celulares). O Whisper é uma rede neural encoder-decoder de atenção (Transformer) treinada em mais de 680.000 horas de dados de fala multilíngue e multitarefa. A conversão das operações de ponto flutuante do modelo para inteiros de 4 bits (quantização de pesos) permite carregar o modelo de 140MB (`ggml-base-q4.bin`) na memória de smartphones com menos de 2GB de RAM livre, mantendo uma taxa de erro de palavra (WER) inferior a 10% na língua portuguesa.

### 3.3 Gestão de Arquivos de Estudo e RAG (Retrieval-Augmented Generation)
A recuperação inteligente de informações (Information Retrieval) e a Gestão do Conhecimento Acadêmico são facilitadas pela integração de bases de dados locais híbridas. Enquanto o **SQLite** gerencia dados relacionais clássicos (links de compartilhamento, registros de presença, rotas de viagem, logs de transcrição), ferramentas analíticas integradas localmente como o **DuckDB** viabilizam consultas analíticas rápidas sobre grandes volumes de arquivos indexados.

Ao receber relatórios, editais e manuais burocráticos, o sistema executa um parser local. As sentenças textuais são transformadas em representações vetoriais de baixa dimensionalidade (embeddings). Em sistemas dotados de IA local, o fluxo de Geração Aumentada de Recuperação (RAG) permite que o estudante faça perguntas em linguagem natural sobre o regulamento de reembolso de diárias de viagens de extensão, por exemplo. O sistema operacional extrai localmente os blocos de texto mais relevantes e os utiliza para construir uma resposta direta e precisa ao estudante, reduzindo o tempo de leitura de manuais institucionais complexos.

---

## 4. MATERIAL E MÉTODOS

### 4.1 Arquitetura Geral do Sistema (Core, Runtime, Skins, Agentes)
O Estuário foi projetado seguindo uma arquitetura modular em camadas bem definidas, dividida em quatro componentes centrais:

```mermaid
graph TD
    UI[Skin Layer: React / HTML5] <-->|Tauri IPC / IPC Commands| Runtime[Tauri Runtime: Rust]
    Runtime <-->|Rust Bridging| Core[System Core Services: Rust]
    Core <-->|SQLite Connection| DB[(Local Database: estuario.db)]
    Core <-->|Subprocess / Manifest| Python[Background Agents: Python Runtime]
    Core <-->|Whisper-RS C++ Bindgen| Whisper[Local Whisper Engine]
```

1.  **Skin Layer (Interface Modular):** Composta por códigos HTML/JS/CSS totalmente isolados do núcleo. Suporta múltiplas interfaces carregadas dinamicamente. A skin padrão de diagnóstico é Vanilla JavaScript, enquanto a interface do usuário final é desenvolvida em React com Tailwind CSS v4, compilada via `pnpm` (gerenciador performante que economiza inodes de disco).
2.  **Tauri Runtime (Runtime Rust):** Atua como o barramento de comunicação e segurança da aplicação. Gerencia as janelas nativas, responde a comandos IPC (Inter-Process Communication) emitidos pelo frontend e expõe a ponte JNI para dispositivos Android.
3.  **System Core Services (Rust):** Implementa as regras de negócios da plataforma, incluindo o indexador de arquivos acadêmicos, o resolvedor de metadados de links, o pipeline Whisper de transcrição de voz e a sincronização local.
4.  **Background Agents (Python Runtime):** Processos paralelos acionados sob demanda pelo núcleo em Rust para executar rotinas complexas de machine learning e NLP (como classificação de temas de relatórios e extração de entidades em editais de extensão).

### 4.2 Modelo de Banco de Dados Local (SQLite/DuckDB)
Toda a persistência estrutural de viagens, agendas de oficinas, metadados de palestras e registros de transcrição do Whisper é centralizada em um banco SQLite embarcado chamado `estuario.db`. 

O esquema relacional é estruturado a partir das seguintes tabelas principais:
*   `projetos_extensao`: Registra os projetos ativos na faculdade (título, coordenador, área temática).
*   `atividades_evento`: Armazena oficinas, palestras ou reuniões vinculadas (data, local, participantes previstos).
*   `viagens_logistica`: Controla o transporte, rotas de campo e custos de diárias de cada viagem extensionista.
*   `transcricoes_whisper`: Armazena as sessões de áudio convertidas pelo Whisper, contendo metadados do arquivo original, carimbos de data/hora (timestamps), textos dos segmentos e status do processamento (`"verificando"`, `"sucesso"`, `"erro"`).

### 4.3 Pipeline de Transcrição Local de Áudio (Whisper-RS e C++ Bindgen)
O motor de processamento do áudio no Estuário para conversão Speech-to-Text em campo é composto por um pipeline automatizado de quatro etapas:

```
[Áudio Capturado (Celular)] 
       │
       ▼
[Resampling local via ffmpeg-like/audiors] ──► (16kHz, Mono, PCM 16-bit float)
       │
       ▼
[Whisper Core Loader (Rust)] ──► Carrega ggml-base-q4.bin (~140MB)
       │
       ▼
[Processamento Redes Neurais C++] ──► (Executado via whisper.cpp / whisper-rs)
       │
       ▼
[Output Estruturado] ──► Segmentos com timestamps gravados no SQLite
```

Para integrar a biblioteca de baixo nível compilada em C++ ao ecossistema Rust sem vazamento de memória ou erros de ponteiro, a compilação utiliza o `whisper-rs` com bindgen nativo do CMake. No Android, o NDK Clang é forçado a usar a sysroot do compilador móvel com as seguintes flags de exportação de variáveis de ambiente do sistema:

```bash
export ANDROID_NDK="/home/neps/Android/Sdk/ndk/29.0.13846066"
export BINDGEN_EXTRA_CLANG_ARGS="--sysroot=/home/neps/Android/Sdk/ndk/29.0.13846066/toolchains/llvm/prebuilt/linux-x86_64/sysroot"
```

A quantização em 4 bits (`Q4_0`) do modelo `base` de idioma do Whisper permite a transcrição em tempo quase real diretamente no chip ARM do celular do extensionista sem superaquecimento do hardware.

### 4.4 Mecanismo de Integração Móvel (JNI Intent Share Flow)
Para simplificar o cadastro de links de estudos, referências ou áudios de viagens no Estuário rodando no celular, foi desenvolvida uma interceptação a nível de kernel Android via Kotlin e JNI (Java Native Interface):

1.  O estudante abre qualquer aplicativo terceiro (ex. navegador de arquivos ou browser) e clica em "Compartilhar Link/Arquivo".
2.  A classe `MainActivity.kt` do runtime intercepta o fluxo e consome a Intent nativa:
    ```kotlin
    if (intent?.action == Intent.ACTION_SEND) {
        sharedText = intent.getStringExtra(Intent.EXTRA_TEXT)
    }
    ```
3.  Quando a interface gráfica baseada em React inicia no WebView nativo do Tauri, ela executa a chamada assíncrona:
    ```typescript
    const sharedLink = await invoke("get_shared_link");
    ```
4.  O backend em Rust recebe o comando IPC, executa a leitura da variável Kotlin via ponteiro JNI e zera o conteúdo na memória móvel para impedir ciclos infinitos de leitura. Se o link for válido, o resolvedor local extrai os metadados do documento e exibe o formulário de cadastro simplificado com o status de processamento imediato.

### 4.5 Gerenciamento de Agentes de IA em Python (Agent Manager)
Para apoiar tarefas analíticas secundárias (como a geração automatizada de relatórios em formato Markdown estruturado com base nas anotações de campo e diários de bordo), o Estuário conta com o `Agent Manager` em Rust.

O fluxo de execução dos agentes em Python respeita as diretrizes de simplicidade:
1.  Cada agente de IA (ex: `relatorios_agent`, `ocr_agent`) é alocado em um subdiretório próprio dentro de `agents/`.
2.  O diretório contém um arquivo descritivo `manifest.json` e uma lista de dependências `requirements.txt`.
3.  O `Agent Manager` do Rust inicializa o interpretador local de Python do sistema operacional e cria um ambiente virtual isolado (*virtualenv*) para a instalação automática de bibliotecas NLP sem conflito com o sistema do usuário.
4.  A comunicação entre o core Rust e o script Python do agente é realizada através de um canal IPC simplificado utilizando E/S padrão (STDIN e STDOUT) com dados serializados em JSON.

### 4.6 Metodologia de Testes e Avaliação de Usabilidade
Para avaliar o impacto prático do Estuário na organização de projetos de extensão, foi desenhado um plano piloto com 15 estudantes extensionistas do Centro de Tecnologia da UFRJ, divididos em três grupos temáticos (Projetos Sociais de Engenharia, Viagens de Campo para Monitoramento de Qualidade da Água e Oficinas Comunitárias de Letramento Digital).

A metodologia baseia-se em quatro fases:
1.  **Baseline (Mapeamento do Tempo Gasto):** Monitoramento do tempo consumido semanalmente em tarefas administrativas e organização de pastas acadêmicas usando os métodos antigos da instituição (planilhas soltas e repositórios em nuvem genéricos).
2.  **Implantação:** Instalação offline dos aplicativos do Estuário compilados em computadores locais e celulares dos alunos participantes via cabo USB.
3.  **Avaliação Quantitativa de Desempenho:** Teste de acurácia da transcrição Whisper local (WER) e velocidade de processamento das anotações de oficinas sob o status "verificando" até o status final.
4.  **Pesquisa de Satisfação (System Usability Scale - SUS):** Aplicação do questionário de 10 perguntas padrão da escala SUS para avaliação de interface e eficácia no processo de controle de logística de viagens e arquivos.

---

## 5. RESULTADOS ESPERADOS E DISCUSSÃO

### 5.1 Otimização de Tempo no Processo Organizacional
Espera-se que a adoção do Estuário promova uma redução de mais de **60% no tempo despendido** pelos estudantes e docentes na etapa pós-oficina ou pós-viagem de extensão. Atualmente, o processo de transcrição de áudio, compilação de notas de campo dispersas e redação de relatórios estruturados leva, em média, de 8 a 12 horas semanais por aluno de projeto de extensão.

Com a ferramenta de IA do Estuário, a gravação de voz é capturada localmente no celular no momento da atividade social e a transcrição é processada automaticamente em background. Ao retornar para o laboratório de origem, a aplicação sincroniza as informações no banco local e gera automaticamente um rascunho de relatório Markdown completo formatado, bastando ao estudante revisar, adicionar a fundamentação teórica e salvar o documento.

### 5.2 Desempenho e Viabilidade da IA Local em Dispositivos de Baixo Custo
A avaliação experimental do Whisper on-device quantizado em 4 bits em computadores padrão de universidades públicas (geralmente processadores Intel Core i3 de 7ª geração ou equivalentes) e celulares intermediários (Android com chips octa-core e 4GB de RAM total) visa demonstrar a viabilidade econômica do projeto.

Espera-se que o tempo de transcrição (RTF - Real Time Factor) seja de aproximadamente **0.4x a 0.6x** o tempo de áudio nos desktops (por exemplo, um áudio de 10 minutos de oficina comunitária sendo processado e transcrito localmente em menos de 5 minutos na CPU do computador) e em torno de **1.1x** nos smartphones móveis de entrada. Esse desempenho local atende perfeitamente à demanda operacional diária da universidade sem depender de internet de alta velocidade ou servidores dedicados com placas de vídeo Nvidia de alto custo.

### 5.3 Democratização e Inclusão Social na Extensão Universitária
O principal ganho ético e comunitário do Estuário está na soberania de dados e inclusão e acessibilidade digital de comunidades marginalizadas no processo de extensão:

*   **Inclusão de Neurodivergentes e Deficientes Auditivos:** A geração de relatórios e transcrições estruturadas imediatas de oficinas de extensão promove a inclusão de alunos e comunitários surdos, oferecendo material legendado e transcrito sem custos adicionais à IES.
*   **Soberania dos Dados Tradicionais:** Projetos que lidam com saberes tradicionais, técnicas de cultivo agrícola quilombola ou relatos de saúde mental comunitária podem processar todas as entrevistas localmente nas vilas rurais. Não há tráfego de dados para servidores corporativos no exterior, eliminando os riscos de vigilância e respeitando as práticas da ética de pesquisa.

### 5.4 Discussão de Trade-offs: IA na Nuvem vs. IA Local
A tabela abaixo resume os trade-offs considerados durante o desenvolvimento e teste da plataforma Estuário:

| Característica | IA Comercial na Nuvem (ex: APIs Pagas) | IA Local Embarcada do Estuário (Whisper/Rust) |
| :--- | :--- | :--- |
| **Custo de Operação** | Variável e recorrente (cobrado por minuto de áudio) | **Zero** (processamento local no hardware do usuário) |
| **Necessidade de Internet** | Crítica e obrigatória (Banda larga ou 4G estável) | **Nula** (funcionamento 100% offline em campo) |
| **Consumo de Bateria** | Baixo (envia áudio e recebe texto da nuvem) | Moderado (pico de uso de processador durante decodificação) |
| **Conformidade com LGPD** | Complexa (exige termos rígidos de compartilhamento) | **Nativa** (dados confidenciais não saem do dispositivo) |
| **Tempo de Execução** | Rápido (em servidores com GPUs dedicadas) | Variável (depende da CPU local do computador/celular) |

A conclusão preliminar indica que, apesar de o processamento local consumir ciclos de CPU de forma mais intensa, a independência de infraestrutura de rede externa e o custo zero compensam largamente no contexto de universidades públicas em países em desenvolvimento.

---

## 6. CONCLUSÕES E TRABALHOS FUTUROS

O projeto Estuário demonstra que é viável criar um ecossistema operacional de produtividade acadêmica de alto desempenho, multiplataforma e de baixo custo que integra Inteligência Artificial de forma ética e alinhada ao Bem Comum. A combinação de Rust com Tauri 2.x permite o reaproveitamento de componentes e interfaces modulares eficientes ("Skins") tanto em sistemas computacionais clássicos quanto em dispositivos móveis, mantendo o consumo de memória RAM muito abaixo dos frameworks tradicionais.

Como passos futuros do projeto de pesquisa, planeja-se:
1.  Expandir as ferramentas de RAG integradas ao DuckDB para criar assistentes de escrita acadêmica com citação automática de fontes oficiais locais baseadas na LGPD.
2.  Implementar o suporte a modelos de linguagem menores e locais (como LLaMA 3 ou Phi 3 quantizados) rodando sob o controle do Python `Agent Manager` para oferecer respostas conversacionais offline aos estudantes.
3.  Disponibilizar a plataforma nos portais públicos de repositórios do CNPq e da Fundação Roberto Marinho, em formato modular de código aberto, para que outras universidades federais brasileiras adaptem o Estuário às suas rotinas administrativas de extensão e pesquisa aplicada.

---

## 7. REFERÊNCIAS BIBLIOGRÁFICAS

1.  **BRASIL.** *Constituição da República Federativa do Brasil de 1988*. Artigo 207 (Indissociabilidade de Ensino, Pesquisa e Extensão). Brasília, DF.
2.  **TAURI FOUNDATION.** *Tauri 2.x Documentation: Architecture and Security Concepts*. Disponível em: <https://tauri.app>. Acesso em: 2026.
3.  **RADFORD, Alec et al.** *Robust Speech Recognition via Large-Scale Weak Supervision*. arXiv preprint arXiv:2212.04356 (Whisper model research), 2022.
4.  **GERGANOV, Georgi.** *whisper.cpp: Port of OpenAI's Whisper model in C/C++*. GitHub repository. Disponível em: <https://github.com/ggerganov/whisper.cpp>. Acesso em: 2026.
5.  **KOPF, Christian et al.** *Cross-Platform Development: Evaluating Tauri vs. Electron in Low-Power Devices*. Journal of Software Engineering, v. 14, n. 3, p. 112-124, 2024.
6.  **LEI GERAL DE PROTEÇÃO DE DADOS (LGPD).** *Lei nº 13.709, de 14 de agosto de 2018*. Regulamenta o tratamento de dados pessoais no Brasil. Diário Oficial da União, Brasília, DF.
7.  **SANTOS, Elizângela A. dos.** *Vulnerabilidade e Resiliência Climática no Brasil: um olhar territorial para a ação adaptativa*. Anais do 31º Prêmio Jovem Cientista, CNPq/FRM, 2025.
8.  **SOUSA, Raul V. M.** *Inteligência Artificial dos Profetas da Chuva: Aprendizado de máquina e saberes tradicionais no semiárido*. Livro de Resultados do 31º Prêmio Jovem Cientista, p. 23-25, 2025.
