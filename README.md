# Controle Digital de Guias — Big Bags (Porto de Imbituba)

Protótipo funcional em HTML/CSS/JS puro (single-page, sem dependências de build) para substituir as guias de papel em 3 vias na descarga de big bags.

## Fluxo Implementado (Zero Papel & Zero Contato no Cais)

1. **Cais (Conferente de Terra):**
   - Preenche e trava o **Cabeçalho Fixo do Período** (Data, Período, Navio, Porão, Terno e Lote Padrão).
   - Para cada caminhão, digita apenas a **Placa** e a **Quantidade de Big Bags** (alterando o lote apenas quando houver troca).
   - O sistema gera a guia digital e já alimenta o relatório do terno em tempo real.
2. **Gate de Saída do Porto (Portaria):**
   - Substitui a retenção da 1ª via e o carimbo/assinatura na 2ª via.
   - O agente consulta a **Placa** na cancela, confere os dados e registra o **Visto de Saída** (`AGUARDANDO_GATE` → `VISADO_EM_TRANSITO`).
3. **Empresa Destino (Recebimento):**
   - Substitui a entrega da 2ª via carimbada pelo Gate.
   - O recebedor consulta a **Placa** (o sistema bloqueia caso não tenha visto do Gate), confere a quantidade e dá baixa (`ENTREGUE` ou `DIVERGENCIA`).
4. **Espelho / Relatório do Conferente:**
   - Consolida todas as viagens do turno em tempo real, com exportação em `.csv` e impressão direta.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `guias-bigbags`).
2. Faça upload dos arquivos `index.html` e `README.md` na raiz (`main`).
3. Acesse **Settings → Pages → Branch: `main` / `(root)`** e salve.
