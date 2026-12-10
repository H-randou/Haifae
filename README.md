
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ClientFlow - Assistant de tri</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:30px 18px;background:#f4f6fb;color:#20283a;font-family:Arial,sans-serif}
.container{max-width:1150px;margin:auto}
header{margin-bottom:25px}
h1{font-size:30px}
header p{color:#68738a;line-height:1.6}
.card{background:white;border-radius:12px;padding:24px;margin-bottom:22px;box-shadow:0 3px 15px #00000008}
h2{font-size:20px;margin-top:0}
textarea{width:100%;min-height:250px;padding:14px;border:1px solid #dce2ed;border-radius:8px;font:13px monospace;line-height:1.6}
button{background:#3157d5;color:white;border:0;border-radius:8px;padding:13px 20px;font-weight:bold;cursor:pointer;margin-top:14px}
button:hover{background:#2444ad}
#message{margin-top:12px;font-size:14px}
.stats{display:flex;flex-wrap:wrap;gap:12px;margin:20px 0}
.stat{flex:1;min-width:130px;padding:15px;border:1px solid #e2e7f0;border-radius:9px}
.stat strong{display:block;font-size:25px;margin-top:8px}
.stat span{font-size:13px;color:#68738a}
.table-wrapper{overflow-x:auto}
table{width:100%;min-width:800px;border-collapse:collapse;font-size:13px}
th,td{padding:12px;border-bottom:1px solid #e2e7f0;text-align:left;vertical-align:top}
th{background:#f4f6fb}
.priority{padding:5px 9px;border-radius:20px;font-weight:bold}
.high{background:#ffe4e4;color:#bb2525}
.medium{background:#fff1d2;color:#946000}
.low{background:#dff5e8;color:#167443}
.hidden{display:none}
footer{text-align:center;padding:25px;color:#68738a;font-size:13px}
a{color:#3157d5}
@media(max-width:600px){body{padding:18px 10px}.card{padding:17px}h1{font-size:25px}}
</style>
</head>
<body>
<div class="container">

<header>
<h1>📊 ClientFlow</h1>
<p>Votre assistant de tri des demandes clients. Importez vos données CSV pour identifier les catégories, évaluer les priorités et obtenir des recommandations de traitement.</p>
</header>

<section class="card">
<h2>1. Importer les demandes clients</h2>
<p>Colonnes obligatoires : <strong>id, date, client, sujet, message</strong>.</p>

<textarea id="csvInput" spellcheck="false">id,date,client,sujet,message
001,2026-12-01,Entreprise Alpha,Facture,Nous avons une erreur sur notre dernière facture.
002,2026-12-02,Entreprise Beta,Panne,Notre application est complètement bloquée.
003,2026-12-03,Entreprise Gamma,Information,Je souhaiterais connaître vos tarifs.
004,2026-12-04,Entreprise Delta,Remboursement,Je souhaite obtenir un remboursement rapidement.
005,2026-12-05,Entreprise Epsilon,Connexion,Impossible de me connecter à mon compte.
006,2026-12-06,Entreprise Zeta,Commande,Où en est la livraison de ma commande ?
007,2026-12-07,Entreprise Eta,Réclamation,Je suis très mécontent de votre service.
008,2026-12-08,Entreprise Theta,Demande,Je souhaite obtenir davantage d'informations sur vos services.</textarea>

<button id="analyzeBtn" type="button">🔍 Analyser les demandes</button>
<div id="message" role="status" aria-live="polite"></div>
</section>

<section id="results" class="card hidden">
<h2>2. Résultats de l'analyse</h2>

<div class="stats">
<div class="stat"><span>Demandes analysées</span><strong id="total">0</strong></div>
<div class="stat"><span>Priorité élevée</span><strong id="urgent">0</strong></div>
<div class="stat"><span>Priorité moyenne</span><strong id="mediumCount">0</strong></div>
<div class="stat"><span>Priorité faible</span><strong id="lowCount">0</strong></div>
</div>

<div class="table-wrapper">
<table>
<thead>
<tr>
<th>ID</th><th>Client</th><th>Sujet</th><th>Catégorie</th><th>Priorité</th><th>Recommandation</th>
</tr>
</thead>
<tbody id="resultBody"></tbody>
</table>
</div>
</section>

<section class="card">
<h2>📋 Mission de l'agent</h2>
<p><strong>Nom :</strong> ClientFlow</p>
<p><strong>Mission :</strong> automatiser le pré-tri des demandes clients.</p>
<p><strong>Objectifs :</strong></p>
<ul>
<li>Lire les données au format CSV.</li>
<li>Identifier les catégories de demandes.</li>
<li>Attribuer un niveau de priorité.</li>
<li>Proposer une action adaptée.</li>
<li>Présenter les résultats dans un tableau.</li>
</ul>
<p><strong>Technologies :</strong> HTML, CSS et JavaScript natif.</p>
<p><strong>Limites :</strong> l'analyse repose sur des mots-clés et des règles prédéfinies. L'outil ne contacte pas les clients et ne prend aucune décision commerciale.</p>
</section>

<footer>
ClientFlow – Projet d'agent de tri automatisé<br>
<a href="README.md">Consulter la fiche de poste (README)</a>
</footer>

</div>

<script>
function parseCSV(text) {
  const rows = [];
  let row = [], value = "", quoted = false;

  for (let i = 0; i < text.length; i++) {
    const c = text[i];

    if (c === '"') {
      if (quoted && text[i + 1] === '"') {
        value += '"';
        i++;
      } else {
        quoted = !quoted;
      }
    } else if (c === ',' && !quoted) {
      row.push(value.trim());
      value = "";
    } else if ((c === '\n' || c === '\r') && !quoted) {
      if (c === '\r' && text[i + 1] === '\n') i++;
      row.push(value.trim());
      if (row.some(v => v !== "")) rows.push(row);
      row = [];
      value = "";
    } else {
      value += c;
    }
  }

  if (quoted) throw new Error("Un champ CSV contient des guillemets non fermés.");

  row.push(value.trim());
  if (row.some(v => v !== "")) rows.push(row);

  return rows;
}

function analyser(sujet, message) {
  const t = (sujet + " " + message).toLowerCase();

  if (/panne|bloqué|bloquee|bug|erreur technique|indisponible|impossible de me connecter/.test(t)) {
    return ["Incident technique", "Élevée", "Transférer immédiatement au support technique."];
  }

  if (/réclamation|reclamation|mécontent|mecontent|insatisfait/.test(t)) {
    return ["Réclamation", "Élevée", "Contacter le client et traiter la réclamation."];
  }

  if (/remboursement|fraude|urgent|urgence|perte de données/.test(t)) {
    return ["Demande sensible", "Élevée", "Faire examiner le dossier en priorité."];
  }

  if (/facture|paiement|commande|livraison|retard|connexion/.test(t)) {
    return ["Suivi client", "Moyenne", "Vérifier le dossier et répondre au client."];
  }

  if (/tarif|prix|information|renseignement|service/.test(t)) {
    return ["Information commerciale", "Faible", "Transmettre les informations demandées."];
  }

  return ["Demande générale", "Faible", "Examiner la demande et préparer une réponse."];
}

function analyserDemandes() {
  const message = document.getElementById("message");
  const results = document.getElementById("results");
  const body = document.getElementById("resultBody");

  try {
    const rows = parseCSV(document.getElementById("csvInput").value);

    if (rows.length < 2) throw new Error("Ajoutez au moins une demande client.");

    const headers = rows[0].map(h => h.replace(/^\uFEFF/, "").toLowerCase());
    const required = ["id", "date", "client", "sujet", "message"];

    for (const column of required) {
      if (!headers.includes(column)) {
        throw new Error("Colonne obligatoire manquante : " + column);
      }
    }

    const indexes = Object.fromEntries(required.map(c => [c, headers.indexOf(c)]));

    const data = rows.slice(1).map((r, i) => {
      if (r.length !== headers.length) {
        throw new Error("Nombre de colonnes incorrect à la ligne " + (i + 2) + ".");
      }

      const item = {};
      required.forEach(c => item[c] = (r[indexes[c]] || "").trim());

      if (required.some(c => !item[c])) {
        throw new Error("Champ vide à la ligne " + (i + 2) + ".");
      }

      return item;
    });

    if (!data.length) throw new Error("Aucune demande exploitable.");

    let counts = {Élevée: 0, Moyenne: 0, Faible: 0};
    body.replaceChildren();

    data.forEach(item => {
      const [category, priority, action] = analyser(item.sujet, item.message);
      counts[priority]++;

      const tr = document.createElement("tr");

      const values = [
        item.id,
        item.client,
        item.sujet,
        category,
        priority,
        action
      ];

      values.forEach((value, index) => {
        const td = document.createElement("td");

        if (index === 4) {
          const badge = document.createElement("span");
          badge.className = "priority " +
            (priority === "Élevée" ? "high" :
             priority === "Moyenne" ? "medium" : "low");
          badge.textContent = value;
          td.appendChild(badge);
        } else {
          td.textContent = value;
        }

        tr.appendChild(td);
      });

      body.appendChild(tr);
    });

    document.getElementById("total").textContent = data.length;
    document.getElementById("urgent").textContent = counts.Élevée;
    document.getElementById("mediumCount").textContent = counts.Moyenne;
    document.getElementById("lowCount").textContent = counts.Faible;

    results.classList.remove("hidden");
    message.textContent = "✓ Analyse terminée : " + data.length + " demandes traitées.";
    message.style.color = "#167443";

  } catch (error) {
    results.classList.add("hidden");
    message.textContent = "Erreur : " + error.message;
    message.style.color = "#bb2525";
  }
}

document.getElementById("analyzeBtn")
  .addEventListener("click", analyserDemandes);
</script>
</body>
</html>
