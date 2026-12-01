# Estado: projeto PIC do Estuário

- 01/12/2026: rascunho completo no roteiro PIC 2026-2027; `confere` sem erro; .docx e .pdf (6 páginas) em `saida/` (fora do git). NADA submetido.
- Submissão é do **orientador**, no SGP, de 01/03 a 30/06/2027 (vigência 01/09/2027). [verificado: edital permanente]

## Decisões abertas
1. **Orientador** [não sei]. Candidata natural: a coordenação do MUVVI no LAEE-UEM, que já responde pelas entrevistas. Conversar antes e conferir os requisitos do edital para orientador (item 3.I).
2. **Vínculo formal**: o projeto de extensão "Patrimônio em Diálogo: Arqueologia Pública e Comunicação Museológica no LAEE-UEM" está vigente e tem número no sistema? [não sei]
3. **Ética**: o MUVVI já tem parecer do COPEP (CAAE)? [não sei] Se tiver, o PIC pode se apoiar nele; se não, o orientador submete. O projeto já prevê que entrevistas só entram depois do parecer.
4. **Tecnologia**: o texto mantém Rust com Tauri 2, como na proposta original. Se preferir Rust com Flutter (como no Corujão e no FormAtk), trocar no rascunho e em `referencias.json`.
5. **Escopo**: recorte atual = transcrição e acervo. Logística de viagens, Android, RAG e LLM local ficaram de fora do PIC (roteiro do produto no README).
6. Lattes do acadêmico atualizado (exigido no momento da submissão).

## Como regenerar
    cd ~/projetos/autouem
    python3 pipeline/trabalho.py confere pic/projeto-pic-2027
    python3 pipeline/trabalho.py exporta pic/projeto-pic-2027 --rascunho --pdf
