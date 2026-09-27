# Comando para fixar a regra numa sessão local

O problema das sessões na web: a pasta de skills é sincronizada a partir da
conta no claude.ai, então qualquer edição feita pelo Claude ali vale só naquela
sessão. Numa sessão **local** (Claude Code no seu computador), o arquivo
`~/.claude/CLAUDE.md` é memória de usuário — carregado no início de toda
conversa, em qualquer projeto, e não é sobrescrito pela sincronização.

---

## Opção 1 — Colar no terminal (mac / Linux)

Escolha esta se quiser resolver direto, sem abrir o Claude.

```bash
mkdir -p ~/.claude && cat >> ~/.claude/CLAUDE.md <<'EOF'

## Curadoria visual obrigatória — artes para Instagram

Nenhum carrossel, post ou story vai para o Metricool/Instagram sem conferência
visual slide a slide, com as imagens abertas. Não confiar na descrição do
layout — olhar cada arte de verdade.

**Regra principal:** quando o slide usa foto de pessoa, o rosto é área
intocável. Nenhum título, subtítulo, linha fina, ícone, selo ou tarja pode
cruzar testa, olhos, nariz, boca, queixo ou barba.

**Layout:** texto e foto em colunas separadas, com respiro mínimo entre elas.
Se o texto não couber na coluna dele, encurtar a copy ou reduzir o corpo da
fonte — nunca invadir a foto.

**Sobreposição** só é aceita com as três condições juntas: área lisa da imagem
(fundo, terno, parede), gradiente escurecendo atrás do texto, e contraste alto.
Dourado sobre pele ou sobre fundo de tom médio está proibido.

**Checklist por slide:**
- Rosto 100% livre de texto e de elementos gráficos
- Contraste real: texto claro em área escura, texto escuro em área clara
- Margens seguras: 15% no topo (barra do Instagram), 12% na base, 8% nas laterais
- Formato 4:5 (1080x1350), nada crítico cortado no feed
- Máximo de 3 linhas de título na capa, sem palavra quebrada ou vazando
- Teste da miniatura: a ~120 px o gancho ainda é legível
- Identidade consistente: preto + dourado, mesma família tipográfica
- Ortografia, prazos, artigos de lei e valores conferidos

**Correções quando o texto invade o rosto:** encurtar o título, reduzir a
fonte, deslocar a foto, reenquadrar o rosto para um dos terços laterais, ou
mover conteúdo para o slide seguinte.

**Fluxo:** gerar artes -> abrir e olhar cada imagem -> rodar o checklist ->
corrigir -> enviar prévias com o resumo do que foi verificado -> só agendar ou
publicar após aprovação do Lucas.
EOF
```

Depois é só rodar `claude` na pasta que quiser. A regra passa a valer em todas
as sessões locais.

---

## Opção 2 — Colar dentro do Claude Code local

Funciona em qualquer sistema (inclusive Windows). Abra o `claude` no terminal e
cole:

```
Adicione ao meu ~/.claude/CLAUDE.md (append, sem apagar o que já existe) uma
seção chamada "Curadoria visual obrigatória — artes para Instagram" com estas
regras:

1. Nenhum carrossel, post ou story vai para o Metricool/Instagram sem
   conferência visual slide a slide, com as imagens abertas. Não confiar na
   descrição do layout.
2. Regra principal: quando o slide usa foto de pessoa, o rosto é área
   intocável. Nenhum título, subtítulo, linha fina, ícone, selo ou tarja pode
   cruzar testa, olhos, nariz, boca, queixo ou barba.
3. Layout: texto e foto em colunas separadas, com respiro entre elas. Se o
   texto não couber, encurtar a copy ou reduzir a fonte — nunca invadir a foto.
4. Sobreposição só com as três condições juntas: área lisa da imagem, gradiente
   escurecendo atrás do texto, e contraste alto. Dourado sobre pele ou fundo de
   tom médio está proibido.
5. Checklist por slide: rosto livre; contraste real; margens seguras (15% topo,
   12% base, 8% laterais); formato 4:5 (1080x1350); máximo 3 linhas de título
   na capa; teste da miniatura a ~120 px; identidade preto + dourado
   consistente; ortografia, prazos, artigos e valores conferidos.
6. Correções quando o texto invade o rosto: encurtar o título, reduzir a fonte,
   deslocar a foto, reenquadrar o rosto para um dos terços laterais, ou mover
   conteúdo para o slide seguinte.
7. Fluxo: gerar artes -> abrir e olhar cada imagem -> rodar o checklist ->
   corrigir -> enviar prévias com o resumo do que foi verificado -> só agendar
   ou publicar após minha aprovação.
```

Para conferir depois, use o comando `/memory` dentro do Claude Code — ele abre
os arquivos de memória carregados.

---

## Se o Claude Code ainda não estiver instalado

**mac / Linux / WSL:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell:**

```powershell
irm https://claude.ai/install.ps1 | iex
```

Abra um terminal novo e confirme com `claude --version`. Depois, `claude` para
iniciar a sessão.
