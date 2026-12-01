# Análise de Comentários no YouTube: Torcidas de Corinthians e Palmeiras

Trabalho da disciplina Análise de Mídias Sociais. Compara comentários de torcedores do Corinthians e do Palmeiras no YouTube em quatro segmentos (pós-jogo, mercado da bola, diretoria e comissão técnica), analisando sentimento, engajamento (likes), vocabulário e redes de afiliação.

**Alunos:** Tiago Henrique Souza Santos e Livia Matosinhos Gandra

## Estrutura

```
notebooks/
├── coleta_videos.ipynb            # 1. Seleciona os vídeos via API do YouTube
├── coleta_comentarios.ipynb       # 2. Coleta os comentários dos vídeos
├── analise_e_visualizacoes.ipynb  # 3. Processamento, sentimento e gráficos
└── relatorio_final.ipynb          # Relatório com resultados e discussão
outputs/figuras/                   # Figuras geradas na análise
```

## Como executar

1. Instale as dependências:

   ```
   pip install -r requirements.txt
   ```

2. Crie uma chave da API do YouTube Data v3 no Google Cloud, copie `.env.example` para `.env` e preencha `YOUTUBE_API_KEY`.

3. Execute os notebooks na ordem 1 → 2 → 3, a partir da pasta `notebooks/`.

Os dados coletados ficam em `data/` (não versionada). Por isso, é preciso rodar a coleta antes da análise.

O relatório final pode ser lido diretamente, sem executar nada: [`notebooks/relatorio_final.ipynb`](notebooks/relatorio_final.ipynb).
