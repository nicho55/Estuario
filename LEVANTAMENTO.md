# Levantamento do Estuário (01/12/2026)

Marcas: [verificado] visto em arquivo ou página; [hipótese] não conferido; [não sei] falta dado.

## 1. O que era o Estuário

- Proposta escrita em junho de 2026 para o **32º Prêmio Jovem Cientista** (CNPq e Fundação Roberto Marinho), tema "Inteligência Artificial para o Bem Comum", categoria Estudante do Ensino Superior. Cópia fiel em `historico/proposta-premio-jovem-cientista-2026.md`; guia do prêmio em `historico/guia-premio-jovem-cientista-2026.md`. [verificado]
- Ideia: um "sistema operacional acadêmico" de código aberto, desktop e Android, em Rust com Tauri 2, que junta arquivos de estudo, logística de extensão (viagens, oficinas, palestras) e IA local (Whisper para transcrever áudio, agentes em Python, busca com SQLite/DuckDB). [verificado]
- O prêmio fechou inscrições em 14/08/2026 e divulgava resultado até novembro de 2026. [verificado no guia] Se a proposta foi enviada: [não sei].

## 2. Onde as coisas estão

| O quê | Onde | Situação |
|---|---|---|
| Proposta e guia do prêmio | `autouem/acervo/trabalhos/premio-jovem-cientista/` (veio do backup `Documentos/Premio_Jovem_Cientista_2026`) | copiados para `historico/` [verificado] |
| Editais 31 e 32 e livro de resultados do prêmio | mesma pasta do acervo | não copiados (PDFs grandes e de terceiros) [verificado] |
| Repositório `nicho55/Estuario` | GitHub, público | **estava vazio**: criado em 21/07/2026 sem nenhum commit [verificado] |
| Código do aplicativo | nada encontrado nesta máquina, na jet-dev, nem em outros repositórios da conta `nicho55` | provavelmente estava no disco do Mint, apagado em 14/10/2026 [hipótese]. O SDK Android citado na proposta existe em `~/Android/Sdk` [verificado] |

## 3. Problemas da proposta antiga (não reaproveitar sem corrigir)

- Diz que a instituição é a **UFRJ** (Centro de Tecnologia, Instituto de Computação), com endereço e telefone de lá. O autor estuda na **UEM, câmpus do Vale do Ivaí (CRV)**. [verificado]
- Afirma que "testes preliminares demonstraram redução significativa no tempo", mas não há registro de teste nenhum. Os números de taxa de erro (abaixo de 10%) e de velocidade (0,4x a 0,6x) também não foram medidos. [verificado: nenhum dado ou código encontrado]
- Descreve um piloto com 15 estudantes do CT/UFRJ que não aconteceu. [verificado pelo item anterior]
- A referência "KOPF, Christian et al. (2024)" não foi conferida e tem cara de inventada; não usar. [hipótese]
- Escopo grande demais para 12 meses de iniciação científica: Android com JNI, RAG, DuckDB, agentes Python e LLM local. Isso fica como roteiro do produto, não como objeto do PIC. [hipótese, a validar com o orientador]

## 4. O que já existe e serve ao Estuário

O autouem (`~/projetos/autouem`) já tem, funcionando, peças que a proposta descrevia como futuras [verificado nos arquivos]:

- `pipeline/transcrever.py`: transcrição offline com faster-whisper (modelo small), ainda não medida com fala real.
- `pipeline/acervo.py` e `pipeline/uemdb.py`: acervo deduplicado por SHA-256 e busca de texto com SQLite FTS5.
- `pipeline/trabalho.py` e `normas/`: geração de documentos nas normas da UEM e da ABNT, agora com o tipo `projeto-pic`.

Leitura possível: o Estuário é a versão produto, para outras pessoas, do que o autouem faz para um aluno só.

## 5. Como o PIC/UEM funciona (fontes oficiais em `pic/fontes-uem/`, baixadas em 01/12/2026)

- PIC/UEM é iniciação científica **sem bolsa**, em moldes semelhantes ao PIBIC. Seleção **permanente**. [verificado]
- **Quem submete é o orientador**, no SGP (sgp.uem.br). Duas janelas por ano: submissão de 01/03 a 30/06 (vigência a partir de 01/09) ou de 01/07 a 31/08 (vigência a partir de 01/11). A próxima janela abre em **01/03/2027**. [verificado: Edital Permanente, CABIC março/2026]
- Orientador: professor efetivo da UEM, mestre ou doutor, T40 ou TIDE, Lattes atualizado. [verificado]
- Acadêmico: graduação na UEM, Lattes atualizado, no máximo 3 reprovações no ano anterior, um projeto de IC por vez, **12 a 20 horas por semana**, inclusive nas férias. [verificado]
- Projeto de 12 meses, conclusão a partir do 10º mês; tem de se vincular a projeto institucional vigente, à área do orientador ou à pós-graduação; recebe parecer do departamento. [verificado]
- Pesquisa com seres humanos ou dados pessoais exige comitê de ética (na UEM, COPEP) e o Termo de Ciência e Responsabilidade assinado pelo orientador. [verificado]
- Certificado só com relatório final (até 30 dias após o fim) e apresentação em evento científico a partir do 6º mês. [verificado]
- Formatação do roteiro 2026-2027: A4, margens 3/3/2/2 cm, Times New Roman 12, justificado, 1,5 no corpo e simples no resumo e nas referências, citações pela NBR 10520:2023 e referências pela NBR 6023:2018. Resumo até 3.000 caracteres com três palavras-chave separadas por ponto. [verificado]

## 6. O que foi feito agora

1. Repositório local `~/projetos/estuario` ligado a `nicho55/Estuario`, com histórico, fontes oficiais e o projeto PIC.
2. No autouem: tipo `projeto-pic` (`normas/tipos/projeto-pic.json`) com o roteiro oficial; o pipeline ganhou tabela, bloco de identificação do PIC, resumo em espaço simples e checagens do roteiro (resumo, palavras-chave, plano de trabalho, cronograma de 12 meses). 8 testes novos, todos passando.
3. Rascunho do projeto PIC reenquadrado para um recorte que cabe em 12 meses e tem vínculo real na UEM: **transcrição local das entrevistas do Museu Virtual do Vale do Ivaí (MUVVI)**, ligado ao projeto de extensão Patrimônio em Diálogo do LAEE-UEM. Referências só das fontes conferidas em 01/12/2026.

## 7. O que falta (decisões do neps)

Ver `pic/casos/projeto-pic-2027/estado.md`.
