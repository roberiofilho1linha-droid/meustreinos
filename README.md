# Meus treinos — app de fichas de treino

App web para registrar treinos de musculação no celular: fichas prontas, carga e repetições por série, cronômetro de descanso, escala de Borg, biblioteca de exercícios e gráficos de evolução.

É um site estático, sem servidor e sem banco de dados. Basta hospedar a pasta em qualquer serviço de arquivos estáticos. Instalado na tela inicial do celular, funciona como aplicativo, inclusive sem internet.

---

## 1. Arquivos da pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app completo: telas, lógica, programas e biblioteca de exercícios |
| `manifest.webmanifest` | Nome, cores e ícones para instalar o app na tela inicial |
| `sw.js` | Service worker: guarda o app no aparelho para abrir sem internet |
| `icons/` | Ícones do app (192, 512, maskable e Apple) |
| `netlify.toml` | Ajuste de cache para Netlify (ignorado pelos outros serviços) |
| `.nojekyll` | Evita processamento extra no GitHub Pages |
| `README.md` | Este documento |

---

## 2. Como hospedar

O endereço final precisa ser **HTTPS**, porque a instalação no celular e o modo offline só funcionam assim. Os três serviços abaixo já entregam HTTPS de graça.

### Opção A: Netlify Drop (mais simples, sem cadastro técnico)
1. Acesse **app.netlify.com/drop**.
2. Arraste a **pasta inteira** (não só o `index.html`) para a página.
3. Em segundos sai um link do tipo `https://nome-aleatorio.netlify.app`.
4. Crie uma conta gratuita para o site não expirar. Depois você pode trocar o nome em *Site settings → Change site name*.

### Opção B: GitHub Pages
1. Crie um repositório (público) e envie todos os arquivos da pasta para a raiz.
2. Vá em *Settings → Pages* e escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
3. O link fica `https://seu-usuario.github.io/nome-do-repositorio/`.

### Opção C: Vercel
1. Crie um projeto em **vercel.com** e importe a pasta ou o repositório.
2. Não é preciso configurar build: é um site estático.

### Domínio próprio (opcional)
Netlify, GitHub Pages e Vercel aceitam domínio próprio, como `treinos.seudominio.com.br`. A configuração fica no painel de cada serviço.

---

## 3. Como o aluno instala no celular

**Android (Chrome):** abra o link, toque no menu **⋮** e escolha **Instalar app** ou **Adicionar à tela inicial**.

**iPhone (Safari):** abra o link no **Safari**, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.

Depois de instalado, o app abre em tela cheia e funciona sem internet.

---

## 4. Onde ficam os dados (importante)

- Os registros ficam **só no aparelho e navegador do aluno**, no armazenamento local do navegador. Não existe conta, login nem envio para servidor.
- **Não há sincronização** entre aparelhos, nem entre o aluno e o professor.
- Os dados se perdem se o aluno **limpar os dados do navegador**, trocar de aparelho ou desinstalar o app.
- No iPhone, o Safari pode apagar dados de sites pouco usados. **Instalar na tela inicial reduz esse risco.**
- **Backup:** na aba **Histórico**, use **Baixar arquivo de backup** (gera um `.json`) ou **Copiar registros**. Para restaurar, use **Restaurar de arquivo** ou cole o texto e toque em **Importar**. A importação soma os registros, sem duplicar.
- **Acompanhamento do professor:** o aluno envia o arquivo de backup (WhatsApp ou e-mail) e o professor importa no próprio app para ver histórico, Borg e evolução.

---

## 5. Funcionalidades

**Treino**
- **Variação:** abaixo da Ficha, escolha a versão usada (ex.: supino inclinado com barra, halteres, smith ou máquina). **⇄ Substituir** troca o exercício por um equivalente do mesmo grupo (ex.: cadeira extensora → extensora unilateral). A escolha fica lembrada e cargas/recordes são guardados separados por variação.
- **▶ Iniciar treino** começa a contar o tempo (o relógio aparece no topo e no menu). **■ Finalizar treino** para a contagem e grava o treino automaticamente com a duração. Se o aluno marcar a primeira série sem iniciar, a contagem começa sozinha.
- Escolha do programa e do treino (A, B, C…). O app sugere o próximo treino da sequência.
- Carga e repetições por série. O campo mostra em cinza a marca da última vez.
- ✓ em cada série inicia o cronômetro com o intervalo do exercício (+15 s / parar).
- Programas periodizados têm seletor de semana: séries, repetições e intervalos mudam sozinhos.
- Bi-sets e tri-sets aparecem como cartões ligados, cada exercício com carga própria. Só o último do conjunto tem descanso.

**Escala de Borg (CR10, 0 a 10)**
- **Antes do treino**, o aluno marca o cansaço e o app ajusta o treino do dia:

| Nota | Orientação do app |
|---|---|
| 0–2 | Treino normal |
| 3–4 | Normal, com aquecimento mais longo e sem buscar recordes |
| 5–6 | Carga ~10% menor e 1 série a menos por exercício |
| 7–8 | Regenerativo: ~60% da carga, até 2 séries, esforço até 5 |
| 9–10 | Recomenda descanso ou apenas mobilidade |

- **Depois de cada exercício**, o aluno marca o esforço, comparado com o alvo do dia (alvo vem do RIR da semana nos programas periodizados; nos demais, alvo 8):
  - 2 ou mais acima do alvo: os próximos exercícios recebem carga ~10% menor e 1 série a menos.
  - 1 acima: manter as cargas.
  - No alvo: seguir o plano.
  - 2 ou mais abaixo: aumentar 2–5% na próxima sessão.
  - Dois exercícios seguidos em 9 ou 10: recomenda encerrar o treino.
  - Botão **Dor articular**: recomenda parar o exercício.
- **No fim do treino**: esforço geral da sessão. **Carga da sessão = nota × minutos de treino.**
- Alertas na aba Evolução: carga da semana mais de 30% acima da média das 3 semanas anteriores, e cansaço alto (6 ou mais) repetido antes dos treinos.

> As faixas e percentuais de ajuste são regras práticas definidas para este app, não uma norma oficial da escala de Borg. Ajuste conforme o seu critério profissional.

**Programas:** ficha completa de cada programa, com divisão semanal, avisos e tabela de exercícios.

**Evolução:** gráfico de carga máxima e 1RM estimado (Epley) por exercício, recordes, volume semanal e quadro de fadiga (Borg).

**Biblioteca:** 252 exercícios por grupo muscular, com músculo-alvo, sinergistas, equipamento, tipo (composto/isolado) e dicas de execução. Tem busca, filtro por grupo e por equipamento, e o botão "Só dos meus programas".

**Histórico:** treinos concluídos, notas de Borg, apagar registro, backup e restauração.

---

## 6. Programas incluídos (11)

1. Full body 8 semanas — retorno (3x) *(montado neste app)*
2. Consultoria 4 (AB)
3. Consultoria 3-1 (AB)
4. Consultoria 3 (ABC)
5. Consultoria 2 (ABC)
6. Periodização 8 semanas (ABCD)
7. ABCDE 5x — foco em pernas
8. ABCDE 2 períodos — ênfase em costas e pernas
9. ABCDEF 2 períodos — ênfase em pernas
10. ABCDEF 6x na semana
11. ABCDEF 6x — ênfase em dorsais

Os programas 2 a 11 foram transcritos dos PDFs fornecidos. Os avisos em vermelho de cada programa, como "não indicada para naturais", vêm do próprio material.

---

## 7. Como atualizar o app depois de hospedado

1. Substitua o `index.html` pela versão nova, na mesma pasta do serviço de hospedagem.
2. Abra o `sw.js` e aumente a versão na linha `const VERSAO = 'treinos-v1';` (por exemplo, para `'treinos-v2'`). Isso força os celulares a baixarem a versão nova.
3. Publique de novo (no Netlify Drop, arraste a pasta outra vez no painel do site em *Deploys*).

Os registros dos alunos **não se perdem** na atualização: ficam no aparelho, separados do app.

---

## 8. Onde estão os dados dos programas (para quem for editar)

Tudo fica dentro do `index.html`, em dois blocos JSON:

- `<script id="data" type="application/json">`: lista de **programas**.
- `<script id="lib" type="application/json">`: **biblioteca** de exercícios.

Formato resumido de um programa:

```json
{
  "id": "fb8",
  "name": "Full body 8 semanas — retorno (3x)",
  "desc": "…",
  "schedule": "Seg A, Qua B, Sex C",
  "notes": ["aviso 1", "aviso 2"],
  "weeks": [ { "label": "Adaptação", "rir": "RIR 4", "comp": {"sets": "2x12-15", "rest": "60-90s"}, "iso": {…}, "core": {…}, "note": "…" } ],
  "workouts": [
    { "id": "A", "name": "Full body A", "ex": [
      { "name": "Leg press 45°", "rest": "90s", "note": "…",
        "sets": [ {"n": 1, "r": "15-20", "t": "aq"}, {"n": 3, "r": "8-12", "t": "v"} ],
        "lib": ["leg45"], "combo": null }
    ]}
  ]
}
```

- `t`: tipo da série. `aq` = aquecimento, `aj` = ajuste, `v` = válida.
- `rest`: intervalo (`"90s"`, `"2min"`, `"2-3min"`, `"sem intervalo"`; `"P"` = conforme a semana em `restWeeks`).
- `weeks` (opcional): periodização. Cada exercício com `cat` (`comp`, `iso` ou `core`) recebe séries e intervalo da semana escolhida.
- `combo`: marca bi-set/tri-set, por exemplo `{"kind": "Bi-set", "i": 1, "n": 2, "with": [...]}`.
- `lib`: ids da biblioteca, que ligam o exercício à ficha da aba Biblioteca.

Importante: o JSON precisa continuar válido depois de editado. Se preferir, peça a alteração e receba um `index.html` novo.

---

## 9. Limitações e próximos passos possíveis

- **Sem sincronização online:** para alunos e professor verem os mesmos dados em tempo real, seria preciso um backend, como Firebase ou Supabase, com login por aluno.
- **Fontes:** os títulos usam Google Fonts (Barlow). Sem internet no primeiro acesso, o app usa a fonte padrão do sistema e continua funcionando.
- **Navegadores:** testado em Chromium (Chrome/Android). No iPhone, use o Safari para instalar.

---

## 10. Aviso

Este app organiza e registra treinos e não substitui a avaliação de um profissional de educação física ou de saúde. Quem volta de lesão, cirurgia ou longo afastamento deve ter liberação médica. Dor no peito, tontura ou falta de ar fora do normal são motivo para interromper o treino e procurar atendimento.
