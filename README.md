<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0b0d10" />
  <title>Calculadora Financeira – Juros Diários | @cacique_paiakan</title>
  <style>
    :root {
      --bg: #0b0d10;
      --card: #14171c;
      --input-bg: #0e1115;
      --border: #262b33;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --green: #10b981;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
    body { background-color: var(--bg); color: var(--text); padding: 16px; display: flex; justify-content: center; }
    .container { width: 100%; max-width: 460px; display: flex; flex-direction: column; gap: 16px; padding-bottom: 32px; }
    header { display: flex; flex-direction: column; gap: 8px; }
    .top-bar { display: flex; justify-content: space-between; align-items: center; }
    .brand-badge { background: #1c2128; border: 1px solid var(--border); color: var(--green); font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 999px; }
    .mode-badge { background: rgba(59, 130, 246, 0.15); color: #60a5fa; font-size: 12px; font-weight: 600; padding: 4px 10px; border-radius: 999px; }
    h1 { font-size: 20px; font-weight: 700; line-height: 1.3; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 16px; display: flex; flex-direction: column; gap: 14px; }
    .card-title { font-size: 15px; font-weight: 700; }
    .field { display: flex; flex-direction: column; gap: 6px; }
    .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    label { font-size: 12px; color: var(--muted); }
    input { width: 100%; background: var(--input-bg); border: 1px solid var(--border); border-radius: 10px; padding: 12px; color: var(--text); font-size: 15px; outline: none; color-scheme: dark; }
    input:focus { border-color: var(--green); }
    .highlight-box { background: var(--input-bg); border: 1px solid var(--border); border-radius: 12px; padding: 14px; }
    .highlight-label { font-size: 12px; color: var(--muted); margin-bottom: 4px; }
    .highlight-value { font-size: 28px; font-weight: 800; color: var(--green); }
    .summary-list { display: flex; flex-direction: column; gap: 10px; margin-top: 4px; }
    .summary-row { display: flex; justify-content: space-between; align-items: center; font-size: 14px; padding-bottom: 8px; border-bottom: 1px solid #1e232a; }
    .summary-row:last-child { border-bottom: none; padding-bottom: 0; }
    .summary-row span:first-child { color: var(--muted); }
    .summary-row span:last-child { font-weight: 600; }
    .text-green { color: var(--green) !important; }
    .btn-toggle { width: 100%; background: #1c2128; border: 1px solid var(--border); color: var(--text); padding: 12px; border-radius: 10px; font-size: 14px; font-weight: 600; cursor: pointer; }
    .evolution-list { display: none; flex-direction: column; gap: 8px; max-height: 320px; overflow-y: auto; padding-right: 4px; }
    .evolution-list.open { display: flex; }
    .evo-item { display: flex; justify-content: space-between; font-size: 13px; padding: 6px 0; border-bottom: 1px solid #1c2026; }
    .evo-item span:first-child { color: var(--muted); }
    .evo-item.overdue span:first-child { color: #f87171; }
    footer { text-align: center; font-size: 12px; color: var(--muted); margin-top: 4px; }
    footer strong { color: var(--green); }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="top-bar">
        <span class="brand-badge">@cacique_paiakan</span>
        <span class="mode-badge">Juros compostos</span>
      </div>
      <h1>Calculadora Financeira Profissional – Juros Diários</h1>
    </header>
    <section class="card">
      <div class="card-title">Dados financeiros</div>
      <div class="field"><label for="principal">Valor principal (R$)</label><input type="number" id="principal" value="300" step="0.01" min="0" /></div>
      <div class="row-2">
        <div class="field"><label for="rateBefore">Juros diários (%)</label><input type="number" id="rateBefore" value="3" step="0.01" min="0" /></div>
        <div class="field"><label for="rateAfter">Juros após vencimento (%)</label><input type="number" id="rateAfter" value="5" step="0.01" min="0" /></div>
      </div>
      <div class="field"><label for="fineRate">Multa por atraso (%)</label><input type="number" id="fineRate" value="0" step="0.01" min="0" /></div>
    </section>
    <section class="card">
      <div class="card-title">Datas do cálculo</div>
      <div class="row-2">
        <div class="field"><label for="startDate">Data inicial</label><input type="date" id="startDate" /></div>
        <div class="field"><label for="dueDate">Data de vencimento</label><input type="date" id="dueDate" /></div>
      </div>
      <div class="field"><label for="endDate">Data final da cotação</label><input type="date" id="endDate" /></div>
    </section>
    <section class="card">
      <div class="card-title">Resultado financeiro</div>
      <div class="highlight-box"><div class="highlight-label">Valor total atualizado</div><div class="highlight-value" id="totalValue">R$ 0,00</div></div>
      <div class="summary-list">
        <div class="summary-row"><span>Valor principal</span><span id="resPrincipal">R$ 0,00</span></div>
        <div class="summary-row"><span>Dias até vencimento</span><span id="resDaysBefore">0 dias</span></div>
        <div class="summary-row"><span>Dias após vencimento</span><span id="resDaysAfter">0 dias</span></div>
        <div class="summary-row"><span>Valor no vencimento</span><span id="resDueValue">R$ 0,00</span></div>
        <div class="summary-row"><span>Juros após vencimento</span><span id="resAfterInterest">R$ 0,00</span></div>
        <div class="summary-row"><span>Multa</span><span id="resFine">R$ 0,00</span></div>
        <div class="summary-row"><span>Rendimento acumulado</span><span id="resYield">0,00%</span></div>
        <div class="summary-row"><span>Total de juros e encargos</span><span class="text-green" id="resTotalCharges">R$ 0,00</span></div>
      </div>
      <button class="btn-toggle" id="toggleBtn">Mostrar memória de cálculo</button>
      <div class="evolution-list" id="evolutionList"></div>
    </section>
    <footer>Desenvolvido por <strong>@cacique_paiakan</strong></footer>
  </div>
  <script>
    const fmtBRL = (v) => v.toLocaleString("pt-BR", { style: "currency", currency: "BRL" });
    const ids = ["principal", "rateBefore", "rateAfter", "fineRate", "startDate", "dueDate", "endDate"];
    const els = Object.fromEntries(ids.map((id) => [id, document.getElementById(id)]));
    const toggleBtn = document.getElementById("toggleBtn");
    const evolutionList = document.getElementById("evolutionList");
    els.startDate.value = "2026-12-19";
    els.dueDate.value = "2027-01-07";
    els.endDate.value = "2027-01-10";
    function diffDays(d1, d2) {
      return Math.max(0, Math.round((new Date(d2 + "T00:00:00") - new Date(d1 + "T00:00:00")) / 86400000));
    }
    function calculate() {
      const P = parseFloat(els.principal.value) || 0;
      const r1 = (parseFloat(els.rateBefore.value) || 0) / 100;
      const r2 = (parseFloat(els.rateAfter.value) || 0) / 100;
      const finePct = (parseFloat(els.fineRate.value) || 0) / 100;
      const dBefore = els.startDate.value && els.dueDate.value ? diffDays(els.startDate.value, els.dueDate.value) : 0;
      const dAfter = els.dueDate.value && els.endDate.value ? diffDays(els.dueDate.value, els.endDate.value) : 0;
      let cur = P;
      let rows = `<div class="evo-item"><span>Dia 0</span><span>${fmtBRL(cur)}</span></div>`;
      for (let i = 1; i <= dBefore; i++) {
        cur *= 1 + r1;
        rows += `<div class="evo-item"><span>Dia ${i}</span><span>${fmtBRL(cur)}</span></div>`;
      }
      const dueVal = cur;
      const fineVal = dAfter > 0 ? dueVal * finePct : 0;
      let afterBase = dueVal;
      for (let j = 1; j <= dAfter; j++) {
        afterBase *= 1 + r2;
        rows += `<div class="evo-item overdue"><span>Dia ${dBefore + j} (após venc.)</span><span>${fmtBRL(afterBase + fineVal)}</span></div>`;
      }
      const total = afterBase + fineVal;
      const charges = total - P;
      document.getElementById("totalValue").textContent = fmtBRL(total);
      document.getElementById("resPrincipal").textContent = fmtBRL(P);
      document.getElementById("resDaysBefore").textContent = `${dBefore} dias`;
      document.getElementById("resDaysAfter").textContent = `${dAfter} dias`;
      document.getElementById("resDueValue").textContent = fmtBRL(dueVal);
      document.getElementById("resAfterInterest").textContent = fmtBRL(afterBase - dueVal);
      document.getElementById("resFine").textContent = fmtBRL(fineVal);
      document.getElementById("resYield").textContent = `${(P > 0 ? (charges / P) * 100 : 0).toFixed(4).replace(".", ",")}%`;
      document.getElementById("resTotalCharges").textContent = fmtBRL(charges);
      evolutionList.innerHTML = rows;
    }
    toggleBtn.addEventListener("click", () => {
      const open = evolutionList.classList.toggle("open");
      toggleBtn.textContent = open ? "Ocultar memória de cálculo" : "Mostrar memória de cálculo";
    });
    ids.forEach((id) => els[id].addEventListener("input", calculate));
    calculate();
  </script>
</body>
</html>
