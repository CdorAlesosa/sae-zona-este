[SAE_ZonaEste_2026v14.html](https://github.com/user-attachments/files/31279669/SAE_ZonaEste_2026v14.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SAE — Simulador de Honorarios Contables · Zona Este Mendoza 2026 v7</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --font-sans:-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --surface-1:#F8FAFC;
  --surface-2:#FFFFFF;
  --text-primary:#0F172A;
  --text-secondary:#475569;
  --text-muted:#94A3B8;
  --border:#E2E8F0;
  --border-strong:#CBD5E1;
  --brand-dark:#1A2E4A;
  --brand-blue:#2B5EA7;
  --brand-accent:#1E7145;
  --brand-accent-bg:#D9F0E4;
  --brand-warning:#C55A11;
  --brand-warning-bg:#FFF2CC;
  --brand-danger:#C00000;
  --brand-danger-bg:#FFDCE0;
}
body{font-family:var(--font-sans);color:var(--text-primary);background:#F1F5F9;padding:16px;max-width:1200px;margin:0 auto}
.hdr{background:var(--brand-dark);color:#fff;padding:16px 22px;border-radius:12px;margin-bottom:16px;display:flex;justify-content:space-between;align-items:center;box-shadow:0 4px 6px -1px rgba(0,0,0,0.1)}
.hdr-title{font-size:18px;font-weight:600;letter-spacing:-0.01em}
.hdr-sub{font-size:12px;opacity:.75;margin-top:3px}
.hdr-ups{text-align:right}
.hdr-ups-lbl{font-size:10px;opacity:.7;text-transform:uppercase;letter-spacing:0.05em}
.hdr-ups-val{font-size:22px;font-weight:700;color:#7DFFBA}
.tabs{display:flex;gap:6px;margin-bottom:16px;flex-wrap:wrap}
.tab{padding:8px 18px;border-radius:8px;border:1px solid var(--border);background:var(--surface-2);color:var(--text-secondary);cursor:pointer;font-size:13px;font-weight:500;transition:all .15s}
.tab:hover{background:#F8FAFC;color:var(--text-primary)}
.tab.active{border:2px solid var(--brand-blue);background:#D6E4F0;color:var(--brand-blue);font-weight:600}
.tab.presupuesto-tab{color:var(--brand-accent);font-weight:600}
.tab.presupuesto-tab.active{border-color:var(--brand-accent);background:var(--brand-accent-bg);color:var(--brand-accent)}
.tab.admin-tab{margin-left:auto;color:var(--text-muted)}
.tab.admin-tab.active{border-color:var(--brand-danger);background:var(--brand-danger-bg);color:var(--brand-danger)}
.card{background:var(--surface-2);border:1px solid var(--border);border-radius:12px;padding:18px;margin-bottom:14px;box-shadow:0 1px 3px rgba(0,0,0,0.05)}
.sec-hdr{padding:8px 14px;border-radius:7px;color:#fff;font-size:13px;font-weight:600;margin-bottom:14px;display:flex;justify-content:space-between;align-items:center}
.lbl{font-size:11px;font-weight:600;color:var(--text-secondary);margin-bottom:4px;display:block;text-transform:uppercase;letter-spacing:0.02em}
.row2{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.row3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px}
.row4{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:14px}
.stat{background:var(--surface-1);border-radius:8px;padding:12px;border:1px solid var(--border)}
.stat-lbl{font-size:10px;font-weight:600;color:var(--text-secondary);margin-bottom:2px;text-transform:uppercase}
.stat-val{font-size:18px;font-weight:700}
.result-green{background:var(--brand-accent-bg);border:1px solid var(--brand-accent);border-radius:10px;padding:16px;margin-top:12px}
.result-red{background:var(--brand-danger-bg);border:1px solid var(--brand-danger);border-radius:10px;padding:16px;margin-top:12px}
.alarm-box{padding:12px 16px;border-radius:8px;font-weight:600;font-size:13px;margin-top:12px}
.btn-grp{display:flex;flex-wrap:wrap;gap:4px}
.btn-opt{padding:6px 12px;border-radius:6px;border:1px solid var(--border-strong);background:var(--surface-2);color:var(--text-primary);cursor:pointer;font-size:12px;font-weight:500;transition:all .1s}
.btn-opt:hover{background:#F1F5F9}
.btn-opt.sel{border:2px solid var(--brand-blue);background:#D6E4F0;color:var(--brand-blue);font-weight:700}
select,input[type=number],input[type=text],input[type=password]{font-family:inherit;font-size:13px;border-radius:6px;border:1px solid var(--border-strong);padding:7px 10px;background:var(--surface-2);color:var(--text-primary);width:100%}
select:focus,input:focus{outline:none;border-color:var(--brand-blue);box-shadow:0 0 0 3px rgba(43,94,167,0.15)}
.svc-row{display:grid;grid-template-columns:1fr 80px 120px;gap:10px;align-items:center;margin-bottom:8px}
.total-bar{background:var(--brand-accent-bg);border-radius:8px;padding:12px 16px;display:flex;justify-content:space-between;align-items:center;margin-top:12px;border:1px solid var(--brand-accent)}
.coef-note{font-size:11px;color:var(--text-secondary);padding:10px 12px;background:var(--surface-1);border-radius:6px;margin-top:12px;border:1px solid var(--border);line-height:1.4}
table{width:100%;border-collapse:collapse;font-size:12px}
th{padding:8px 10px;background:var(--brand-dark);color:#fff;font-weight:600;text-align:left}
td{padding:8px 10px;border-bottom:1px solid var(--border)}
tr:nth-child(even) td{background:var(--surface-1)}
.hidden{display:none}
.pw-box{max-width:380px;margin:20px auto}
.primary-btn{padding:10px 22px;background:var(--brand-dark);color:#fff;border:none;border-radius:8px;cursor:pointer;font-size:14px;font-weight:600;width:100%;transition:background .15s}
.primary-btn:hover{background:#0F1D30}
.save-btn{padding:9px 20px;background:var(--brand-accent);color:#fff;border:none;border-radius:8px;cursor:pointer;font-size:13px;font-weight:600}
.ghost-btn{padding:9px 16px;background:transparent;color:var(--text-secondary);border:1px solid var(--border-strong);border-radius:8px;cursor:pointer;font-size:12px;font-weight:500}
.err{color:var(--brand-danger);font-size:12px;margin-top:6px;font-weight:500}
.ok{color:var(--brand-accent);font-size:12px;margin-top:6px;font-weight:600}
.crit-desc{font-size:11px;color:var(--text-secondary);background:var(--surface-1);padding:8px;border-radius:6px;margin-top:6px;border:1px solid var(--border);line-height:1.35}

/* Estilos de Canvas / Gráficos */
.chart-box { display:flex; flex-direction:column; align-items:center; justify-content:center; background:var(--surface-1); border:1px solid var(--border); border-radius:8px; padding:12px; margin-top:12px; }
.chart-legend { display:flex; gap:12px; margin-top:8px; font-size:11px; font-weight:600; flex-wrap:wrap; justify-content:center; }
.legend-item { display:flex; align-items:center; gap:4px; }
.legend-dot { width:10px; height:10px; border-radius:50%; display:inline-block; }

/* Estilos de la Pestaña Presupuesto */
.pres-container { background:#ffffff; padding:30px; border-radius:8px; border:1px solid var(--border); }
.pres-header { display:flex; justify-content:space-between; border-bottom:2px solid var(--brand-blue); padding-bottom:15px; margin-bottom:20px; }
.pres-editable { border:1px dashed #cbd5e1; padding:2px 4px; border-radius:4px; transition:all 0.2s; }
.pres-editable:hover, .pres-editable:focus { border-color:var(--brand-blue); background:var(--surface-1); outline:none; }
.pres-firm-info h1 { font-size:20px; color:var(--brand-dark); text-transform:uppercase; }
.pres-firm-info p { font-size:13px; color:var(--text-secondary); margin-top:3px; }
.pres-meta { text-align:right; font-size:12px; color:var(--text-secondary); }
.pres-sec-title { font-size:13px; font-weight:700; text-transform:uppercase; color:var(--brand-blue); margin-bottom:10px; border-bottom:1px solid var(--border); padding-bottom:4px; }
.pres-client-box { background:var(--surface-1); border:1px solid var(--border); border-radius:6px; padding:12px; margin-bottom:20px; display:grid; grid-template-columns:1fr 1fr; gap:10px; font-size:13px; }
.pres-table { width:100%; border-collapse:collapse; margin-bottom:20px; }
.pres-table th { background:var(--brand-dark); color:#fff; text-align:left; padding:8px 10px; font-size:12px; text-transform:uppercase; }
.pres-table td { padding:10px; border-bottom:1px solid var(--border); font-size:13px; }
.pres-price-col { text-align:right; font-weight:700; font-size:15px; color:var(--brand-dark); width:160px; }
.pres-scope-list { margin-top:6px; padding-left:16px; color:var(--text-secondary); font-size:12px; }
.pres-terms-box { background:var(--surface-1); border-left:3px solid var(--brand-blue); padding:12px; border-radius:0 6px 6px 0; margin-bottom:25px; }
.pres-terms-list { padding-left:15px; font-size:11px; color:var(--text-primary); line-height:1.5; }
.pres-signatures { margin-top:30px; display:flex; justify-content:space-between; padding-top:15px; }
.pres-sig-line { width:180px; border-top:1px solid var(--text-primary); text-align:center; font-size:11px; color:var(--text-secondary); padding-top:4px; }

@media print {
  body { background:#fff; padding:0; }
  .hdr, .tabs, .no-print { display:none !important; }
  .pres-container { border:none; padding:0; }
  .pres-editable { border:none !important; background:transparent !important; }
}
</style>
</head>
<body>

<div id="app">
<div class="hdr">
  <div>
    <div class="hdr-title">SAE — Simulador de Honorarios Contables & Gestión de Riesgo</div>
    <div class="hdr-sub">Zona Este · Mendoza · Ley 27.799 · Enfoque de Asesoría de Valor y Responsabilidad Profesional</div>
  </div>
  <div class="hdr-ups">
    <div class="hdr-ups-lbl">UPS · unidad interna del estudio</div>
    <div class="hdr-ups-val" id="hdr-ups">$40.000</div>
    <div style="font-size:9px;opacity:.75;text-align:right">se actualiza por UVA desde 01/01/2027</div>
  </div>
</div>

<div class="tabs">
  <button class="tab active" onclick="showTab('sim',this)">Simulador de Honorarios</button>
  <button class="tab presupuesto-tab" onclick="showTab('presupuesto',this)">📄 Presupuesto</button>
  <button class="tab" onclick="showTab('cartera',this)">Cartera de Clientes</button>
  <button class="tab" onclick="showTab('costos',this)">Capacidad & Costos</button>
  <button class="tab" onclick="showTab('cmp',this)">Comparativa CPCE Mendoza</button>
  <button class="tab admin-tab" onclick="showTab('admin',this)">⚙️ Admin</button>
</div>

<!-- ══ SIMULADOR ══════════════════════════════════════════ -->
<div id="tab-sim">
<div class="card">
  <div class="sec-hdr" style="background:var(--brand-dark)">① Seleccioná los servicios a presupuestar</div>
  <div id="svc-rows"></div>
  <div class="total-bar hidden" id="total-bar">
    <span style="font-size:13px;font-weight:600;color:var(--brand-accent)">Total Base UPS seleccionados</span>
    <span style="font-size:15px;font-weight:700;color:var(--brand-accent)" id="total-ups-text">0 UPS = $0</span>
  </div>
</div>

<div class="card">
  <div class="sec-hdr" style="background:var(--brand-blue)">② Factores de Ponderación por Riesgo y Complejidad</div>
  <div class="row4">
    <div>
      <div class="lbl">A. Volumen de Operaciones <span id="coef-vol-lbl" style="color:var(--text-muted)">(×1.0)</span></div>
      <div class="btn-grp" id="grp-vol"></div>
      <div class="crit-desc" id="desc-vol"></div>
    </div>
    <div>
      <div class="lbl">B. Complejidad Operativa <span id="coef-comp-lbl" style="color:var(--text-muted)">(×1.0)</span></div>
      <div class="btn-grp" id="grp-comp"></div>
      <div class="crit-desc" id="desc-comp"></div>
    </div>
    <div>
      <div class="lbl">C. Riesgo / Exposición Fiscal <span id="coef-riesg-lbl" style="color:var(--text-muted)">(×1.0)</span></div>
      <div class="btn-grp" id="grp-riesg"></div>
      <div class="crit-desc" id="desc-riesg"></div>
    </div>
    <div>
      <div class="lbl">D. Urgencia / Tiempo Entrega <span id="coef-urg-lbl" style="color:var(--text-muted)">(×1.0)</span></div>
      <div class="btn-grp" id="grp-urg"></div>
      <div class="crit-desc" id="desc-urg"></div>
    </div>
  </div>
  <div class="coef-note" id="coef-note">Coeficiente de Multiplicador Global: 1.00</div>
</div>

<div id="resultado-box" class="hidden">
  <div class="result-green">
    <div style="display:flex;justify-content:space-between;align-items:flex-start">
      <div>
        <div style="font-size:11px;color:var(--brand-accent);font-weight:700;letter-spacing:0.05em">✅ HONORARIO SUGERIDO SAE (CON PRIMA DE RIESGO Y RESPONSABILIDAD MATRICULAR)</div>
        <div style="font-size:36px;font-weight:800;color:var(--brand-accent);margin:4px 0" id="hon-sae-val">$0</div>
        <div style="font-size:12px;color:var(--brand-accent);font-weight:500" id="hon-sae-det"></div>
        <div style="font-size:10px;color:var(--brand-accent);opacity:.75;margin-top:2px">Honorario sugerido sin IVA · valores de referencia ajustables</div>
      </div>
      <div style="background:rgba(30,113,69,0.1);padding:10px 14px;border-radius:8px;border:1px solid var(--brand-accent);text-align:right">
        <div style="font-size:10px;color:var(--brand-accent);font-weight:700">RESPONSABILIDAD SOLIDARIA Y MATRÍCULA</div>
        <div style="font-size:14px;font-weight:700;color:var(--brand-accent)" id="garantia-val">$0</div>
        <div style="font-size:10px;color:var(--brand-accent)">Incluido en la cobertura del honorario</div>
      </div>
    </div>
  </div>
</div>

<div class="card" style="margin-top:14px">
  <div class="sec-hdr" style="background:var(--brand-warning)">③ Comparar con honorario cobrado actualmente</div>
  <span class="lbl">¿Cuánto cobrás actualmente por este servicio integral? ($)</span>
  <input type="number" id="hon-actual" placeholder="0" style="width:220px" oninput="calcSim()"/>
  <div id="comp-result" class="hidden" style="margin-top:12px">
    <div class="row3" style="margin-bottom:10px">
      <div class="stat"><div class="stat-lbl">Brecha / Pérdida mensual</div><div class="stat-val" id="stat-diff">$0</div></div>
      <div class="stat"><div class="stat-lbl">Grado de Valor Alcanzado</div><div class="stat-val" id="stat-equil">0%</div></div>
      <div class="stat"><div class="stat-lbl">Múltiplo de Riesgo (Multa Art 38 vs Hon)</div><div class="stat-val" id="stat-ratio" style="color:var(--brand-danger)">—</div></div>
    </div>
    
    <!-- GRÁFICO DE BARRAS COMPARATIVO -->
    <div class="chart-box">
      <div style="font-size:11px;font-weight:700;color:var(--text-secondary);margin-bottom:6px">COMPARATIVA VISUAL DE TARIFA Y COBERTURA</div>
      <canvas id="chart-sim-barras" width="450" height="130"></canvas>
      <div class="chart-legend">
        <div class="legend-item"><span class="legend-dot" style="background:#C00000"></span>Cobrado Actual</div>
        <div class="legend-item"><span class="legend-dot" style="background:#2B5EA7"></span>Piso Costo Operativo</div>
        <div class="legend-item"><span class="legend-dot" style="background:#1E7145"></span>Sugerido SAE</div>
      </div>
    </div>

    <div class="alarm-box" id="sem-hon"></div>
  </div>
</div>

<div class="card">
  <div class="sec-hdr" style="background:#7B0000">④ Análisis de exposición a multas y transferencia de riesgo (Ley 11.683 mod. 27.799)</div>
  <div style="font-size:12px;color:var(--text-secondary);margin-bottom:12px;line-height:1.4">
    Ingresá la cantidad de DDJJ u obligaciones por tipo para cuantificar la contingencia económica real que el estudio administra y previene para el cliente.
  </div>
  <div id="multa-rows"></div>
  <div id="multa-result" class="hidden">
    <div class="result-red">
      <div style="font-size:11px;color:#7B0000;font-weight:700">🚨 EXPOSICIÓN TOTAL A CONTINGENCIAS Y MULTAS FISCALES</div>
      <div style="font-size:30px;font-weight:800;color:#7B0000;margin:4px 0" id="total-multas-val">$0</div>
      <div style="font-size:11px;color:#7B0000">Si cobrás un honorario sub-remunerado, estás asumiendo la transferencia de este riesgo patrimonial sin el respaldo económico adecuado.</div>
    </div>
    <div class="row2" style="margin-top:10px" id="ratio-row">
      <div class="stat"><div class="stat-lbl">Ratio de Exposición al Riesgo</div><div class="stat-val" style="color:var(--brand-danger)" id="ratio-val">—</div></div>
      <div class="stat"><div class="stat-lbl">Meses de Honorario para Cubrir 1 Sanción</div><div class="stat-val" style="color:var(--brand-warning)" id="meses-val">—</div></div>
    </div>
    <div class="alarm-box" id="sem-multa"></div>
  </div>
  <div style="margin-top:10px;font-size:10px;color:var(--text-muted);font-style:italic">Valores de base mínima Ley 11.683 mod. 27.799. Actualización por UVA desde 01/01/2027.</div>
</div>
</div><!-- /tab-sim -->

<!-- ══ PRESUPUESTO ══════════════════════════════════════════ -->
<div id="tab-presupuesto" class="hidden">
  <div class="no-print" style="display:flex;justify-content:flex-end;margin-bottom:12px;">
    <button class="save-btn" style="background:var(--brand-blue)" onclick="window.print()">🖨️ Imprimir / Guardar en PDF</button>
  </div>
  
  <div class="pres-container">
    <header class="pres-header">
      <div class="pres-firm-info">
        <h1 class="pres-editable" contenteditable="true">ESTUDIO CONTABLE XXX</h1>
        <p>Matrícula Prof.: <span class="pres-editable" contenteditable="true">CPCE MZA N° X.XXX</span></p>
        <p>Contacto: <span class="pres-editable" contenteditable="true">contacto@estudio.com | +54 9 261 000-0000</span></p>
      </div>
      <div class="pres-meta">
        <p><strong>PRESUPUESTO N°:</strong> <span class="pres-editable" contenteditable="true">0001-2026</span></p>
        <p><strong>Fecha:</strong> <span id="pres-date">05/08/2026</span></p>
        <p><strong>Vigencia:</strong> <span class="pres-editable" contenteditable="true">10 días corridos</span></p>
      </div>
    </header>

    <div class="pres-sec-title">Información del Cliente</div>
    <div class="pres-client-box">
      <div><strong>Razón Social / Nombre:</strong> <span class="pres-editable" contenteditable="true">Empresa / Cliente CPT</span></div>
      <div><strong>CUIT:</strong> <span class="pres-editable" contenteditable="true">30-00000000-0</span></div>
      <div><strong>Atención:</strong> <span class="pres-editable" contenteditable="true">Contacto Principal</span></div>
      <div><strong>Condición IVA:</strong> <span class="pres-editable" contenteditable="true">Responsable Inscripto</span></div>
    </div>

    <div class="pres-sec-title">Propuesta de Servicios Profesionales</div>
    <table class="pres-table">
      <thead>
        <tr>
          <th>Descripción del Servicio Seleccionado</th>
          <th style="text-align: right;">Honorario Mensual</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>
            <strong id="pres-servicio-titulo">Servicio Profesional Integral</strong>
            <ul class="pres-scope-list" id="pres-servicio-lista">
              <li>Asesoramiento impositivo y contable mensual recurrente.</li>
              <li>Liquidación y seguimiento de obligaciones de acuerdo con el perfil seleccionado.</li>
            </ul>
            <div style="margin-top:8px;font-size:12px;color:var(--text-secondary)">
              <strong>Ponderación del Perfil:</strong> Volumen <span id="pres-vol">Chico</span> | Complejidad <span id="pres-comp">Estándar</span> | Riesgo <span id="pres-riesg">Medio</span> | Urgencia <span id="pres-urg">Normal</span>
            </div>
          </td>
          <td class="pres-price-col"><span class="pres-editable" contenteditable="true" id="pres-monto">$0</span></td>
        </tr>
      </tbody>
    </table>

    <div class="pres-sec-title">Condiciones y Pautas de Contratación</div>
    <div class="pres-terms-box">
      <ol class="pres-terms-list">
        <li><strong>Modalidad y Vencimiento:</strong> Los honorarios correspondientes al abono mensual deberán ser cancelados del <strong>1 al 10 de cada mes</strong> mediante transferencia bancaria.</li>
        <li><strong>Ajuste de Honorarios:</strong> El honorario pactado está <strong>sujeto a ajuste por variación en el valor de la Unidad Periódica de Servicios (UPS)</strong> según las escalas del Consejo Profesional de Ciencias Económicas y/o la pauta inflacionaria.</li>
        <li><strong>Permanencia de Paquetes Anualizados:</strong> Al optar por la mensualización de trabajos anuales (Balance, IG, IBP/AP), la rescisión anticipada del servicio antes de cumplir el ciclo de 12 meses exigirá la cancelación del saldo remanente acumulado.</li>
        <li><strong>Cumplimiento de Plazos:</strong> La liquidación en tiempo y forma por parte del estudio queda supeditada a la entrega de la documentación requerida antes del día 5 de cada mes.</li>
      </ol>
    </div>

    <div class="pres-signatures">
      <div class="pres-sig-line">Estudio Profesional</div>
      <div class="pres-sig-line">Conformidad del Cliente</div>
    </div>
  </div>
</div>

<!-- ══ CARTERA ══════════════════════════════════════════ -->
<div id="tab-cartera" class="hidden">
<div class="card">
  <div class="sec-hdr" style="background:var(--brand-dark)">Cartera de Clientes — Análisis de Brecha y Riesgo Acumulado</div>
  <div style="overflow-x:auto">
  <table id="cartera-table">
    <thead><tr>
      <th>Cliente</th><th>UPS Base</th><th>Volumen</th><th>Complejidad</th><th>Riesgo</th><th>Urgencia</th>
      <th style="color:#7DFFBA">Hon. SAE Sugerido</th><th>Hon. Actual ($)</th><th>Brecha Mensual</th><th>% Valor</th>
    </tr></thead>
    <tbody id="cartera-body"></tbody>
    <tfoot><tr style="background:var(--brand-accent-bg);font-weight:700">
      <td colspan="6" style="padding:10px;text-align:right;color:var(--brand-accent)">TOTALES CARTERA</td>
      <td style="padding:10px;color:var(--brand-accent)" id="ct-sae">$0</td>
      <td style="padding:10px" id="ct-act">$0</td>
      <td style="padding:10px;color:var(--brand-danger)" id="ct-brecha">$0</td>
      <td style="padding:10px"></td>
    </tr></tfoot>
  </table>
  </div>
  <div class="row3" style="margin-top:14px">
    <div class="stat"><div class="stat-lbl">Honorarios Sugeridos Totales</div><div class="stat-val" style="color:var(--brand-accent)" id="cs-sae">$0</div></div>
    <div class="stat"><div class="stat-lbl">Facturación Actual Real</div><div class="stat-val" id="cs-act">$0</div></div>
    <div class="stat"><div class="stat-lbl">Brecha de Facturación Mensual</div><div class="stat-val" style="color:var(--brand-danger)" id="cs-brecha">$0</div></div>
  </div>
</div>
</div>

<!-- ══ COSTOS Y CAPACIDAD ══════════════════════════════════════════ -->
<div id="tab-costos" class="hidden">
<div class="row2">
<div>
  <div class="card">
    <div class="sec-hdr" style="background:var(--brand-dark)">Bloque A — Remuneración Pretendida del Profesional</div>
    <span class="lbl">Retiro Mensual / Honorario Propio Deseado ($)</span>
    <input type="number" id="c-salario" value="3000000" oninput="calcCostos()"/>
  </div>
  <div class="card">
    <div class="sec-hdr" style="background:var(--brand-blue)">Bloque B — Estructura de Matrícula y Cargas Personales</div>
    <span class="lbl">Monotributo / Impuestos Personales ($)</span><input type="number" id="c-mt" value="100000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Caja Previsional / Jubilación ($)</span><input type="number" id="c-caja" value="130000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Capacitaciones y Posgrados ($)</span><input type="number" id="c-capac" value="30000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Movilidad / Traslados a Fiscalizaciones ($)</span><input type="number" id="c-comb" value="72000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Representación y Salidas con Clientes ($)</span><input type="number" id="c-comida" value="66000" oninput="calcCostos()"/>
    <div class="alarm-box" style="background:#D6E4F0;color:var(--brand-blue);margin-top:10px;font-size:12px" id="subB">Subtotal B: $0</div>
  </div>
  <div class="card">
    <div class="sec-hdr" style="background:var(--brand-warning)">Bloque C — Costos Fijos del Estudio y Cobertura Operativa</div>
    <span class="lbl">Sueldo Empleados / Colaboradores (Bruto + Cargas) ($)</span><input type="number" id="c-emp" value="800000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Matrícula Profesional CPCE Mendoza ($)</span><input type="number" id="c-mat" value="12000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Alquiler Oficina / Espacio ($)</span><input type="number" id="c-alq" value="250000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Internet / Telefonía / Fibra ($)</span><input type="number" id="c-int" value="58000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Servicios (Luz, Gas, Agua, Limpieza) ($)</span><input type="number" id="c-luz" value="155000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Software Contable, Servidores y Licencias ($)</span><input type="number" id="c-soft" value="85000" oninput="calcCostos()" style="margin-bottom:8px"/>
    <span class="lbl">Fondo de Cobertura de Contingencias y Seguro Profesional ($)</span><input type="number" id="c-seguro" value="100000" oninput="calcCostos()"/>
    <div class="alarm-box" style="background:#FCE4D6;color:var(--brand-warning);margin-top:10px;font-size:12px" id="subC">Subtotal C: $0</div>
  </div>
</div>
<div>
  <div class="result-green" style="margin-bottom:14px;border-radius:12px;padding:18px">
    <div style="font-size:11px;color:var(--brand-accent);font-weight:700">💼 ESTRUCTURA MENSUAL DE COSTOS Y REQUERIMIENTO DEL ESTUDIO</div>
    <div style="font-size:34px;font-weight:800;color:var(--brand-accent);margin:4px 0" id="c-total">$0</div>
    <div style="font-size:11px;color:var(--brand-accent)">Monto total para cubrir retiro profesional, matrícula, costos fijos y fondo de contingencia.</div>
  </div>

  <!-- GRÁFICO DE DONA DE COSTOS -->
  <div class="chart-box" style="margin-bottom:14px">
    <div style="font-size:11px;font-weight:700;color:var(--text-secondary);margin-bottom:6px">DISTRIBUCIÓN DE LA ESTRUCTURA DE COSTOS</div>
    <canvas id="chart-dona-costos" width="200" height="200"></canvas>
    <div class="chart-legend">
      <div class="legend-item"><span class="legend-dot" style="background:#1E7145"></span>Bloque A: Retiro Prof.</div>
      <div class="legend-item"><span class="legend-dot" style="background:#2B5EA7"></span>Bloque B: Impuestos/Cargas</div>
      <div class="legend-item"><span class="legend-dot" style="background:#C55A11"></span>Bloque C: Estructura Fija</div>
    </div>
  </div>
  
  <div class="card">
    <div class="sec-hdr" style="background:var(--brand-dark)">Capacidad Operativa Interna del Estudio</div>
    <span class="lbl">Días laborables por mes</span><input type="number" id="c-dias" value="22" oninput="calcCostos()" style="margin-bottom:8px;width:120px"/>
    <span class="lbl">Horas productivas de la estructura por día</span><input type="number" id="c-hs" value="7" oninput="calcCostos()" style="margin-bottom:8px;width:120px"/>
    <span class="lbl">Tipo de Cambio Referencia USD/ARS</span><input type="number" id="c-tc" value="1300" oninput="calcCostos()" style="width:140px"/>
    
    <div class="row2" style="margin-top:14px;gap:10px">
      <div class="stat">
        <div class="stat-lbl">Costo de Mantener la Estructura (por Hora)</div>
        <div class="stat-val" id="c-cph-ars">$0</div>
        <div style="font-size:9px;color:var(--text-muted);margin-top:2px">Uso interno para absorción de costos fijos</div>
      </div>
      <div class="stat">
        <div class="stat-lbl">Costo Estructura en USD</div>
        <div class="stat-val" id="c-cph-usd">U$D 0</div>
        <div style="font-size:9px;color:var(--text-muted);margin-top:2px">Referencia internacional</div>
      </div>
    </div>
  </div>
  
  <div class="card">
    <div class="sec-hdr" style="background:var(--brand-accent)">⚖️ Punto de Equilibrio de Cartera</div>
    <div style="font-size:12px;color:var(--text-secondary);margin-bottom:12px">
      Cantidad de clientes mínimos según perfil de servicio para cubrir el 100% de la estructura de costos y el retiro profesional.
    </div>
    <div id="equilibrio-rows"></div>
  </div>
</div>
</div>
</div>

<!-- ══ COMPARATIVA CPCE MENDOZA ══════════════════════════════════════════ -->
<div id="tab-cmp" class="hidden">
<div class="card">
  <div class="sec-hdr" style="background:var(--brand-dark)">Comparativa SAE vs. Mínimos Éticos CPCE Mendoza</div>
  <div style="font-size:12px;color:var(--text-secondary);margin-bottom:12px;line-height:1.4">
    Los honorarios institucionales del CPCE Mendoza constituyen el <strong>piso mínimo de la profesión</strong> (100%). El modelo SAE incorpora adicionalmente la prima por volumen, riesgo fiscal y nivel de urgencia. Valores de referencia: <strong>Anexo I — agosto 2026</strong>.
  </div>
  <div style="overflow-x:auto">
  <table id="cmp-table">
    <thead><tr>
      <th>Servicio Profesional</th>
      <th style="color:#7DFFBA">SAE Estándar</th><th style="color:#7DFFBA">SAE Riesgo Medio</th><th style="color:#7DFFBA">SAE Riesgo Alto</th>
      <th style="color:#93C5FD">Mínimo CPCE</th><th style="color:#93C5FD">Sugerido CPCE</th>
      <th>Diagnóstico de Alineación</th>
    </tr></thead>
    <tbody id="cmp-body"></tbody>
  </table>
  </div>
  <div style="margin-top:12px;font-size:11px;color:var(--text-secondary);background:var(--surface-1);padding:10px;border-radius:6px;border:1px solid var(--border)">
    <strong>Notas de comparación:</strong><br>
    · <em>Liquidación de sueldos</em>: se compara contra la escala del CPCE para 5 empleados (3 a tarifa plena + 2 adicionales → $130.000 baja / $217.350 media / $299.700 alta).<br>
    · <em>Balance + DDJJ</em>: se compara contra la suma de los mínimos de Balance + Ganancias PJ + Bienes Personales ($1.498.200, baja).<br>
    · Las columnas "SAE Riesgo Medio / Alto" usan los multiplicadores reales del simulador (×1,2 y ×1,5).
  </div>
  <div style="margin-top:12px;font-size:11px;color:var(--text-secondary);background:var(--surface-1);padding:10px;border-radius:6px;border:1px solid var(--border)">
    <strong>Criterio del Semáforo Institucional:</strong><br>
    🔴 <strong>Sub-remunerado (&lt; 100% CPCE):</strong> Por debajo del piso ético institucional. Riesgo severo de mala praxis e insostenibilidad del estudio.<br>
    🟡 <strong>Piso Ético / Estándar (100% a 130% CPCE):</strong> Cubre costos básicos y responsabilidad estándar.<br>
    🟢 <strong>Asesoría de Valor (&gt; 130% CPCE):</strong> Asesoramiento estratégico con cobertura completa de riesgo fiscal y patrimonial.
  </div>
</div>
</div>

<!-- ══ ADMIN ══════════════════════════════════════════════ -->
<div id="tab-admin" class="hidden">
<div id="admin-login">
  <div class="card pw-box">
    <div class="sec-hdr" style="background:#7B0000">Panel de Administración Centralized Zone</div>
    <div style="font-size:12px;color:var(--text-secondary);margin-bottom:14px">Acceso restringido para coordinadores institucionales del sistema SAE Zona Este.</div>
    <span class="lbl">Contraseña de Administrador</span>
    <input type="password" id="pwd-input" placeholder="••••••••••" onkeydown="if(event.key==='Enter')tryLogin()"/>
    <div id="pwd-err" class="err hidden">Contraseña incorrecta</div>
    <button class="primary-btn" style="margin-top:14px" onclick="tryLogin()">Ingresar al Panel</button>
  </div>
</div>
<div id="admin-panel" class="hidden">
  <div class="card">
    <div class="sec-hdr" style="background:#7B0000">⚙️ Parámetros del Sistema y Paridades Fisclo-Económicas</div>
    <div class="row2">
      <div>
        <div style="font-weight:600;font-size:14px;margin-bottom:10px">Unidad Periódica de Servicios (UPS)</div>
        <span class="lbl">Valor UPS Vigente ($)</span>
        <input type="number" id="a-ups" style="width:200px"/>
      </div>
      <div>
        <div style="font-weight:600;font-size:14px;margin-bottom:10px">Multas Ley 11.683 (Referencia de Exposición)</div>
        <span class="lbl">Art. 38 — Persona Humana ($)</span><input type="number" id="a-m1" style="margin-bottom:8px"/>
        <span class="lbl">Art. 38 — Sociedad / Jurídica ($)</span><input type="number" id="a-m2" style="margin-bottom:8px"/>
        <span class="lbl">Art. 38 — DDJJ Informativa ($)</span><input type="number" id="a-m3" style="margin-bottom:8px"/>
        <span class="lbl">Art. 38 — DDJJ Informativa Persona Jurídica ($)</span><input type="number" id="a-m6" style="margin-bottom:8px"/>
        <span class="lbl">Art. 39 — Deberes Formales ($)</span><input type="number" id="a-m4" style="margin-bottom:8px"/>
        <span class="lbl">Art. 39 — Requerimientos Formales ($)</span><input type="number" id="a-m5"/>
      </div>
    </div>
    <div style="display:flex;gap:10px;align-items:center;margin-top:18px;flex-wrap:wrap">
      <button class="save-btn" onclick="adminSave()">Guardar Cambios</button>
      <button class="save-btn" style="background:var(--brand-accent)" onclick="adminSaveAndReturn()">✅ Guardar y Volver al Simulador</button>
      <span id="save-ok" class="ok hidden">✅ Guardado correctamente</span>
      <button class="ghost-btn" onclick="adminLogout()" style="margin-left:auto">Cerrar Sesión</button>
    </div>
  </div>
  <div class="card" style="font-size:12px;color:var(--text-secondary)">
    <strong>Nota de Configuración:</strong> Los cambios aplicados se guardan localmente en el navegador. Para distribuir una versión preconfigurada a la delegación Zona Este, exporte o comparta esta herramienta guardada.
  </div>
</div>
</div>

</div><!-- /app -->

<script>
const SVCS=[
  {n:"Consulta Monotributo / Orientación", c:"Consultas", u:1.00},
  {n:"Consulta Responsable Inscripto", c:"Consultas", u:1.29},
  {n:"Consulta Societaria / Estructuración", c:"Consultas", u:1.71},
  {n:"Evaluación de Constitución de Empresa", c:"Consultas", u:3.00},
  {n:"Monotributo Servicios (Gestión Integral)", c:"Mensual", u:0.86},
  {n:"Monotributo Comercio (Gestión Integral)", c:"Mensual", u:1.14},
  {n:"IVA + IIBB Local Básico", c:"Mensual", u:5.00},
  {n:"IVA + IIBB + 1 a 3 Empleados", c:"Mensual", u:7.00},
  {n:"Mayor Volumen Documental / Pyme", c:"Mensual", u:4.00},
  {n:"Conv. Multilateral ≤2 juris.", c:"Mensual", u:7.14},
  {n:"Conv. Multilateral 3-5 juris.", c:"Mensual", u:8.57},
  {n:"Conv. Multilateral Complejo", c:"Mensual", u:10.43},
  {n:"Acompañamiento Cierre Contable Pyme", c:"Mensual", u:3.33},
  {n:"Prog. Enlazados Inscripción", c:"Laboral", u:3.00},
  {n:"Prog. Enlazados Mensual", c:"Laboral", u:1.00},
  {n:"Liquidación ≤5 empleados", c:"Laboral", u:3.00},
  {n:"Por empleado adicional", c:"Laboral", u:0.50},
  {n:"Liquidación final / Telegramas", c:"Laboral", u:1.50},
  {n:"Acompañamiento Inspección Laboral", c:"Laboral", u:7.20},
  {n:"Recategorización Monotributo", c:"Semestral", u:3.00},
  {n:"Certificación de Ingresos MT", c:"Certificaciones", u:4.00},
  {n:"Certificación de Ingresos RI", c:"Certificaciones", u:5.00},
  {n:"Manifestación de Bienes", c:"Certificaciones", u:10.00},
  {n:"Balance sin actividad", c:"Certificaciones", u:10.00},
  {n:"Balance Pyme / Certificado", c:"Certificaciones", u:14.30},
  {n:"Balance Mediana Empresa", c:"Certificaciones", u:26.00},
  {n:"Balance Pyme + IG + IBPAP", c:"Anuales", u:40.00},
  {n:"Balance Pyme + IG + IBPAP Mensual", c:"Anuales", u:3.33},
  {n:"Ganancias Persona Humana", c:"Anuales", u:14.10},
  {n:"Ganancias PH seguimiento Mensual", c:"Anuales", u:1.00},
  {n:"Ganancias PH Anticipos / Seguimiento", c:"Anuales", u:1.00},
  {n:"Bienes Personales", c:"Anuales", u:14.00},
  {n:"Ganancias Persona Jurídica", c:"Anuales", u:20.30},
  {n:"Defensa Fiscalización AFIP/ATM", c:"Contingencias", u:8.00},
  {n:"Plan de Pagos / Moratoria / Acompañamiento", c:"Contingencias", u:3.00},
  {n:"Constitución E-SAS / Estructura", c:"Societario", u:20.00},
  {n:"Modificaciones Societarias", c:"Societario", u:8.80},
];

const CPCE=[
  // Valores actualizados al Anexo I del CPCE Mendoza — agosto 2026
  // b = mínimo (complejidad baja) | m = media | a = alta, en $
  {n:"Monotributo mensual",            u:0.86, b:31250,  m:49950,  a:62450},
  {n:"IVA + IIBB Local",               u:5.00, b:137350, m:149850, a:162300},
  {n:"Conv. Multilateral",             u:7.14, b:162300, m:187300, a:212250},
  {n:"Liquidación sueldos (≤5 empl.)", u:3.00, b:130000, m:217350, a:299700},
  {n:"Ganancias PH (anual)",           u:14.10,b:561850, m:649200, a:786550},
  {n:"Bienes Personales (anual)",      u:14.00,b:312150, m:362100, a:437000},
  {n:"Ganancias PJ (anual)",           u:20.30,b:811500, m:936350, a:1136100},
  {n:"Balance + DDJJ (anual)",         u:40.00,b:1498200,m:null,   a:null},
  {n:"Certificación ingresos",         u:4.00, b:74950,  m:null,   a:null},
  {n:"Manifestación de bienes",        u:10.00,b:374550, m:null,   a:null},
  {n:"Hora profesional (Uso Interno)", u:1.00, b:43700,  m:62450,  a:81150},
  {n:"Plan de pagos / Moratoria",      u:3.00, b:106150, m:137350, a:162300},
];

const CATS=[...new Set(SVCS.map(s=>s.c))];

const COEF={
  vol:{Chico:1.0,Mediano:1.35,Grande:1.80},
  comp:{Estándar:1.0,Complejo:1.3,Crítico:1.6},
  riesg:{Bajo:1.0,Medio:1.2,Crítico:1.5},
  urg:{Normal:1.0,Urgente:1.4}
};

const COEF_DESCS={
  vol:{
    Chico: "Facturación hasta 10-15 SMVM / Mono-sucursal / Hasta 50 comprobantes mensuales.",
    Mediano: "Facturación entre 15 y 60 SMVM / 2 a 3 sucursales / Entre 51 y 300 comprobantes mensuales.",
    Grande: "Facturación >60 SMVM / Multi-sucursal / Más de 300 comprobantes o volumen masivo."
  },
  comp:{
    Estándar: "Comercio/Servicio simple sin empleados, IIBB local, comprobantes electrónicos puros.",
    Complejo: "Con empleados, Convenio Multilateral, impo/expo puntual, retenciones, contabilidad bimodal.",
    Crítico: "Regímenes promocionados, criptoactivos/DeFi, interjurisdiccional, estructuras complejas/auditoría."
  },
  riesg:{
    Bajo: "Cumplimiento regular en tiempo/forma, historial limpio, bajo perfil, sin pasivos contingentes.",
    Medio: "Rectificativas frecuentes por distorsiones, inconsistencias menores sistémicas, volumen medio.",
    Crítico: "Fiscalización/inspección activa, riesgo Penal Tributario, inconsistencias graves, activos no declarados."
  },
  urg:{
    Normal: "Documentación entregada en fechas límite (ej. antes del 5). Flujo regular de trabajo.",
    Urgente: "Entrega fuera de término del cliente (requiere horas extra); vencimientos perentorios <48-72hs."
  }
};

let CFG={ups:40000,fines:{m1:220000,m2:440000,m3:5000000,m6:10000000,m4:150000,m5:500000}};
let selVol='Chico', selComp='Estándar', selRiesg='Medio', selUrg='Normal';

const $ = id => document.getElementById(id);
const pesos = n => '$ '+Math.round(n).toLocaleString('es-AR');
const show = (el,v) => el.classList[v?'remove':'add']('hidden');

// ── Tab switching ──────────────────────────────────────────
function showTab(id, btn) {
  document.querySelectorAll('[id^="tab-"]').forEach(el=>el.classList.add('hidden'));
  document.querySelectorAll('.tab').forEach(el=>{el.classList.remove('active');el.classList.remove('admin-tab-active')});
  $('tab-'+id).classList.remove('hidden');
  btn.classList.add('active');
  if(id==='costos') calcCostos();
  if(id==='cmp') buildCmpTable();
  if(id==='presupuesto') syncPresupuesto();
}

// ── Build service dropdowns ─────────────────────────────────
function buildSvcRows() {
  const cont = $('svc-rows');
  cont.innerHTML = '';
  for(let i=0;i<5;i++){
    const div=document.createElement('div');
    div.className='svc-row';
    div.innerHTML=`
      <select id="svc-${i}" onchange="calcSim()">
        <option value="">— Seleccionar servicio —</option>
        ${CATS.map(cat=>`<optgroup label="${cat}">${SVCS.filter(s=>s.c===cat).map(s=>`<option value="${s.n}">${s.n}</option>`).join('')}</optgroup>`).join('')}
      </select>
      <span id="svc-ups-${i}" style="font-size:12px;color:var(--text-secondary);text-align:center"></span>
      <span id="svc-hon-${i}" style="font-size:13px;font-weight:600;color:var(--brand-accent);text-align:right"></span>`;
    cont.appendChild(div);
  }
}

// ── Build button groups ────────────────────────────────────
function buildBtnGroup(containerId, coefKey, stateGetter, stateSetter) {
  const cont = $(containerId);
  cont.innerHTML = '';
  Object.keys(COEF[coefKey]).forEach(opt=>{
    const b=document.createElement('button');
    b.className='btn-opt'+(stateGetter()===opt?' sel':'');
    b.textContent=opt;
    b.onclick=()=>{stateSetter(opt);cont.querySelectorAll('.btn-opt').forEach(x=>x.classList.remove('sel'));b.classList.add('sel');updateCoefLabels();calcSim();};
    cont.appendChild(b);
  });
}

function updateCoefLabels() {
  $('coef-vol-lbl').textContent=`(×${COEF.vol[selVol].toFixed(2)})`;
  $('coef-comp-lbl').textContent=`(×${COEF.comp[selComp].toFixed(2)})`;
  $('coef-riesg-lbl').textContent=`(×${COEF.riesg[selRiesg].toFixed(2)})`;
  $('coef-urg-lbl').textContent=`(×${COEF.urg[selUrg].toFixed(2)})`;

  $('desc-vol').textContent=COEF_DESCS.vol[selVol];
  $('desc-comp').textContent=COEF_DESCS.comp[selComp];
  $('desc-riesg').textContent=COEF_DESCS.riesg[selRiesg];
  $('desc-urg').textContent=COEF_DESCS.urg[selUrg];

  const t=COEF.vol[selVol]*COEF.comp[selComp]*COEF.riesg[selRiesg]*COEF.urg[selUrg];
  $('coef-note').textContent=`Multiplicador Global de Riesgo y Complejidad: ${COEF.vol[selVol].toFixed(2)} (Volumen) × ${COEF.comp[selComp].toFixed(2)} (Complejidad) × ${COEF.riesg[selRiesg].toFixed(2)} (Riesgo) × ${COEF.urg[selUrg].toFixed(2)} (Urgencia) = ${t.toFixed(2)}x`;
  if(t>=2.5){ $('coef-note').textContent+=' ⚠️ Multiplicador ≥ 2,5x: validar y negociar con el cliente.'; }
}

// ── Sincronizar datos con Presupuesto ─────────────────────
function syncPresupuesto() {
  $('pres-date').innerText = new Date().toLocaleDateString('es-AR');
  $('pres-vol').innerText = selVol;
  $('pres-comp').innerText = selComp;
  $('pres-riesg').innerText = selRiesg;
  $('pres-urg').innerText = selUrg;

  const seleccionados = [];
  for(let i=0;i<5;i++){
    const val = $(`svc-${i}`).value;
    if(val) seleccionados.push(val);
  }

  const listEl = $('pres-servicio-lista');
  const titleEl = $('pres-servicio-titulo');

  if(seleccionados.length > 0){
    titleEl.innerText = seleccionados.length === 1 ? seleccionados[0] : "Propuesta Integral de Servicios Contables";
    listEl.innerHTML = seleccionados.map(s => `<li>${s}</li>`).join('');
  } else {
    titleEl.innerText = "Servicio Profesional Personalizado";
    listEl.innerHTML = `<li>Asesoramiento impositivo y contable general.</li>`;
  }

  const honSAE = window._honSAE || 0;
  $('pres-monto').innerText = Math.round(honSAE).toLocaleString('es-AR');
}

// ── Build multa rows ───────────────────────────────────────
function buildMultaRows() {
  const cont = $('multa-rows');
  cont.innerHTML = '';
  const MLABELS=[
    ['m1','Art. 38 — Omisión DDJJ Persona Humana (Mínimo)','var(--brand-danger)'],
    ['m2','Art. 38 — Omisión DDJJ Sociedad / Persona Jurídica','var(--brand-danger)'],
    ['m3','Art. 38 — Omisión DDJJ Informativa (Régimen de Información)','#7B0000'],
    ['m6','Art. 38 — Omisión DDJJ Informativa Persona Jurídica','#7B0000'],
    ['m4','Art. 39 — Incumplimiento Deberes Formales (Sanciones Mínimas)','var(--brand-warning)'],
    ['m5','Art. 39 — Incumplimiento de Requerimiento Informativo','var(--brand-warning)'],
  ];
  MLABELS.forEach(([key,lbl,color],i)=>{
    const div=document.createElement('div');
    div.style.cssText=`display:grid;grid-template-columns:1fr 80px 120px 130px;gap:10px;align-items:center;padding:6px 10px;background:${i%2?'transparent':'var(--surface-1)'};border-radius:6px;margin-bottom:4px`;
    div.innerHTML=`<span style="font-size:12px;font-weight:500">${lbl}</span>
      <input type="number" min="0" value="0" id="dj-${key}" style="text-align:center;width:100%" oninput="calcMultas()"/>
      <span id="base-${key}" style="font-size:11px;color:var(--text-muted);text-align:center">${pesos(CFG.fines[key])} c/u</span>
      <span id="sub-${key}" style="font-size:13px;font-weight:600;color:${color};text-align:right">—</span>`;
    cont.appendChild(div);
  });
}

// ── Main sim calc ──────────────────────────────────────────
function calcSim() {
  let totalUPS=0, honBase=0;
  for(let i=0;i<5;i++){
    const sel=$(`svc-${i}`).value;
    const svc=SVCS.find(s=>s.n===sel);
    if(svc){
      $(`svc-ups-${i}`).textContent=svc.u.toFixed(2)+' UPS';
      $(`svc-hon-${i}`).textContent=pesos(svc.u*CFG.ups);
      totalUPS+=svc.u;
      honBase+=svc.u*CFG.ups;
    } else {
      $(`svc-ups-${i}`).textContent='';
      $(`svc-hon-${i}`).textContent='';
    }
  }
  const hasServices=totalUPS>0;
  show($('total-bar'),hasServices);
  show($('resultado-box'),hasServices);
  if(hasServices){
    $('total-ups-text').textContent=totalUPS.toFixed(2)+' UPS = '+pesos(honBase);
    const coef=COEF.vol[selVol]*COEF.comp[selComp]*COEF.riesg[selRiesg]*COEF.urg[selUrg];
    const honSAE=honBase*coef;
    const primaRiesgo = honSAE * 0.15;
    
    $('hon-sae-val').textContent=pesos(honSAE);
    $('hon-sae-det').textContent=`${totalUPS.toFixed(2)} UPS × ${pesos(CFG.ups)} × Multiplicador ${coef.toFixed(2)}x = ${pesos(honSAE)}`;
    $('garantia-val').textContent=pesos(primaRiesgo);

    const ha=parseFloat($('hon-actual').value)||0;
    const hasComp=ha>0;
    show($('comp-result'),hasComp);
    if(hasComp){
      const diff=honSAE-ha, equil=ha/honSAE;
      $('stat-diff').textContent=pesos(Math.abs(diff));
      $('stat-diff').style.color=diff>0?'var(--brand-danger)':'var(--brand-accent)';
      $('stat-equil').textContent=(equil*100).toFixed(1)+'%';
      $('stat-ratio').textContent=(CFG.fines.m1/ha).toFixed(1)+'x';
      
      const [em,et,ebg,efc]=equil>=1.0
        ?['🟢','EXCELENTE — Cobertura completa del valor y riesgo profesional','var(--brand-accent-bg)','var(--brand-accent)']
        :equil>=0.75
        ?['🟡','ATENCIÓN — Honorario sub-ponderado (revisar prima de riesgo)','var(--brand-warning-bg)','var(--brand-warning)']
        :['🔴','CRÍTICO — Honorario desvalorizado por debajo del costo y riesgo asumido','var(--brand-danger-bg)','var(--brand-danger)'];
      const sh=$('sem-hon'); sh.textContent=em+' '+et; sh.style.background=ebg; sh.style.color=efc;

      // Dibujar gráfico de barras comparativo
      drawBarrasSim(ha, honBase, honSAE);
    }
    window._honSAE=honSAE;
  } else {
    window._honSAE=0;
  }
  calcMultas();
}

// ── Dibujar Gráfico de Barras en Simulador ────────────────
function drawBarrasSim(act, base, sae) {
  const canvas = $('chart-sim-barras');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  const maxVal = Math.max(act, base, sae) * 1.15 || 1;
  const bars = [
    { label: 'Actual', val: act, color: '#C00000' },
    { label: 'Piso Costo', val: base, color: '#2B5EA7' },
    { label: 'SAE Sugerido', val: sae, color: '#1E7145' }
  ];

  const barWidth = 70;
  const gap = 50;
  const startX = 60;
  const chartHeight = 90;

  bars.forEach((b, i) => {
    const x = startX + i * (barWidth + gap);
    const h = (b.val / maxVal) * chartHeight;
    const y = chartHeight - h + 15;

    // Dibujar barra
    ctx.fillStyle = b.color;
    ctx.fillRect(x, y, barWidth, h);

    // Texto de monto sobre barra
    ctx.fillStyle = '#0F172A';
    ctx.font = 'bold 10px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(pesos(b.val), x + barWidth / 2, y - 5);
  });
}

// ── Multas calc ────────────────────────────────────────────
function calcMultas() {
  const keys=Object.keys(CFG.fines);
  let total=0;
  keys.forEach(k=>{
    const qty=parseInt($(`dj-${k}`).value)||0;
    const sub=qty*CFG.fines[k];
    total+=sub;
    $(`sub-${k}`).textContent=qty>0?pesos(sub):'—';
  });
  show($('multa-result'),total>0);
  if(total>0){
    $('total-multas-val').textContent=pesos(total);
    const ha=parseFloat($('hon-actual').value)||0;
    const showRatio=ha>0;
    show($('ratio-row'),showRatio);
    if(showRatio){
      const r=total/ha;
      $('ratio-val').textContent=r.toFixed(1)+'x';
      $('meses-val').textContent=r.toFixed(1)+' meses';
      const [em,et,ebg,efc]=r<=2
        ?['🟢','Exposición Moderada (≤2x honorarios)','var(--brand-accent-bg)','var(--brand-accent)']
        :r<=5
        ?['🟡','Exposición Elevada (2x a 5x honorarios)','var(--brand-warning-bg)','var(--brand-warning)']
        :r<=10
        ?['🔴','Exposición Crítica (5x a 10x honorarios)','var(--brand-danger-bg)','var(--brand-danger)']
        :['🚨','Exposición Extrema (>10x honorarios) — Cobertura indefendible','var(--brand-danger-bg)','#7B0000'];
      const sm=$('sem-multa'); sm.textContent=em+' '+et; sm.style.background=ebg; sm.style.color=efc;
    }
  }
}

// ── Build Cartera ──────────────────────────────────────────
function buildCartera() {
  const tbody=$('cartera-body');
  tbody.innerHTML = '';
  for(let i=0;i<10;i++){
    const tr=document.createElement('tr');
    tr.innerHTML=`
      <td><input type="text" id="cn-${i}" placeholder="Cliente ${i+1}" style="width:110px;font-size:12px" oninput="calcCartera()"/></td>
      <td><input type="number" id="cu-${i}" value="2.57" style="width:60px;font-size:12px;text-align:center" oninput="calcCartera()"/></td>
      <td><select id="cv-${i}" style="font-size:12px" onchange="calcCartera()">${Object.keys(COEF.vol).map(o=>`<option>${o}</option>`).join('')}</select></td>
      <td><select id="cc-${i}" style="font-size:12px" onchange="calcCartera()">${Object.keys(COEF.comp).map(o=>`<option>${o}</option>`).join('')}</select></td>
      <td><select id="cr-${i}" style="font-size:12px" onchange="calcCartera()">${Object.keys(COEF.riesg).map(o=>`<option${o==='Medio'?' selected':''}>${o}</option>`).join('')}</select></td>
      <td><select id="cu2-${i}" style="font-size:12px" onchange="calcCartera()">${Object.keys(COEF.urg).map(o=>`<option>${o}</option>`).join('')}</select></td>
      <td style="font-weight:600;color:var(--brand-accent);white-space:nowrap" id="chsae-${i}">$0</td>
      <td><input type="number" id="cha-${i}" value="0" style="width:95px;font-size:12px" oninput="calcCartera()"/></td>
      <td style="white-space:nowrap" id="chbr-${i}"></td>
      <td style="font-weight:600" id="chpct-${i}"></td>`;
    tbody.appendChild(tr);
  }
}

function calcCartera() {
  let totSAE=0,totAct=0;
  for(let i=0;i<10;i++){
    const ups=parseFloat($(`cu-${i}`).value)||0;
    const vol=$(`cv-${i}`).value, comp=$(`cc-${i}`).value, riesg=$(`cr-${i}`).value, urg=$(`cu2-${i}`).value;
    const honSAE=ups*CFG.ups*COEF.vol[vol]*COEF.comp[comp]*COEF.riesg[riesg]*COEF.urg[urg];
    const ha=parseFloat($(`cha-${i}`).value)||0;
    totSAE+=honSAE; totAct+=ha;
    $(`chsae-${i}`).textContent=pesos(honSAE);
    if(ha>0){
      const diff=honSAE-ha, equil=ha/honSAE;
      $(`chbr-${i}`).textContent=pesos(Math.abs(diff));
      $(`chbr-${i}`).style.color=diff>0?'var(--brand-danger)':'var(--brand-accent)';
      const pctColor=equil>=1.0?'var(--brand-accent)':equil>=0.75?'var(--brand-warning)':'var(--brand-danger)';
      $(`chpct-${i}`).textContent=(equil*100).toFixed(0)+'%';
      $(`chpct-${i}`).style.color=pctColor;
    } else { $(`chbr-${i}`).textContent=''; $(`chpct-${i}`).textContent=''; }
  }
  const brecha=totSAE-totAct;
  $('ct-sae').textContent=pesos(totSAE); $('cs-sae').textContent=pesos(totSAE);
  $('ct-act').textContent=pesos(totAct); $('cs-act').textContent=pesos(totAct);
  $('ct-brecha').textContent=pesos(brecha); $('cs-brecha').textContent=pesos(brecha);
  $('cs-brecha').style.color=brecha>0?'var(--brand-danger)':'var(--brand-accent)';
}

// ── Costos calc ────────────────────────────────────────────
function calcCostos() {
  const g=id=>parseFloat($(id).value)||0;
  const subA=g('c-salario');
  const subB=g('c-mt')+g('c-caja')+g('c-capac')+g('c-comb')+g('c-comida');
  const subC=g('c-emp')+g('c-mat')+g('c-alq')+g('c-int')+g('c-luz')+g('c-soft')+g('c-seguro');
  const total=subA+subB+subC;
  const hsMes=g('c-hs')*g('c-dias');
  const cphARS=hsMes>0?total/hsMes:0;
  const cphUSD=g('c-tc')>0?cphARS/g('c-tc'):0;
  
  $('subB').textContent='Subtotal B: '+pesos(subB);
  $('subC').textContent='Subtotal C: '+pesos(subC);
  $('c-total').textContent=pesos(total);
  $('c-cph-ars').textContent=pesos(cphARS);
  $('c-cph-usd').textContent='U$D '+Math.round(cphUSD).toLocaleString('es-AR');
  
  // Dibujar gráfico de dona
  drawDonaCostos(subA, subB, subC);

  const eqCont=$('equilibrio-rows');
  eqCont.innerHTML='';
  [
    {tipo:'Clientes Recurrentes Pyme (Gestión Integral)', ups: 8.0, nota:'IVA + IIBB + 1 a 3 Empleados ($280.000) + Ganancias PH seguimiento mensual ($40.000)'},
    {tipo:'Clientes Asesoría Anual con Balance', ups: 10.33, nota:'IVA + IIBB + 1 a 3 Empleados ($280.000) + Balance Pyme + IG + IBPAP Mensual ($133.145)'},
    {tipo:'Clientes Monotributo', ups: 1.0, nota:'Servicio base equivalente a 1 UPS ($40.000)'}
  ].forEach(({tipo, ups, nota})=>{
    const conMargen = ups * CFG.ups;
    const clientes = total > 0 && conMargen > 0 ? Math.ceil(total / conMargen) : '—';
    const div = document.createElement('div');
    div.style.cssText = 'margin-bottom:8px;padding:12px;background:var(--surface-1);border-radius:8px;border:1px solid var(--border)';
    div.innerHTML = `<div style="font-size:13px;font-weight:600">${tipo}</div>
      <div style="font-size:12px;color:var(--text-secondary);margin-top:2px">Honorario Ref. Sugerido: ${pesos(conMargen)} · Requeridos: <strong style="color:var(--brand-accent)">${clientes} clientes</strong></div>
      <div style="font-size:10px;color:var(--text-muted)">(${nota})</div>`;
    eqCont.appendChild(div);
  });
}

// ── Dibujar Gráfico de Dona en Costos ──────────────────────
function drawDonaCostos(subA, subB, subC) {
  const canvas = $('chart-dona-costos');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  const total = subA + subB + subC;
  if (total === 0) return;

  const data = [
    { val: subA, color: '#1E7145' },
    { val: subB, color: '#2B5EA7' },
    { val: subC, color: '#C55A11' }
  ];

  ctx.clearRect(0, 0, canvas.width, canvas.height);
  let startAngle = 0;
  const cx = canvas.width / 2;
  const cy = canvas.height / 2;
  const radius = Math.min(cx, cy) - 10;

  data.forEach(slice => {
    const sliceAngle = (slice.val / total) * 2 * Math.PI;
    ctx.beginPath();
    ctx.arc(cx, cy, radius, startAngle, startAngle + sliceAngle);
    ctx.lineTo(cx, cy);
    ctx.fillStyle = slice.color;
    ctx.fill();
    startAngle += sliceAngle;
  });

  // Círculo central blanco para efecto Dona
  ctx.beginPath();
  ctx.arc(cx, cy, radius * 0.55, 0, 2 * Math.PI);
  ctx.fillStyle = '#FFFFFF';
  ctx.fill();
}

// ── Comparativa ────────────────────────────────────────────
function buildCmpTable() {
  const tbody=$('cmp-body');
  tbody.innerHTML='';
  CPCE.forEach((row)=>{
    const saeLow=row.u*CFG.ups, saeMed=saeLow*COEF.riesg.Medio, saeHigh=saeLow*COEF.riesg.Crítico;
    const ratio=row.b>0?saeMed/row.b:null;
    
    const diag=!ratio?'—':ratio<1.0
      ?'🔴 Sub-remunerado (< 100% CPCE)'
      :ratio<=1.3
      ?'🟡 Piso Ético (100% - 130% CPCE)'
      :'🟢 Asesoría de Valor (> 130% CPCE)';
      
    const tr=document.createElement('tr');
    tr.innerHTML=`
      <td style="font-weight:500">${row.n}</td>
      <td style="text-align:right;color:var(--brand-accent);font-weight:600">${pesos(saeLow)}</td>
      <td style="text-align:right;color:var(--brand-accent);font-weight:600">${pesos(saeMed)}</td>
      <td style="text-align:right;color:var(--brand-accent);font-weight:600">${pesos(saeHigh)}</td>
      <td style="text-align:right;color:var(--brand-blue);font-weight:600">${row.b?pesos(row.b):'—'}</td>
      <td style="text-align:right;color:var(--brand-blue);font-weight:600">${row.m?pesos(row.m):'—'}</td>
      <td style="font-size:11px;font-weight:600">${diag}</td>`;
    tbody.appendChild(tr);
  });
}

// ── Admin ──────────────────────────────────────────────────
function tryLogin(){
  if($('pwd-input').value==='CPCE2026ZE'){
    $('admin-login').classList.add('hidden');
    $('admin-panel').classList.remove('hidden');
    $('a-ups').value=CFG.ups;
    $('a-m1').value=CFG.fines.m1; $('a-m2').value=CFG.fines.m2;
    $('a-m3').value=CFG.fines.m3; $('a-m6').value=CFG.fines.m6; $('a-m4').value=CFG.fines.m4;
    $('a-m5').value=CFG.fines.m5;
  } else {
    $('pwd-err').classList.remove('hidden');
  }
}

function adminSave(){
  CFG.ups=parseFloat($('a-ups').value)||40000;
  CFG.fines.m1=parseFloat($('a-m1').value)||220000;
  CFG.fines.m2=parseFloat($('a-m2').value)||440000;
  CFG.fines.m3=parseFloat($('a-m3').value)||5000000;
  CFG.fines.m6=parseFloat($('a-m6').value)||10000000;
  CFG.fines.m4=parseFloat($('a-m4').value)||150000;
  CFG.fines.m5=parseFloat($('a-m5').value)||500000;
  $('hdr-ups').textContent=pesos(CFG.ups);
  Object.keys(CFG.fines).forEach(k=>{ const el=$(`base-${k}`); if(el) el.textContent=pesos(CFG.fines[k])+' c/u'; });
  buildCmpTable();
  try { localStorage.setItem('sae_cfg', JSON.stringify(CFG)); } catch(e){}
  const ok=$('save-ok'); ok.classList.remove('hidden'); setTimeout(()=>ok.classList.add('hidden'),2500);
}

function adminSaveAndReturn(){
  adminSave();
  setTimeout(()=>{
    document.querySelectorAll('.tab').forEach(el=>el.classList.remove('active'));
    document.querySelectorAll('[id^="tab-"]').forEach(el=>el.classList.add('hidden'));
    document.getElementById('tab-sim').classList.remove('hidden');
    document.querySelector('.tab:first-child').classList.add('active');
    adminLogout();
  }, 600);
}

function adminLogout(){
  $('admin-panel').classList.add('hidden');
  $('admin-login').classList.remove('hidden');
  $('pwd-input').value='';
}

// ── Load stored config ────────────────────────────────────
function loadConfig(){
  try {
    const s=localStorage.getItem('sae_cfg');
    if(s){ const c=JSON.parse(s);
      CFG.ups=c.ups||40000;
      CFG.fines=Object.assign({m1:220000,m2:440000,m3:5000000,m6:10000000,m4:150000,m5:500000}, c.fines||{});
      $('hdr-ups').textContent=pesos(CFG.ups);
    }
  } catch(e){}
}

// ── Init ──────────────────────────────────────────────────
buildSvcRows();
buildBtnGroup('grp-vol','vol',()=>selVol,v=>{selVol=v});
buildBtnGroup('grp-comp','comp',()=>selComp,v=>{selComp=v});
buildBtnGroup('grp-riesg','riesg',()=>selRiesg,v=>{selRiesg=v});
buildBtnGroup('grp-urg','urg',()=>selUrg,v=>{selUrg=v});
buildMultaRows();
buildCartera();
buildCmpTable();
updateCoefLabels();
calcCostos();
loadConfig();
</script>
</body>
</html>
