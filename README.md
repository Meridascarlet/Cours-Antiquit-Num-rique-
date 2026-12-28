[térénouthis-carte-interactive-des-catégories.html](https://github.com/user-attachments/files/36921608/terenouthis-carte-interactive-des-categories.html)
# Cours-Antiquit-Num-rique- 
<p1>Date : 18/12/2026 </p1>
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Térénouthis : carte interactive des catégories</title>
<style>
  :root {
    --bg: #faf7f2;
    --ink: #4b4b4b;
    --muted: #7c7c7c;
    --pastel-1: #ffe7d1;
    --pastel-2: #e3f2fd;
    --pastel-3: #f3e5f5;
    --pastel-4: #e8f5e9;
    --pastel-5: #fff8e1;
    --pastel-6: #fce4ec;
    --shadow: 0 10px 20px rgba(0,0,0,0.06);
    --radius: 18px;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: Inter, system-ui, sans-serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.6;
  }
  header {
    padding: 28px 20px 10px;
    text-align: center;
  }
  header h1 {
    font-size: 28px;
    margin: 0 0 8px;
  }
  header p {
    max-width: 760px;
    margin: 0 auto;
    color: var(--muted);
    font-size: 15px;
  }
  main {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px 60px;
  }
  .note {
    background: #fffdf7;
    border: 1px solid #f0e6d2;
    border-radius: var(--radius);
    padding: 14px 18px;
    margin: 18px 0 26px;
    font-size: 14px;
    color: #6b5b3e;
    box-shadow: var(--shadow);
  }
  .schema {
    background: #ffffff;
    border-radius: var(--radius);
    padding: 18px;
    box-shadow: var(--shadow);
    margin-bottom: 30px;
    overflow-x: auto;
  }
  .schema svg { width: 100%; height: auto; }
  .tabs {
    display: flex;
    gap: 10px;
    justify-content: center;
    margin-bottom: 18px;
    flex-wrap: wrap;
  }
  .tab {
    border: none;
    background: #fff;
    padding: 10px 18px;
    border-radius: 999px;
    font-size: 15px;
    cursor: pointer;
    box-shadow: var(--shadow);
    transition: transform .2s ease, background .2s ease;
  }
  .tab.active { background: #efe7ff; transform: translateY(-2px); }
  .page-wrap { perspective: 1200px; }
  .page {
    transform-origin: left center;
    transition: transform .5s ease, opacity .5s ease;
  }
  .page.turning { transform: rotateY(-8deg); opacity: .2; }
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 18px;
  }
  .card {
    position: relative;
    border-radius: var(--radius);
    padding: 18px 18px 20px;
    box-shadow: var(--shadow);
    cursor: pointer;
    transition: transform .25s ease, box-shadow .25s ease;
    transform: rotate(var(--tilt, -0.6deg));
  }
  .card:nth-child(2n) { --tilt: 0.8deg; }
  .card:nth-child(3n) { --tilt: -1.1deg; }
  .card:hover { transform: rotate(0deg) translateY(-4px) scale(1.02); box-shadow: 0 16px 30px rgba(0,0,0,0.08); }
  .card.open { transform: scale(1.05) rotate(0deg); box-shadow: 0 20px 40px rgba(0,0,0,0.10); z-index: 5; }
  .card h3 { margin: 0 0 6px; font-size: 18px; }
  .card .count { font-weight: 600; color: #6b5b3e; font-size: 14px; }
  .card p { margin: 10px 0 0; font-size: 14px; color: #6c6c6c; }
  .tooltip {
    position: absolute;
    left: 50%;
    top: 105%;
    transform: translateX(-50%) translateY(6px);
    width: min(520px, 90vw);
    max-height: 320px;
    overflow-y: auto;
    background: #fff;
    border-radius: 16px;
    padding: 14px 16px;
    box-shadow: 0 14px 30px rgba(0,0,0,0.12);
    opacity: 0;
    pointer-events: none;
    transition: opacity .18s ease, transform .18s ease;
    z-index: 20;
  }
  .card:hover .tooltip, .card.open .tooltip { opacity: 1; transform: translateX(-50%) translateY(0); }
  .tooltip ul { margin: 0; padding-left: 18px; font-size: 14px; }
  .tooltip li { margin: 4px 0; }
  .footer { text-align: center; margin-top: 40px; color: var(--muted); font-size: 13px; }
  .badge {
    display: inline-block;
    background: #f3f0ff;
    color: #6f5bd0;
    border-radius: 999px;
    padding: 4px 12px;
    font-size: 12px;
    margin-bottom: 12px;
  }
</style>
</head>
<body>
<header>
  <div class="badge">Cartographie interactive</div>
  <h1>Térénouthis : catégories du corpus</h1>
  <p>Survole une catégorie pour afficher la liste complète des documents. Cliquez pour agrandir la fiche.</p>
</header>

<main>
  <div class="note">
    Repérage textuel sur 146 sections du fichier de corpus. Les catégories ne sont pas exclusives et le classement reste à consolider manuellement.
  </div>

  <section class="schema">
    <svg viewBox="0 0 960 260" role="img" aria-label="Schéma de méthode">
      <rect x="30" y="105" width="180" height="60" rx="16" fill="#f5f5f5" stroke="#cfcfcf"/>
      <text x="120" y="132" text-anchor="middle" font-size="16" fill="#333">Corpus</text>
      <text x="120" y="154" text-anchor="middle" font-size="13" fill="#666">146 sections</text>

      <rect x="280" y="40" width="200" height="60" rx="16" fill="#ffe7d1" stroke="#f0b07a"/>
      <text x="380" y="67" text-anchor="middle" font-size="15" fill="#a05a2c">Représentations</text>
      <text x="380" y="89" text-anchor="middle" font-size="13" fill="#a05a2c">postures, scènes</text>

      <rect x="280" y="170" width="200" height="60" rx="16" fill="#e3f2fd" stroke="#8ab6d6"/>
      <text x="380" y="197" text-anchor="middle" font-size="15" fill="#2a6f97">Inscriptions</text>
      <text x="380" y="219" text-anchor="middle" font-size="13" fill="#2a6f97">âge, date, filiation</text>

      <rect x="560" y="105" width="180" height="60" rx="16" fill="#f3e5f5" stroke="#c39bd3"/>
      <text x="650" y="132" text-anchor="middle" font-size="15" fill="#6b3fa0">Croisement</text>
      <text x="650" y="154" text-anchor="middle" font-size="13" fill="#6b3fa0">deux critères</text>

      <rect x="790" y="105" width="140" height="60" rx="16" fill="#e8f5e9" stroke="#a5d6a7"/>
      <text x="860" y="132" text-anchor="middle" font-size="15" fill="#2f7d4f">Lecture</text>
      <text x="860" y="154" text-anchor="middle" font-size="13" fill="#2f7d4f">iconographie</text>

      <g stroke="#bbb" stroke-width="2" fill="none">
        <path d="M210 135 L278 75"/>
        <path d="M210 135 L278 195"/>
        <path d="M480 75 L558 120"/>
        <path d="M480 195 L558 150"/>
        <path d="M740 135 L788 135"/>
      </g>
    </svg>
  </section>

  <div class="tabs">
    <button class="tab active" data-tab="representations">Représentations</button>
    <button class="tab" data-tab="inscriptions">Inscriptions</button>
  </div>

  <div class="page-wrap">
    <div class="page" id="page">
      <div class="cards" id="cards"></div>
    </div>
  </div>
</main>

<footer class="footer">
  Repérage textuel non définitif. Les catégories se chevauchent.
</footer>

<script id="categories-data" type="application/json">
{"orant":[{"num":"001","title":" Doc 1 - Stèle d'Arès","inv":"21057"},{"num":"003","title":" Doc 2 - Stèle d'Hôriôn","inv":"21007"},{"num":"004","title":" Doc 2.1 - Stèle d'Hérous","inv":"21058"},{"num":"005","title":" Doc 2.2 - Stèle d'Hérakléa","inv":"21024"},{"num":"006","title":" Doc 2.3 - Stèle d'Eischireni","inv":"21072"},{"num":"007","title":" Doc 2.4 - Stèle de Thaathrès","inv":"21026"},{"num":"008","title":" Doc 2.5 - Stèle de Thamounis","inv":"21037"},{"num":"011","title":" Doc 2.8 - Stèle de Taoubastet","inv":"Inconnu – N° TS : 1110"},{"num":"012","title":" Doc 2.9 - Stèle de Didymè","inv":"Inconnu – N° TS : 145"},{"num":"014","title":" Doc 2.11 - Stèle de Leontaros, Didymos et Leontarous","inv":"Inconnu – N° TS : 1167"},{"num":"015","title":" Doc 2.12 - Stèle de Thermouti(s), Chirapis, Perzétous et Nemanous","inv":"Inconnu – N° TS : 25"},{"num":"016","title":" Doc 2.13 - Stèle de Nemesas","inv":"Inconnu – N° JE : 65496"},{"num":"023","title":" Doc 2.20 - Stèle de Thaubarous","inv":"Inconnu – N° TS : 2073"},{"num":"025","title":" Doc 3 - Stèle d'Harbaitès","inv":"21008"},{"num":"026","title":" Doc 3.1 - Stèle de Thermoutharin","inv":"21060"},{"num":"027","title":" Doc 3.2 - Stèle d'Achillis","inv":"21064"},{"num":"031","title":" Doc 4 - Stèle d'Hérakl(lea)","inv":"21065"},{"num":"032","title":" Doc 4.1 - Stèle d'Achillis","inv":"Inconnu – N° TS : 1111"},{"num":"035","title":" Doc 5 - Stèle d'Hérakleidès","inv":"21046"},{"num":"041","title":" Doc 5.6 - Stèle d'Isarous","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/3"},{"num":"042","title":" Doc 5.7 - Stèle d'Héraclé(i)dés","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/7"},{"num":"043","title":"Doc 6 - Stèle d'Agathos Daimôn","inv":"21044"},{"num":"047","title":" Doc 6.4 - Stèle de Arès, Athas et Tikonnas","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/16"},{"num":"048","title":" Doc 7 - Stèle d'Asklas","inv":"21061"},{"num":"049","title":" Doc 7.1 - Stèle d'Artémis, Isidôra et Karpimè","inv":"21180"},{"num":"052","title":"Doc 10 - Stèle d'Aphrôditè","inv":"N° d'inventaire : 21067"},{"num":"053","title":" Doc 10.1 - Stèle d'Hêrak(l)eia","inv":"21071"},{"num":"054","title":"Doc 10.2 - Stèle de Prôtarchos","inv":"21051"},{"num":"055","title":"Doc 10.3 - Stèle d'Alinè, Artemitari(on), [..]e[..] et Bè[..]","inv":"N° d'inventaire : Inconnu – N° TS : 24"},{"num":"056","title":"Doc 10.4 - Stèle de Petearempis","inv":"1481"},{"num":"058","title":" Doc 10.6 - Stèle de Thermoutis et d'A(s)klas","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/8"},{"num":"059","title":" Doc 10.7 - Stèle de Nemaisas, Apollônarin, Hèphaïstas et Nemesammôn","inv":"21182"},{"num":"060","title":" Doc 10.8 - Stèle de Kronou et Hèrmionè","inv":"Inconnu – N° M : 149"},{"num":"061","title":" Doc 11 - Stèle de Koprès","inv":"21047"},{"num":"063","title":" Doc 11.2 - Stèle de [- - -] et Isarous","inv":"39.2007"},{"num":"065","title":" Doc 13 - Stèle d'Hérakleides","inv":"21050"},{"num":"066","title":" Doc 13.1 - Stèle d'Athénarous","inv":"21074"},{"num":"067","title":" Doc 14 - Stèle de Sarapous","inv":"21069"},{"num":"068","title":"Doc 15 - Stèle de Lukariôn","inv":"21053"},{"num":"069","title":" Doc 15.1 - Stèle de Peebôs","inv":"Inconnu – N° TS : 1124"},{"num":"070","title":" Doc 15.2 - Stèle d'Harpocratiôn","inv":"N° d'inventaire : Inconnu – N° TS : 1441"},{"num":"071","title":" Doc 16 - Stèle d'Isidôra","inv":"21068"},{"num":"075","title":" Doc 20 - Stèle d'Isarou(s)","inv":"Inconnu – N° TN : 18"},{"num":"076","title":" Doc 21 - Stèle d'Héras","inv":"Inconnu – N° TS : 64"},{"num":"077","title":" Doc 21.1 - Stèle d'Hôros","inv":"Inconnu – N° TS : 1327"},{"num":"078","title":" Doc 21.2 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1315"},{"num":"079","title":" Doc 21.3 - Stèle de Phathermout[i]s","inv":"Inconnu – N° TS : 838"},{"num":"080","title":" Doc 21.4 - Stèle d'Héraclas et Thaïsa","inv":"Inconnu – N° TS : 1259"},{"num":"081","title":" Doc 21.5 - Stèle de Thaneutis","inv":"Inconnu – N° TS : 30"},{"num":"082","title":"Doc 21.6 - Stèle de Megôr, Artemis, Thaneus et [. . .]bois","inv":"N° d'inventaire : Inconnu – N° JE : 65489"},{"num":"083","title":" Doc 21.7 - Stèle d'Isarous","inv":"Inconnu – N° TS : 1480"},{"num":"085","title":" Doc 21.9 - Stèle de Dioskorous, Hérakleia, Eudaimonis, Théôna et Posis","inv":"Inconnu – N° F : 1955/11.2"},{"num":"086","title":" Doc 22 - Stèle de Sakas","inv":"Inconnu – N° TS : 39"},{"num":"087","title":"Doc 22.1 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1158"},{"num":"089","title":" Doc 22.3 - Stèle d'Epiktètos et Héliodôra","inv":"Inconnu – N° TS : 1173"},{"num":"090","title":" Doc 22.4 - Stèle de Ischyriaena","inv":"Inconnu – N° JE : 87536"},{"num":"091","title":" Doc 23 - Stèle de Nemesas, Horiôn et Didymè","inv":"Inconnu – N° JE : 65490"},{"num":"093","title":" Doc 23.2 - Stèle de Sarapiôn et Betiri","inv":"1302"},{"num":"095","title":" Doc 23.4 - Stèle d'Ammôn, Thermoutas, Hérakleidès et Thaïsas","inv":"545"},{"num":"096","title":" Doc 23.5 - Stèle d'Hérakléia, Hermias, Hérakloun et Apollônarin","inv":"1925-225"},{"num":"097","title":" Doc 23.6 - Stèle d’ Isarin, Kallinikos et Taoi","inv":"Inconnu – N° TS :"},{"num":"101","title":" Doc 27 - Stèle de Didymos","inv":"Inconnu – N° TS : 1340"},{"num":"102","title":" Doc 27.1 - Stèle d'Harpokrammôn","inv":"Inconnu – N° TS : 1150"},{"num":"109","title":" Doc 27.8 - Stèle d'Héraklès, Thaubastis, Hérôn et Potamités","inv":"Inconnu – N° **ÄS : 5987 (??? Bingen p. 11)**"},{"num":"110","title":" Doc 27.9 - Stèle d'Atiliôn, Plousia et Chairèmôn","inv":"Inconnu – N° E : 11763"},{"num":"111","title":"Doc 28 - Stèle de Didymè","inv":"Inconnu – N° TS : 1254"},{"num":"112","title":"Doc 29 - Stèle de Ch[. .]ouous","inv":"1058"},{"num":"115","title":" Doc 32 - Stèle d'Hierakammôn et Nemaisous","inv":"1051"},{"num":"120","title":" Doc 36.1 - Stèle de Dioskoros et Héraklea","inv":"Inconnu"},{"num":"121","title":"Doc 37 - Stèle de Thaèsis et d’Asklas","inv":"21242"},{"num":"122","title":" Doc 38 - Stèle d'Eudaimôn","inv":"Inconnu – N° JE : 87534"},{"num":"123","title":" Doc 39 - Stèle d'Agathâs et Apollôn","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/2"},{"num":"124","title":" Doc 39.1 - Stèle de Didumè, Thedôra, Athas et Dionusarin","inv":"26.3"},{"num":"125","title":" Doc 39.2 - Stèle de [- - -], Trugè et [- - -]","inv":"N° d'inventaire : Inconnu – N° E : 21125 (MG 3626)"},{"num":"126","title":" Doc 40 - Stèle d'Harchibioapis","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/6"},{"num":"127","title":" Stèle anépigraphe 1","inv":"Inconnu – N° TB : 1137"},{"num":"128","title":" Stèle anépigraphe 2","inv":"Inconnu – N° TS : 1491"},{"num":"130","title":" Stèle anépigraphe 4","inv":"Inconnu – N° TS : 1342"},{"num":"132","title":" Stèle anépigraphe 6","inv":"21165"},{"num":"134","title":" Stèle anépigraphe 8","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/1"},{"num":"136","title":" Stèle anépigraphe 10","inv":"Inconnu – N° TS : 1171"},{"num":"137","title":" Stèle anépigraphe 11","inv":"Inconnu – N° TS : 1233"},{"num":"138","title":" Stèle anépigraphe 12","inv":"Inconnu – N° TS : 1488"},{"num":"139","title":" Stèle anépigraphe 13","inv":"Inconnu – N° TS : 1062"},{"num":"140","title":" Stèle anépigraphe 14","inv":"Inconnu – N° TS : 1080"},{"num":"142","title":" Stèle anépigraphe 16","inv":"21086"},{"num":"144","title":" Annexe 2 – Stèle de Théônion (aussi appelée) Thermoutis","inv":"Inconnu – N° JE : 87535"},{"num":"146","title":" Annexe 4 – Stèle de Tapsoïs","inv":"Inconnu – N° TS : 1174"}],"banquet":[{"num":"013","title":" Doc 2.10 - Stèle de Dionysarin","inv":"Inconnu – N° TS : 1204"},{"num":"014","title":" Doc 2.11 - Stèle de Leontaros, Didymos et Leontarous","inv":"Inconnu – N° TS : 1167"},{"num":"044","title":" Doc 6.1 - Stèle de Ser[a]illis","inv":"Inconnu – N° TS : 1076"},{"num":"047","title":" Doc 6.4 - Stèle de Arès, Athas et Tikonnas","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/16"},{"num":"049","title":" Doc 7.1 - Stèle d'Artémis, Isidôra et Karpimè","inv":"21180"},{"num":"050","title":" Doc 8 - Stèle de Thaèsis","inv":"21125"},{"num":"051","title":" Doc 9 - Stèle d'Athénarion","inv":"21141"},{"num":"055","title":"Doc 10.3 - Stèle d'Alinè, Artemitari(on), [..]e[..] et Bè[..]","inv":"N° d'inventaire : Inconnu – N° TS : 24"},{"num":"059","title":" Doc 10.7 - Stèle de Nemaisas, Apollônarin, Hèphaïstas et Nemesammôn","inv":"21182"},{"num":"060","title":" Doc 10.8 - Stèle de Kronou et Hèrmionè","inv":"Inconnu – N° M : 149"},{"num":"063","title":" Doc 11.2 - Stèle de [- - -] et Isarous","inv":"39.2007"},{"num":"072","title":"Doc 17 - Stèle de Marcella","inv":"Inconnu – N° TS : 1930"},{"num":"073","title":"Doc 18 - Stèle d’Isa[...]","inv":"21160"},{"num":"082","title":"Doc 21.6 - Stèle de Megôr, Artemis, Thaneus et [. . .]bois","inv":"N° d'inventaire : Inconnu – N° JE : 65489"},{"num":"085","title":" Doc 21.9 - Stèle de Dioskorous, Hérakleia, Eudaimonis, Théôna et Posis","inv":"Inconnu – N° F : 1955/11.2"},{"num":"088","title":" Doc 22.2 - Stèle de Didymé","inv":"1048"},{"num":"089","title":" Doc 22.3 - Stèle d'Epiktètos et Héliodôra","inv":"Inconnu – N° TS : 1173"},{"num":"093","title":" Doc 23.2 - Stèle de Sarapiôn et Betiri","inv":"1302"},{"num":"096","title":" Doc 23.5 - Stèle d'Hérakléia, Hermias, Hérakloun et Apollônarin","inv":"1925-225"},{"num":"097","title":" Doc 23.6 - Stèle d’ Isarin, Kallinikos et Taoi","inv":"Inconnu – N° TS :"},{"num":"100","title":" Doc 26 – Stèle de Tasons et Eirène","inv":"Inconnu – N° JE : 65498"},{"num":"105","title":" Doc 27.4 - Stèle de [---]mpsois","inv":"Inconnu – N° TS : 1389"},{"num":"109","title":" Doc 27.8 - Stèle d'Héraklès, Thaubastis, Hérôn et Potamités","inv":"Inconnu – N° **ÄS : 5987 (??? Bingen p. 11)**"},{"num":"110","title":" Doc 27.9 - Stèle d'Atiliôn, Plousia et Chairèmôn","inv":"Inconnu – N° E : 11763"},{"num":"113","title":"  Doc 30 - Stèle de Dionysarin","inv":"Inconnu – N° TS : 2032"},{"num":"121","title":"Doc 37 - Stèle de Thaèsis et d’Asklas","inv":"21242"},{"num":"123","title":" Doc 39 - Stèle d'Agathâs et Apollôn","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/2"},{"num":"124","title":" Doc 39.1 - Stèle de Didumè, Thedôra, Athas et Dionusarin","inv":"26.3"},{"num":"127","title":" Stèle anépigraphe 1","inv":"Inconnu – N° TB : 1137"},{"num":"128","title":" Stèle anépigraphe 2","inv":"Inconnu – N° TS : 1491"},{"num":"129","title":" Stèle anépigraphe 3","inv":"1079"},{"num":"130","title":" Stèle anépigraphe 4","inv":"Inconnu – N° TS : 1342"},{"num":"133","title":" Stèle anépigraphe 7","inv":"17502"},{"num":"134","title":" Stèle anépigraphe 8","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/1"},{"num":"136","title":" Stèle anépigraphe 10","inv":"Inconnu – N° TS : 1171"},{"num":"137","title":" Stèle anépigraphe 11","inv":"Inconnu – N° TS : 1233"},{"num":"138","title":" Stèle anépigraphe 12","inv":"Inconnu – N° TS : 1488"},{"num":"139","title":" Stèle anépigraphe 13","inv":"Inconnu – N° TS : 1062"},{"num":"140","title":" Stèle anépigraphe 14","inv":"Inconnu – N° TS : 1080"},{"num":"141","title":" Stèle anépigraphe 15","inv":"Inconnu"},{"num":"143","title":" Annexe 1 – anépigraphe","inv":"326 (transféré par l'Administration des antiquités)"},{"num":"144","title":" Annexe 2 – Stèle de Théônion (aussi appelée) Thermoutis","inv":"Inconnu – N° JE : 87535"},{"num":"146","title":" Annexe 4 – Stèle de Tapsoïs","inv":"Inconnu – N° TS : 1174"}],"scene":[{"num":"014","title":" Doc 2.11 - Stèle de Leontaros, Didymos et Leontarous","inv":"Inconnu – N° TS : 1167"},{"num":"015","title":" Doc 2.12 - Stèle de Thermouti(s), Chirapis, Perzétous et Nemanous","inv":"Inconnu – N° TS : 25"},{"num":"019","title":" Doc 2.16 - Stèle d'Hérôdès, Zôilas, Eudaimonis et Hérakleia","inv":"Inconnu – N° TS : 1618"},{"num":"045","title":" Doc 6.2 - Stèle d'Agathos Daimôn","inv":"Inconnu – N° TS : 1535"},{"num":"047","title":" Doc 6.4 - Stèle de Arès, Athas et Tikonnas","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/16"},{"num":"049","title":" Doc 7.1 - Stèle d'Artémis, Isidôra et Karpimè","inv":"21180"},{"num":"055","title":"Doc 10.3 - Stèle d'Alinè, Artemitari(on), [..]e[..] et Bè[..]","inv":"N° d'inventaire : Inconnu – N° TS : 24"},{"num":"058","title":" Doc 10.6 - Stèle de Thermoutis et d'A(s)klas","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/8"},{"num":"059","title":" Doc 10.7 - Stèle de Nemaisas, Apollônarin, Hèphaïstas et Nemesammôn","inv":"21182"},{"num":"067","title":" Doc 14 - Stèle de Sarapous","inv":"21069"},{"num":"080","title":" Doc 21.4 - Stèle d'Héraclas et Thaïsa","inv":"Inconnu – N° TS : 1259"},{"num":"082","title":"Doc 21.6 - Stèle de Megôr, Artemis, Thaneus et [. . .]bois","inv":"N° d'inventaire : Inconnu – N° JE : 65489"},{"num":"085","title":" Doc 21.9 - Stèle de Dioskorous, Hérakleia, Eudaimonis, Théôna et Posis","inv":"Inconnu – N° F : 1955/11.2"},{"num":"089","title":" Doc 22.3 - Stèle d'Epiktètos et Héliodôra","inv":"Inconnu – N° TS : 1173"},{"num":"091","title":" Doc 23 - Stèle de Nemesas, Horiôn et Didymè","inv":"Inconnu – N° JE : 65490"},{"num":"093","title":" Doc 23.2 - Stèle de Sarapiôn et Betiri","inv":"1302"},{"num":"095","title":" Doc 23.4 - Stèle d'Ammôn, Thermoutas, Hérakleidès et Thaïsas","inv":"545"},{"num":"096","title":" Doc 23.5 - Stèle d'Hérakléia, Hermias, Hérakloun et Apollônarin","inv":"1925-225"},{"num":"100","title":" Doc 26 – Stèle de Tasons et Eirène","inv":"Inconnu – N° JE : 65498"},{"num":"101","title":" Doc 27 - Stèle de Didymos","inv":"Inconnu – N° TS : 1340"},{"num":"109","title":" Doc 27.8 - Stèle d'Héraklès, Thaubastis, Hérôn et Potamités","inv":"Inconnu – N° **ÄS : 5987 (??? Bingen p. 11)**"},{"num":"115","title":" Doc 32 - Stèle d'Hierakammôn et Nemaisous","inv":"1051"},{"num":"116","title":"Doc 33 - Stèle d'Achillas et de Thaneus","inv":"Inconnu – N° TS : 1122"},{"num":"120","title":" Doc 36.1 - Stèle de Dioskoros et Héraklea","inv":"Inconnu"},{"num":"122","title":" Doc 38 - Stèle d'Eudaimôn","inv":"Inconnu – N° JE : 87534"},{"num":"123","title":" Doc 39 - Stèle d'Agathâs et Apollôn","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/2"},{"num":"124","title":" Doc 39.1 - Stèle de Didumè, Thedôra, Athas et Dionusarin","inv":"26.3"},{"num":"125","title":" Doc 39.2 - Stèle de [- - -], Trugè et [- - -]","inv":"N° d'inventaire : Inconnu – N° E : 21125 (MG 3626)"},{"num":"127","title":" Stèle anépigraphe 1","inv":"Inconnu – N° TB : 1137"},{"num":"128","title":" Stèle anépigraphe 2","inv":"Inconnu – N° TS : 1491"},{"num":"129","title":" Stèle anépigraphe 3","inv":"1079"},{"num":"130","title":" Stèle anépigraphe 4","inv":"Inconnu – N° TS : 1342"},{"num":"131","title":" Stèle anépigraphe 5","inv":"Inconnu – N° TS : 1065"},{"num":"135","title":" Stèle anépigraphe 9","inv":"Inconnu – N° TS : 196"},{"num":"137","title":" Stèle anépigraphe 11","inv":"Inconnu – N° TS : 1233"},{"num":"139","title":" Stèle anépigraphe 13","inv":"Inconnu – N° TS : 1062"},{"num":"140","title":" Stèle anépigraphe 14","inv":"Inconnu – N° TS : 1080"},{"num":"142","title":" Stèle anépigraphe 16","inv":"21086"},{"num":"144","title":" Annexe 2 – Stèle de Théônion (aussi appelée) Thermoutis","inv":"Inconnu – N° JE : 87535"},{"num":"145","title":" Annexe 3 – Stèle de ?","inv":"Inconnu – N° TS : 256"},{"num":"146","title":" Annexe 4 – Stèle de Tapsoïs","inv":"Inconnu – N° TS : 1174"}],"anepigraphe":[{"num":"127","title":" Stèle anépigraphe 1","inv":"Inconnu – N° TB : 1137"},{"num":"128","title":" Stèle anépigraphe 2","inv":"Inconnu – N° TS : 1491"},{"num":"129","title":" Stèle anépigraphe 3","inv":"1079"},{"num":"130","title":" Stèle anépigraphe 4","inv":"Inconnu – N° TS : 1342"},{"num":"131","title":" Stèle anépigraphe 5","inv":"Inconnu – N° TS : 1065"},{"num":"132","title":" Stèle anépigraphe 6","inv":"21165"},{"num":"133","title":" Stèle anépigraphe 7","inv":"17502"},{"num":"134","title":" Stèle anépigraphe 8","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/1"},{"num":"135","title":" Stèle anépigraphe 9","inv":"Inconnu – N° TS : 196"},{"num":"136","title":" Stèle anépigraphe 10","inv":"Inconnu – N° TS : 1171"},{"num":"137","title":" Stèle anépigraphe 11","inv":"Inconnu – N° TS : 1233"},{"num":"138","title":" Stèle anépigraphe 12","inv":"Inconnu – N° TS : 1488"},{"num":"139","title":" Stèle anépigraphe 13","inv":"Inconnu – N° TS : 1062"},{"num":"140","title":" Stèle anépigraphe 14","inv":"Inconnu – N° TS : 1080"},{"num":"141","title":" Stèle anépigraphe 15","inv":"Inconnu"},{"num":"142","title":" Stèle anépigraphe 16","inv":"21086"},{"num":"143","title":" Annexe 1 – anépigraphe","inv":"326 (transféré par l'Administration des antiquités)"}],"assis":[{"num":"016","title":" Doc 2.13 - Stèle de Nemesas","inv":"Inconnu – N° JE : 65496"},{"num":"109","title":" Doc 27.8 - Stèle d'Héraklès, Thaubastis, Hérôn et Potamités","inv":"Inconnu – N° **ÄS : 5987 (??? Bingen p. 11)**"},{"num":"110","title":" Doc 27.9 - Stèle d'Atiliôn, Plousia et Chairèmôn","inv":"Inconnu – N° E : 11763"},{"num":"121","title":"Doc 37 - Stèle de Thaèsis et d’Asklas","inv":"21242"},{"num":"124","title":" Doc 39.1 - Stèle de Didumè, Thedôra, Athas et Dionusarin","inv":"26.3"},{"num":"127","title":" Stèle anépigraphe 1","inv":"Inconnu – N° TB : 1137"},{"num":"129","title":" Stèle anépigraphe 3","inv":"1079"},{"num":"139","title":" Stèle anépigraphe 13","inv":"Inconnu – N° TS : 1062"},{"num":"141","title":" Stèle anépigraphe 15","inv":"Inconnu"},{"num":"146","title":" Annexe 4 – Stèle de Tapsoïs","inv":"Inconnu – N° TS : 1174"}],"age":[{"num":"001","title":" Doc 1 - Stèle d'Arès","inv":"21057"},{"num":"002","title":" Doc 1.1 - Stèle de Thaneutin et Bysarès","inv":"Inconnu – N° TS : 1691"},{"num":"003","title":" Doc 2 - Stèle d'Hôriôn","inv":"21007"},{"num":"004","title":" Doc 2.1 - Stèle d'Hérous","inv":"21058"},{"num":"005","title":" Doc 2.2 - Stèle d'Hérakléa","inv":"21024"},{"num":"006","title":" Doc 2.3 - Stèle d'Eischireni","inv":"21072"},{"num":"007","title":" Doc 2.4 - Stèle de Thaathrès","inv":"21026"},{"num":"008","title":" Doc 2.5 - Stèle de Thamounis","inv":"21037"},{"num":"009","title":" Doc 2.6 - Stèle d'Hèraklea, Thauris, [- - -] et [- - -]ès","inv":"N° d'inventaire : 21181"},{"num":"010","title":" Doc 2.7 - Stèle d'Hôriôn","inv":"Inconnu – N° TS : 1199"},{"num":"011","title":" Doc 2.8 - Stèle de Taoubastet","inv":"Inconnu – N° TS : 1110"},{"num":"012","title":" Doc 2.9 - Stèle de Didymè","inv":"Inconnu – N° TS : 145"},{"num":"013","title":" Doc 2.10 - Stèle de Dionysarin","inv":"Inconnu – N° TS : 1204"},{"num":"014","title":" Doc 2.11 - Stèle de Leontaros, Didymos et Leontarous","inv":"Inconnu – N° TS : 1167"},{"num":"015","title":" Doc 2.12 - Stèle de Thermouti(s), Chirapis, Perzétous et Nemanous","inv":"Inconnu – N° TS : 25"},{"num":"016","title":" Doc 2.13 - Stèle de Nemesas","inv":"Inconnu – N° JE : 65496"},{"num":"017","title":" Doc 2.14 - Stèle de Thaneutin","inv":"Inconnu – N° TS : 2006"},{"num":"018","title":" Doc 2.15 - Stèle d'Hérakléia, d'Isarous et d'Héraklammôn","inv":"Inconnu – N° TS : 1919"},{"num":"019","title":" Doc 2.16 - Stèle d'Hérôdès, Zôilas, Eudaimonis et Hérakleia","inv":"Inconnu – N° TS : 1618"},{"num":"020","title":" Doc 2.17 - Stèle de Thermous et d'Artemis","inv":"Inconnu – N° TS : 1909"},{"num":"021","title":" Doc 2.18 - Stèle de Thenpeteamou","inv":"Inconnu – N° TS : 1789"},{"num":"022","title":" Doc 2.19 - Stèle de The(r)mouthis","inv":"Inconnu – N° TS : 1641"},{"num":"023","title":" Doc 2.20 - Stèle de Thaubarous","inv":"Inconnu – N° TS : 2073"},{"num":"024","title":" Doc 2.22 - Stèle de Stoëtis","inv":"Inconnu – N° TS : 1709"},{"num":"025","title":" Doc 3 - Stèle d'Harbaitès","inv":"21008"},{"num":"026","title":" Doc 3.1 - Stèle de Thermoutharin","inv":"21060"},{"num":"027","title":" Doc 3.2 - Stèle d'Achillis","inv":"21064"},{"num":"028","title":" Doc 3.3 - Stèle d'Onnôphris","inv":"Inconnu – N° TS : 2154"},{"num":"029","title":" Doc 3.4 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1562"},{"num":"030","title":" Doc 3.5 - Stèle d'Isidôra","inv":"Inconnu – N° TS : 2128"},{"num":"032","title":" Doc 4.1 - Stèle d'Achillis","inv":"Inconnu – N° TS : 1111"},{"num":"033","title":" Doc 4.2 - Stèle de Taaraus","inv":"Inconnu – N° TS : 1963"},{"num":"034","title":" Doc 4.3 - Stèle d'Hartoisis","inv":"Inconnu – N° TS : 1658"},{"num":"035","title":" Doc 5 - Stèle d'Hérakleidès","inv":"21046"},{"num":"036","title":" Doc 5.1 - Stèle de Ptolariôn","inv":"N° d'inventaire : Inconnu – N° TS : 1550"},{"num":"037","title":" Doc 5.2 - Stèle d'Hôrôs","inv":"Inconnu – N° TS : 1656"},{"num":"038","title":" Doc 5.3 - Stèle de Thyne","inv":"Inconnu – N° TS : 1685"},{"num":"039","title":" Doc 5.4 - Stèle de Sornious","inv":"Inconnu – N° TS : 2130"},{"num":"040","title":" Doc 5.5 - Stèle de Thieteatôs","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/9"},{"num":"041","title":" Doc 5.6 - Stèle d'Isarous","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/3"},{"num":"042","title":" Doc 5.7 - Stèle d'Héraclé(i)dés","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/7"},{"num":"043","title":"Doc 6 - Stèle d'Agathos Daimôn","inv":"21044"},{"num":"044","title":" Doc 6.1 - Stèle de Ser[a]illis","inv":"Inconnu – N° TS : 1076"},{"num":"045","title":" Doc 6.2 - Stèle d'Agathos Daimôn","inv":"Inconnu – N° TS : 1535"},{"num":"046","title":" Doc 6.3 - Stèle de Petechôn","inv":"Inconnu – N° TS : 1563"},{"num":"047","title":" Doc 6.4 - Stèle de Arès, Athas et Tikonnas","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/16"},{"num":"048","title":" Doc 7 - Stèle d'Asklas","inv":"21061"},{"num":"049","title":" Doc 7.1 - Stèle d'Artémis, Isidôra et Karpimè","inv":"21180"},{"num":"050","title":" Doc 8 - Stèle de Thaèsis","inv":"21125"},{"num":"051","title":" Doc 9 - Stèle d'Athénarion","inv":"21141"},{"num":"052","title":"Doc 10 - Stèle d'Aphrôditè","inv":"N° d'inventaire : 21067"},{"num":"053","title":" Doc 10.1 - Stèle d'Hêrak(l)eia","inv":"21071"},{"num":"055","title":"Doc 10.3 - Stèle d'Alinè, Artemitari(on), [..]e[..] et Bè[..]","inv":"N° d'inventaire : Inconnu – N° TS : 24"},{"num":"056","title":"Doc 10.4 - Stèle de Petearempis","inv":"1481"},{"num":"057","title":" Doc 10.5 - Stèle d'Apynchis","inv":"Inconnu – N° TS : 2149"},{"num":"058","title":" Doc 10.6 - Stèle de Thermoutis et d'A(s)klas","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/8"},{"num":"059","title":" Doc 10.7 - Stèle de Nemaisas, Apollônarin, Hèphaïstas et Nemesammôn","inv":"21182"},{"num":"060","title":" Doc 10.8 - Stèle de Kronou et Hèrmionè","inv":"Inconnu – N° M : 149"},{"num":"061","title":" Doc 11 - Stèle de Koprès","inv":"21047"},{"num":"062","title":" Doc 11.1 - Stèle d'Helenè","inv":"Inconnu – N° TS : 1655"},{"num":"063","title":" Doc 11.2 - Stèle de [- - -] et Isarous","inv":"39.2007"},{"num":"064","title":" Doc 12 - Stèle d'Apathès","inv":"Inconnu – N° TS : 35"},{"num":"065","title":" Doc 13 - Stèle d'Hérakleides","inv":"21050"},{"num":"066","title":" Doc 13.1 - Stèle d'Athénarous","inv":"21074"},{"num":"067","title":" Doc 14 - Stèle de Sarapous","inv":"21069"},{"num":"068","title":"Doc 15 - Stèle de Lukariôn","inv":"21053"},{"num":"069","title":" Doc 15.1 - Stèle de Peebôs","inv":"Inconnu – N° TS : 1124"},{"num":"070","title":" Doc 15.2 - Stèle d'Harpocratiôn","inv":"N° d'inventaire : Inconnu – N° TS : 1441"},{"num":"071","title":" Doc 16 - Stèle d'Isidôra","inv":"21068"},{"num":"072","title":"Doc 17 - Stèle de Marcella","inv":"Inconnu – N° TS : 1930"},{"num":"073","title":"Doc 18 - Stèle d’Isa[...]","inv":"21160"},{"num":"074","title":"Doc 19 - Stèle de Démariôn","inv":"N° d'inventaire : Inconnu – N° TS : 177"},{"num":"075","title":" Doc 20 - Stèle d'Isarou(s)","inv":"Inconnu – N° TN : 18"},{"num":"076","title":" Doc 21 - Stèle d'Héras","inv":"Inconnu – N° TS : 64"},{"num":"077","title":" Doc 21.1 - Stèle d'Hôros","inv":"Inconnu – N° TS : 1327"},{"num":"078","title":" Doc 21.2 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1315"},{"num":"079","title":" Doc 21.3 - Stèle de Phathermout[i]s","inv":"Inconnu – N° TS : 838"},{"num":"080","title":" Doc 21.4 - Stèle d'Héraclas et Thaïsa","inv":"Inconnu – N° TS : 1259"},{"num":"081","title":" Doc 21.5 - Stèle de Thaneutis","inv":"Inconnu – N° TS : 30"},{"num":"082","title":"Doc 21.6 - Stèle de Megôr, Artemis, Thaneus et [. . .]bois","inv":"N° d'inventaire : Inconnu – N° JE : 65489"},{"num":"083","title":" Doc 21.7 - Stèle d'Isarous","inv":"Inconnu – N° TS : 1480"},{"num":"084","title":" Doc 21.8 - Stèle de (Ti?)psoôs et de Taèsis","inv":"Inconnu – N° TS : 1915"},{"num":"085","title":" Doc 21.9 - Stèle de Dioskorous, Hérakleia, Eudaimonis, Théôna et Posis","inv":"Inconnu – N° F : 1955/11.2"},{"num":"086","title":" Doc 22 - Stèle de Sakas","inv":"Inconnu – N° TS : 39"},{"num":"087","title":"Doc 22.1 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1158"},{"num":"088","title":" Doc 22.2 - Stèle de Didymé","inv":"1048"},{"num":"089","title":" Doc 22.3 - Stèle d'Epiktètos et Héliodôra","inv":"Inconnu – N° TS : 1173"},{"num":"090","title":" Doc 22.4 - Stèle de Ischyriaena","inv":"Inconnu – N° JE : 87536"},{"num":"091","title":" Doc 23 - Stèle de Nemesas, Horiôn et Didymè","inv":"Inconnu – N° JE : 65490"},{"num":"092","title":" Doc 23.1 - Stèle de Sarapión","inv":"1044"},{"num":"093","title":" Doc 23.2 - Stèle de Sarapiôn et Betiri","inv":"1302"},{"num":"094","title":" Doc 23.3 - Stèle de Chairous, de Nilos et de Tâsis","inv":"Inconnu – N° TS : 1578"},{"num":"095","title":" Doc 23.4 - Stèle d'Ammôn, Thermoutas, Hérakleidès et Thaïsas","inv":"545"},{"num":"096","title":" Doc 23.5 - Stèle d'Hérakléia, Hermias, Hérakloun et Apollônarin","inv":"1925-225"},{"num":"097","title":" Doc 23.6 - Stèle d’ Isarin, Kallinikos et Taoi","inv":"Inconnu – N° TS :"},{"num":"098","title":"Doc 24 - Stèle d'Héraklès","inv":"Inconnu – N° JE : 66198"},{"num":"099","title":" Doc 25 - Stèle de Sôkratès","inv":"Inconnu – N° TB : 57"},{"num":"100","title":" Doc 26 – Stèle de Tasons et Eirène","inv":"Inconnu – N° JE : 65498"},{"num":"101","title":" Doc 27 - Stèle de Didymos","inv":"Inconnu – N° TS : 1340"},{"num":"102","title":" Doc 27.1 - Stèle d'Harpokrammôn","inv":"Inconnu – N° TS : 1150"},{"num":"103","title":" Doc 27.2 - Stèle d'Apollôn","inv":"Inconnu – N° TS : 1431"},{"num":"104","title":" Doc 27.3 - Stèle de Zôilos","inv":"Inconnu – N° TS : 1183"},{"num":"105","title":" Doc 27.4 - Stèle de [---]mpsois","inv":"Inconnu – N° TS : 1389"},{"num":"106","title":" Doc 27.5 - Stèle de Senpsois","inv":"Inconnu – N° TS : 1913"},{"num":"107","title":" Doc 27.6 - Stèle d'Athénodôros","inv":"Inconnu – N° TS : 1633"},{"num":"108","title":" Doc 27.7 - Stèle d'Heraklammôn","inv":"Inconnu – N° TS : 1608"},{"num":"109","title":" Doc 27.8 - Stèle d'Héraklès, Thaubastis, Hérôn et Potamités","inv":"Inconnu – N° **ÄS : 5987 (??? Bingen p. 11)**"},{"num":"110","title":" Doc 27.9 - Stèle d'Atiliôn, Plousia et Chairèmôn","inv":"Inconnu – N° E : 11763"},{"num":"111","title":"Doc 28 - Stèle de Didymè","inv":"Inconnu – N° TS : 1254"},{"num":"112","title":"Doc 29 - Stèle de Ch[. .]ouous","inv":"1058"},{"num":"113","title":"  Doc 30 - Stèle de Dionysarin","inv":"Inconnu – N° TS : 2032"},{"num":"114","title":"Doc 31 - Stèle de [..]ôn ou [..]ônos","inv":"Inconnu – N° TS : 1630"},{"num":"115","title":" Doc 32 - Stèle d'Hierakammôn et Nemaisous","inv":"1051"},{"num":"116","title":"Doc 33 - Stèle d'Achillas et de Thaneus","inv":"Inconnu – N° TS : 1122"},{"num":"117","title":"Doc 34 - Stèle de Nemesiôn","inv":"N° d'inventaire : Inconnu – N° TS : 1718"},{"num":"118","title":"Doc 35 - Stèle d'Aplônarin","inv":"Inconnu – N° TS : 1717"},{"num":"120","title":" Doc 36.1 - Stèle de Dioskoros et Héraklea","inv":"Inconnu"},{"num":"121","title":"Doc 37 - Stèle de Thaèsis et d’Asklas","inv":"21242"},{"num":"122","title":" Doc 38 - Stèle d'Eudaimôn","inv":"Inconnu – N° JE : 87534"},{"num":"123","title":" Doc 39 - Stèle d'Agathâs et Apollôn","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/2"},{"num":"124","title":" Doc 39.1 - Stèle de Didumè, Thedôra, Athas et Dionusarin","inv":"26.3"},{"num":"125","title":" Doc 39.2 - Stèle de [- - -], Trugè et [- - -]","inv":"N° d'inventaire : Inconnu – N° E : 21125 (MG 3626)"},{"num":"126","title":" Doc 40 - Stèle d'Harchibioapis","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/6"},{"num":"144","title":" Annexe 2 – Stèle de Théônion (aussi appelée) Thermoutis","inv":"Inconnu – N° JE : 87535"},{"num":"145","title":" Annexe 3 – Stèle de ?","inv":"Inconnu – N° TS : 256"},{"num":"146","title":" Annexe 4 – Stèle de Tapsoïs","inv":"Inconnu – N° TS : 1174"}],"date":[{"num":"001","title":" Doc 1 - Stèle d'Arès","inv":"21057"},{"num":"002","title":" Doc 1.1 - Stèle de Thaneutin et Bysarès","inv":"Inconnu – N° TS : 1691"},{"num":"014","title":" Doc 2.11 - Stèle de Leontaros, Didymos et Leontarous","inv":"Inconnu – N° TS : 1167"},{"num":"016","title":" Doc 2.13 - Stèle de Nemesas","inv":"Inconnu – N° JE : 65496"},{"num":"017","title":" Doc 2.14 - Stèle de Thaneutin","inv":"Inconnu – N° TS : 2006"},{"num":"019","title":" Doc 2.16 - Stèle d'Hérôdès, Zôilas, Eudaimonis et Hérakleia","inv":"Inconnu – N° TS : 1618"},{"num":"031","title":" Doc 4 - Stèle d'Hérakl(lea)","inv":"21065"},{"num":"032","title":" Doc 4.1 - Stèle d'Achillis","inv":"Inconnu – N° TS : 1111"},{"num":"034","title":" Doc 4.3 - Stèle d'Hartoisis","inv":"Inconnu – N° TS : 1658"},{"num":"036","title":" Doc 5.1 - Stèle de Ptolariôn","inv":"N° d'inventaire : Inconnu – N° TS : 1550"},{"num":"037","title":" Doc 5.2 - Stèle d'Hôrôs","inv":"Inconnu – N° TS : 1656"},{"num":"039","title":" Doc 5.4 - Stèle de Sornious","inv":"Inconnu – N° TS : 2130"},{"num":"040","title":" Doc 5.5 - Stèle de Thieteatôs","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/9"},{"num":"041","title":" Doc 5.6 - Stèle d'Isarous","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/3"},{"num":"042","title":" Doc 5.7 - Stèle d'Héraclé(i)dés","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/7"},{"num":"048","title":" Doc 7 - Stèle d'Asklas","inv":"21061"},{"num":"049","title":" Doc 7.1 - Stèle d'Artémis, Isidôra et Karpimè","inv":"21180"},{"num":"052","title":"Doc 10 - Stèle d'Aphrôditè","inv":"N° d'inventaire : 21067"},{"num":"053","title":" Doc 10.1 - Stèle d'Hêrak(l)eia","inv":"21071"},{"num":"055","title":"Doc 10.3 - Stèle d'Alinè, Artemitari(on), [..]e[..] et Bè[..]","inv":"N° d'inventaire : Inconnu – N° TS : 24"},{"num":"056","title":"Doc 10.4 - Stèle de Petearempis","inv":"1481"},{"num":"057","title":" Doc 10.5 - Stèle d'Apynchis","inv":"Inconnu – N° TS : 2149"},{"num":"058","title":" Doc 10.6 - Stèle de Thermoutis et d'A(s)klas","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/8"},{"num":"059","title":" Doc 10.7 - Stèle de Nemaisas, Apollônarin, Hèphaïstas et Nemesammôn","inv":"21182"},{"num":"060","title":" Doc 10.8 - Stèle de Kronou et Hèrmionè","inv":"Inconnu – N° M : 149"},{"num":"061","title":" Doc 11 - Stèle de Koprès","inv":"21047"},{"num":"062","title":" Doc 11.1 - Stèle d'Helenè","inv":"Inconnu – N° TS : 1655"},{"num":"067","title":" Doc 14 - Stèle de Sarapous","inv":"21069"},{"num":"068","title":"Doc 15 - Stèle de Lukariôn","inv":"21053"},{"num":"070","title":" Doc 15.2 - Stèle d'Harpocratiôn","inv":"N° d'inventaire : Inconnu – N° TS : 1441"},{"num":"071","title":" Doc 16 - Stèle d'Isidôra","inv":"21068"},{"num":"073","title":"Doc 18 - Stèle d’Isa[...]","inv":"21160"},{"num":"086","title":" Doc 22 - Stèle de Sakas","inv":"Inconnu – N° TS : 39"},{"num":"087","title":"Doc 22.1 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1158"},{"num":"088","title":" Doc 22.2 - Stèle de Didymé","inv":"1048"},{"num":"089","title":" Doc 22.3 - Stèle d'Epiktètos et Héliodôra","inv":"Inconnu – N° TS : 1173"},{"num":"090","title":" Doc 22.4 - Stèle de Ischyriaena","inv":"Inconnu – N° JE : 87536"},{"num":"091","title":" Doc 23 - Stèle de Nemesas, Horiôn et Didymè","inv":"Inconnu – N° JE : 65490"},{"num":"092","title":" Doc 23.1 - Stèle de Sarapión","inv":"1044"},{"num":"093","title":" Doc 23.2 - Stèle de Sarapiôn et Betiri","inv":"1302"},{"num":"094","title":" Doc 23.3 - Stèle de Chairous, de Nilos et de Tâsis","inv":"Inconnu – N° TS : 1578"},{"num":"095","title":" Doc 23.4 - Stèle d'Ammôn, Thermoutas, Hérakleidès et Thaïsas","inv":"545"},{"num":"096","title":" Doc 23.5 - Stèle d'Hérakléia, Hermias, Hérakloun et Apollônarin","inv":"1925-225"},{"num":"097","title":" Doc 23.6 - Stèle d’ Isarin, Kallinikos et Taoi","inv":"Inconnu – N° TS :"},{"num":"114","title":"Doc 31 - Stèle de [..]ôn ou [..]ônos","inv":"Inconnu – N° TS : 1630"},{"num":"115","title":" Doc 32 - Stèle d'Hierakammôn et Nemaisous","inv":"1051"},{"num":"116","title":"Doc 33 - Stèle d'Achillas et de Thaneus","inv":"Inconnu – N° TS : 1122"},{"num":"117","title":"Doc 34 - Stèle de Nemesiôn","inv":"N° d'inventaire : Inconnu – N° TS : 1718"},{"num":"119","title":" Doc 36 - Stèle d'Aristión","inv":"Inconnu – N° TS : 1667"},{"num":"120","title":" Doc 36.1 - Stèle de Dioskoros et Héraklea","inv":"Inconnu"},{"num":"121","title":"Doc 37 - Stèle de Thaèsis et d’Asklas","inv":"21242"},{"num":"122","title":" Doc 38 - Stèle d'Eudaimôn","inv":"Inconnu – N° JE : 87534"},{"num":"123","title":" Doc 39 - Stèle d'Agathâs et Apollôn","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/2"},{"num":"124","title":" Doc 39.1 - Stèle de Didumè, Thedôra, Athas et Dionusarin","inv":"26.3"},{"num":"125","title":" Doc 39.2 - Stèle de [- - -], Trugè et [- - -]","inv":"N° d'inventaire : Inconnu – N° E : 21125 (MG 3626)"},{"num":"126","title":" Doc 40 - Stèle d'Harchibioapis","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/6"},{"num":"144","title":" Annexe 2 – Stèle de Théônion (aussi appelée) Thermoutis","inv":"Inconnu – N° JE : 87535"},{"num":"145","title":" Annexe 3 – Stèle de ?","inv":"Inconnu – N° TS : 256"},{"num":"146","title":" Annexe 4 – Stèle de Tapsoïs","inv":"Inconnu – N° TS : 1174"}],"filiation":[{"num":"001","title":" Doc 1 - Stèle d'Arès","inv":"21057"},{"num":"002","title":" Doc 1.1 - Stèle de Thaneutin et Bysarès","inv":"Inconnu – N° TS : 1691"},{"num":"004","title":" Doc 2.1 - Stèle d'Hérous","inv":"21058"},{"num":"012","title":" Doc 2.9 - Stèle de Didymè","inv":"Inconnu – N° TS : 145"},{"num":"014","title":" Doc 2.11 - Stèle de Leontaros, Didymos et Leontarous","inv":"Inconnu – N° TS : 1167"},{"num":"021","title":" Doc 2.18 - Stèle de Thenpeteamou","inv":"Inconnu – N° TS : 1789"},{"num":"043","title":"Doc 6 - Stèle d'Agathos Daimôn","inv":"21044"},{"num":"044","title":" Doc 6.1 - Stèle de Ser[a]illis","inv":"Inconnu – N° TS : 1076"},{"num":"045","title":" Doc 6.2 - Stèle d'Agathos Daimôn","inv":"Inconnu – N° TS : 1535"},{"num":"046","title":" Doc 6.3 - Stèle de Petechôn","inv":"Inconnu – N° TS : 1563"},{"num":"047","title":" Doc 6.4 - Stèle de Arès, Athas et Tikonnas","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/16"},{"num":"048","title":" Doc 7 - Stèle d'Asklas","inv":"21061"},{"num":"051","title":" Doc 9 - Stèle d'Athénarion","inv":"21141"},{"num":"067","title":" Doc 14 - Stèle de Sarapous","inv":"21069"},{"num":"071","title":" Doc 16 - Stèle d'Isidôra","inv":"21068"},{"num":"074","title":"Doc 19 - Stèle de Démariôn","inv":"N° d'inventaire : Inconnu – N° TS : 177"},{"num":"091","title":" Doc 23 - Stèle de Nemesas, Horiôn et Didymè","inv":"Inconnu – N° JE : 65490"},{"num":"093","title":" Doc 23.2 - Stèle de Sarapiôn et Betiri","inv":"1302"},{"num":"100","title":" Doc 26 – Stèle de Tasons et Eirène","inv":"Inconnu – N° JE : 65498"},{"num":"109","title":" Doc 27.8 - Stèle d'Héraklès, Thaubastis, Hérôn et Potamités","inv":"Inconnu – N° **ÄS : 5987 (??? Bingen p. 11)**"},{"num":"114","title":"Doc 31 - Stèle de [..]ôn ou [..]ônos","inv":"Inconnu – N° TS : 1630"},{"num":"115","title":" Doc 32 - Stèle d'Hierakammôn et Nemaisous","inv":"1051"},{"num":"116","title":"Doc 33 - Stèle d'Achillas et de Thaneus","inv":"Inconnu – N° TS : 1122"},{"num":"118","title":"Doc 35 - Stèle d'Aplônarin","inv":"Inconnu – N° TS : 1717"},{"num":"119","title":" Doc 36 - Stèle d'Aristión","inv":"Inconnu – N° TS : 1667"},{"num":"120","title":" Doc 36.1 - Stèle de Dioskoros et Héraklea","inv":"Inconnu"},{"num":"121","title":"Doc 37 - Stèle de Thaèsis et d’Asklas","inv":"21242"},{"num":"123","title":" Doc 39 - Stèle d'Agathâs et Apollôn","inv":"Inconnu – N° JE : (registre temporaire) 18/4/46/2"},{"num":"124","title":" Doc 39.1 - Stèle de Didumè, Thedôra, Athas et Dionusarin","inv":"26.3"},{"num":"126","title":" Doc 40 - Stèle d'Harchibioapis","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/6"},{"num":"128","title":" Stèle anépigraphe 2","inv":"Inconnu – N° TS : 1491"},{"num":"141","title":" Stèle anépigraphe 15","inv":"Inconnu"},{"num":"144","title":" Annexe 2 – Stèle de Théônion (aussi appelée) Thermoutis","inv":"Inconnu – N° JE : 87535"},{"num":"146","title":" Annexe 4 – Stèle de Tapsoïs","inv":"Inconnu – N° TS : 1174"}],"formula":[{"num":"025","title":" Doc 3 - Stèle d'Harbaitès","inv":"21008"},{"num":"026","title":" Doc 3.1 - Stèle de Thermoutharin","inv":"21060"},{"num":"027","title":" Doc 3.2 - Stèle d'Achillis","inv":"21064"},{"num":"028","title":" Doc 3.3 - Stèle d'Onnôphris","inv":"Inconnu – N° TS : 2154"},{"num":"029","title":" Doc 3.4 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1562"},{"num":"032","title":" Doc 4.1 - Stèle d'Achillis","inv":"Inconnu – N° TS : 1111"},{"num":"034","title":" Doc 4.3 - Stèle d'Hartoisis","inv":"Inconnu – N° TS : 1658"},{"num":"044","title":" Doc 6.1 - Stèle de Ser[a]illis","inv":"Inconnu – N° TS : 1076"},{"num":"048","title":" Doc 7 - Stèle d'Asklas","inv":"21061"},{"num":"049","title":" Doc 7.1 - Stèle d'Artémis, Isidôra et Karpimè","inv":"21180"},{"num":"051","title":" Doc 9 - Stèle d'Athénarion","inv":"21141"},{"num":"061","title":" Doc 11 - Stèle de Koprès","inv":"21047"},{"num":"063","title":" Doc 11.2 - Stèle de [- - -] et Isarous","inv":"39.2007"},{"num":"065","title":" Doc 13 - Stèle d'Hérakleides","inv":"21050"},{"num":"066","title":" Doc 13.1 - Stèle d'Athénarous","inv":"21074"},{"num":"067","title":" Doc 14 - Stèle de Sarapous","inv":"21069"},{"num":"071","title":" Doc 16 - Stèle d'Isidôra","inv":"21068"},{"num":"073","title":"Doc 18 - Stèle d’Isa[...]","inv":"21160"},{"num":"074","title":"Doc 19 - Stèle de Démariôn","inv":"N° d'inventaire : Inconnu – N° TS : 177"},{"num":"075","title":" Doc 20 - Stèle d'Isarou(s)","inv":"Inconnu – N° TN : 18"},{"num":"085","title":" Doc 21.9 - Stèle de Dioskorous, Hérakleia, Eudaimonis, Théôna et Posis","inv":"Inconnu – N° F : 1955/11.2"},{"num":"086","title":" Doc 22 - Stèle de Sakas","inv":"Inconnu – N° TS : 39"},{"num":"087","title":"Doc 22.1 - Stèle d'Apollôs","inv":"Inconnu – N° TS : 1158"},{"num":"088","title":" Doc 22.2 - Stèle de Didymé","inv":"1048"},{"num":"089","title":" Doc 22.3 - Stèle d'Epiktètos et Héliodôra","inv":"Inconnu – N° TS : 1173"},{"num":"090","title":" Doc 22.4 - Stèle de Ischyriaena","inv":"Inconnu – N° JE : 87536"},{"num":"091","title":" Doc 23 - Stèle de Nemesas, Horiôn et Didymè","inv":"Inconnu – N° JE : 65490"},{"num":"095","title":" Doc 23.4 - Stèle d'Ammôn, Thermoutas, Hérakleidès et Thaïsas","inv":"545"},{"num":"096","title":" Doc 23.5 - Stèle d'Hérakléia, Hermias, Hérakloun et Apollônarin","inv":"1925-225"},{"num":"097","title":" Doc 23.6 - Stèle d’ Isarin, Kallinikos et Taoi","inv":"Inconnu – N° TS :"},{"num":"110","title":" Doc 27.9 - Stèle d'Atiliôn, Plousia et Chairèmôn","inv":"Inconnu – N° E : 11763"},{"num":"113","title":"  Doc 30 - Stèle de Dionysarin","inv":"Inconnu – N° TS : 2032"},{"num":"114","title":"Doc 31 - Stèle de [..]ôn ou [..]ônos","inv":"Inconnu – N° TS : 1630"},{"num":"115","title":" Doc 32 - Stèle d'Hierakammôn et Nemaisous","inv":"1051"},{"num":"116","title":"Doc 33 - Stèle d'Achillas et de Thaneus","inv":"Inconnu – N° TS : 1122"},{"num":"117","title":"Doc 34 - Stèle de Nemesiôn","inv":"N° d'inventaire : Inconnu – N° TS : 1718"},{"num":"121","title":"Doc 37 - Stèle de Thaèsis et d’Asklas","inv":"21242"},{"num":"122","title":" Doc 38 - Stèle d'Eudaimôn","inv":"Inconnu – N° JE : 87534"},{"num":"125","title":" Doc 39.2 - Stèle de [- - -], Trugè et [- - -]","inv":"N° d'inventaire : Inconnu – N° E : 21125 (MG 3626)"},{"num":"126","title":" Doc 40 - Stèle d'Harchibioapis","inv":"Inconnu – N° JE : (registre temporaire) 22/2/48/6"}]}
</script>

<script>
  const categoriesData = JSON.parse(document.getElementById('categories-data').textContent);

  const categories = [
    { key: 'orant', label: 'Orant', group: 'representations', color: 'var(--pastel-1)' },
    { key: 'banquet', label: 'Banquet-couché', group: 'representations', color: 'var(--pastel-2)' },
    { key: 'scene', label: 'Scène collective', group: 'representations', color: 'var(--pastel-3)' },
    { key: 'assis', label: 'Assis / accroupi', group: 'representations', color: 'var(--pastel-4)' },
    { key: 'anepigraphe', label: 'Anépigraphe', group: 'representations', color: 'var(--pastel-5)' },
    { key: 'age', label: 'Âge mentionné', group: 'inscriptions', color: 'var(--pastel-2)' },
    { key: 'date', label: 'Date mentionnée', group: 'inscriptions', color: 'var(--pastel-3)' },
    { key: 'filiation', label: 'Filiation', group: 'inscriptions', color: 'var(--pastel-4)' },
    { key: 'formula', label: 'Formules qualificatives', group: 'inscriptions', color: 'var(--pastel-6)' }
  ];

  const cardsEl = document.getElementById('cards');
  const pageEl = document.getElementById('page');

  function renderCards(group) {
    cardsEl.innerHTML = '';
    categories.filter(c => c.group === group).forEach(cat => {
      const docs = categoriesData[cat.key] || [];
      const card = document.createElement('div');
      card.className = 'card';
      card.style.background = cat.color;
      card.innerHTML = `
        <h3>${cat.label}</h3>
        <div class="count">${docs.length} doc(s)</div>
        <p>Cliquez pour agrandir la fiche.</p>
        <div class="tooltip">
          <ul>${docs.map(d => `<li>${d.title} <small>(${d.inv})</small></li>`).join('')}</ul>
        </div>
      `;
      card.addEventListener('click', () => card.classList.toggle('open'));
      cardsEl.appendChild(card);
    });
  }

  document.querySelectorAll('.tab').forEach(tab => {
    tab.addEventListener('click', () => {
      document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
      pageEl.classList.add('turning');
      setTimeout(() => {
        renderCards(tab.dataset.tab);
        pageEl.classList.remove('turning');
      }, 250);
    });
  });

  renderCards('representations');
</script>
</body>
</html>
