# Estuário

Sistema acadêmico de código aberto que roda no próprio computador: organiza arquivos de estudo, apoia ações de extensão e usa inteligência artificial local (transcrição com Whisper) sem mandar dados para fora.

**Situação (01/12/2026):** retomado como projeto de iniciação científica PIC/UEM. Ainda não há código do aplicativo neste repositório. Leia `LEVANTAMENTO.md` primeiro.

## Estrutura

| Pasta | O que tem |
|---|---|
| `LEVANTAMENTO.md` | o que existia, o que se perdeu, problemas da proposta antiga, regras do PIC |
| `historico/` | proposta para o 32º Prêmio Jovem Cientista (junho/2026) e o guia do prêmio, sem alteração |
| `pic/fontes-uem/` | documentos oficiais do PIC/UEM (roteiro 2026-2027, edital permanente, regulamento) e o texto extraído |
| `pic/casos/projeto-pic-2027/` | o projeto PIC: `rascunho.md` (texto), `referencias.json` (obras), `parametros.json` (equipe e vigência), `estado.md` (pendências) |

## Gerar o documento

O projeto é produzido pelo pipeline do autouem, que conhece o roteiro do PIC (tipo `projeto-pic`) e as normas ABNT:

    cd ~/projetos/autouem
    python3 pipeline/trabalho.py confere pic/projeto-pic-2027        # checa estrutura, resumo, cronograma, citações
    python3 pipeline/trabalho.py exporta pic/projeto-pic-2027 --pdf  # gera saida/*.docx e .pdf

A pasta `saida/` fica fora do git: o documento leva o nome completo do acadêmico e este repositório é público.

## Roteiro do produto (fora do PIC)

Logística de viagens e oficinas de extensão, versão Android com compartilhamento de links, busca com recuperação de trechos (RAG) e modelo de linguagem local. Só depois do PIC, e com medidas reais.
