# Sprints 3 e 4 — Inteligência Operacional e Assistente RAG (PLN)

Challenge FIAP + Forzy · Digital Twin de Motores Elétricos Industriais

[![Abrir Sprint 3 no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tonelli2003/Challenge-Sprint-3-4-Processamento-de-Linguagem-Natural/blob/main/sprint3_pln_alertas.ipynb) Sprint 3 &nbsp;
[![Abrir Sprint 4 no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tonelli2003/Challenge-Sprint-3-4-Processamento-de-Linguagem-Natural/blob/main/sprint4_pln_rag.ipynb) Sprint 4

## Integrantes

- Sofia Bueris Netto de Souza (RM565818)
- Augusto de Oliveira Codo (RM562080)
- Felipe de Oliveira Cabral (RM561720)
- Gabriel Tonelli Avelino Dos Santos (RM564705)
- Vinícius Adrian Siqueira de Oliveira (RM564962)

## O que foi entregue

| Entregável | Onde | Resultado |
|---|---|---|
| 1. Resumos textuais de alertas (leve, moderado, crítico) | `sprint3_pln_alertas.ipynb` §2 | ROUGE-L 0,543 vs. referências manuais; checklist de precisão 100% |
| 2. Classificação de eventos + relatório diário/semanal | `sprint3_pln_alertas.ipynb` §3–5 | F1 macro 0,875 no held-out (40 frases); 100% das afirmações com `[fonte]` |
| 3. Pipeline RAG (chunking, FAISS, retriever com re-ranking) | `sprint4_pln_rag.ipynb` §2–5 | context precision@4 0,908, Hit@4 1,00, MRR 0,912 |
| 4. Assistente de troubleshooting (LLM, persona, fonte, confiança, memória, contexto da Sprint 3) | `sprint4_pln_rag.ipynb` §6 | guarda de escopo correta em 20/20 perguntas |
| 5. Avaliação (20 perguntas) + 3 cenários + limites | `sprint4_pln_rag.ipynb` §7–9 | answer relevancy 0,776, fatos-chave 0,705; 6 testes adversariais |
| Documento final unificado | `Documento_Sprint3_4.docx` | templates, critérios, arquitetura, métricas e limites |
| Vídeo (3–5 min, não listado) | `LINKS.txt` | três cenários de falha |

## Estrutura

```
├── sprint3_pln_alertas.ipynb          # Sprint 3 (executado)
├── sprint4_pln_rag.ipynb              # Sprint 4 (executado)
├── Documento_Sprint3_4.docx           # documento final unificado
├── LINKS.txt                          # Colab, vídeo e repositório
├── requirements.txt
├── docs/                              # corpus do RAG (manual WEG real + ficha simulada do MT-042)
├── inputs/glossario_tecnico_motores_v5.csv   # glossário técnico da Sprint 1 (expansão de consulta)
├── Output_Sprint3/                    # alertas-teste (ROUGE), checklist, eventos, relatórios, métricas,
│                                      # contexto_operacional_sprint3.json (entrada da Sprint 4)
└── Output_Sprint4/                    # gabarito das 20 perguntas, chunks, avaliação do retriever e do
                                       # assistente, cenários, testes de limite, métricas
```

## Como executar

**Ordem:** Sprint 3 primeiro (gera `Output_Sprint3/contexto_operacional_sprint3.json`), depois Sprint 4.

### Google Colab (recomendado para a entrega)

1. Abra o notebook pelo botão acima (ou faça upload) e, se abrir sem o repositório, faça upload das pastas
   `docs/`, `inputs/`, `Output_Sprint3/` e `Output_Sprint4/` mantendo os nomes.
2. Na Sprint 4, ligue a GPU: `Ambiente de execução > Alterar tipo de ambiente de execução > T4 GPU`.
3. `Ambiente de execução > Executar tudo`. A primeira célula instala só o que faltar.

No Colab com GPU, o notebook usa automaticamente: zero-shot mDeBERTa (Sprint 3), embeddings
`paraphrase-multilingual-MiniLM-L12-v2`, cross-encoder multilíngue, **Qwen2.5-3B-Instruct** para gerar as respostas
e LLM-juiz de faithfulness. **Nenhuma chave de API é necessária.** Opcional: definir `LLM_API_KEY` (e `LLM_BASE_URL`,
`LLM_MODEL`) para usar uma API compatível com OpenAI, como a Groq.

### Local (CPU)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m spacy download pt_core_news_lg
jupyter notebook
```

Sem GPU nem acesso ao Hugging Face, cada componente cai para um fallback documentado (vetores do spaCy, re-ranking
heurístico, resposta extrativa). O nível usado aparece na saída e em `Output_Sprint4/metricas_sprint4.json → niveis`.
Os notebooks versionados foram executados nesse modo; os números do documento final vêm dessa execução.

## Destaques metodológicos

- **Sem vazamento no classificador:** o held-out (40 frases) foi escrito à parte e não é usado em treino nem na escolha de
  hiperparâmetros (validação cruzada agrupada por frase-base).
- **Context precision no padrão RAGAS:** a métrica anterior (acertos/k) tinha teto de 0,25 com uma seção relevante.
- **Ablação do retriever:** denso × BM25 × híbrido × re-ranking × expansão com o glossário da Sprint 1.
- **Integração real Sprint 3 → Sprint 4:** o assistente lê o JSON exportado pela Sprint 3 (resumos gerados pela mesma função
  do Entregável 1) e usa a categoria do alerta como filtro do re-ranking.
- **Limites testados, não só descritos:** fora de escopo, fora do domínio, pergunta parcialmente coberta, premissa falsa e
  pergunta ambígua (`Output_Sprint4/testes_limites.csv`).

## Corpus

O manual WEG (doc. 9300.0008 P/3) é documentação técnica pública do fabricante, usada só como base de conhecimento deste
projeto acadêmico. A ficha do MT-042 e todos os dados da Sprint 3 são simulados e identificados como tal.
