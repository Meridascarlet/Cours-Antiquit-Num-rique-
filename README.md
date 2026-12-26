# Cours-Antiquit-Num-rique- 
<p1>Date : 18/12/2026 </p1>

**Je crois que j'ai compris Louis hehehe :)**
<img width="1024" height="682" alt="image" src="https://github.com/user-attachments/assets/ac50ed03-715b-4f82-9e90-685f4e2e1c16" />

import React, { useState } from "react";
import {
  Bar,
  BarChart,
  CartesianGrid,
  ResponsiveContainer,
  Tooltip,
  XAxis,
  YAxis,
} from "recharts";

const representationData = [
  { name: "Orant", value: 88 },
  { name: "Banquet-couché", value: 43 },
  { name: "Scène collective", value: 41 },
  { name: "Anépigraphe", value: 17 },
  { name: "Assis / accroupi", value: 10 },
];

const inscriptionData = [
  { name: "Âge mentionné", value: 130 },
  { name: "Date mentionnée", value: 56 },
  { name: "Filiation", value: 36 },
  { name: "Formules qualificatives", value: 34 },
  { name: "Anépigraphe", value: 17 },
];

const crossData = [
  { name: "Orant + âge", value: 76 },
  { name: "Orant + date", value: 37 },
  { name: "Orant + filiation", value: 23 },
  { name: "Scène collective + date", value: 20 },
  { name: "Banquet + filiation", value: 6 },
];

const representationRows = [
  {
    category: "Orant",
    count: 88,
    examples:
      "Doc 2 - (21007) ; Doc 2.2 - (21024) ; Doc 2.3 - (21072) ; Doc 2.5 - (21037) ; Doc 2.9 - (TS 145)",
  },
  {
    category: "Banquet-couché",
    count: 43,
    examples:
      "Doc 2.10 - (TS 1204) ; Doc 30 - (TS 2032) ; Doc 2.11 - (TS 1167) ; Doc 37 - (21242)",
  },
  {
    category: "Scène collective",
    count: 41,
    examples:
      "Doc 2.12 - (TS 25) ; Doc 10.6 - (JE temp. 18/4/46/8) ; Doc 23.2 - (1302)",
  },
  {
    category: "Anépigraphe",
    count: 17,
    examples:
      "Stèle anépigraphe 1 - (TB 1137) ; stèles anépigraphes 2 à 16 ; Annexe 1",
  },
  {
    category: "Assis / accroupi",
    count: 10,
    examples:
      "Doc 2.13 - (JE 65496) ; Doc 27.8 - (ÄS 5987) ; Doc 27.9 - (E 11763) ; Doc 37 - (21242) ; Doc 39.1 - (26.3) ; anépigraphes 1, 3, 13, 15 ; Annexe 4",
  },
];

const inscriptionRows = [
  {
    category: "Âge mentionné",
    count: 130,
    examples:
      "Doc 2 - (21007) ; Doc 2.2 - (21024) ; Doc 2.3 - (21072) ; Doc 2.4 - (21026) ; Doc 2.5 - (21037)",
  },
  {
    category: "Date mentionnée",
    count: 56,
    examples:
      "Doc 1 - (21057) ; Doc 1.1 - (TS 1691) ; Doc 10.6 - (JE temp. 18/4/46/8) ; Doc 23.2 - (1302) ; Doc 34 - (TS 1718)",
  },
  {
    category: "Filiation",
    count: 36,
    examples:
      "Doc 1 - (21057) ; Doc 1.1 - (TS 1691) ; Doc 32 - (1051)",
  },
  {
    category: "Formules qualificatives",
    count: 34,
    examples:
      "Doc 9 - (21141) ; Doc 26 - (JE 65498) ; Doc 32 - (1051) ; Doc 34 - (TS 1718)",
  },
  {
    category: "Anépigraphe",
    count: 17,
    examples:
      "Stèle anépigraphe 1 - (TB 1137) et suivantes ; Annexe 1",
  },
];

const crossRows = [
  {
    combination: "Orant + âge",
    count: 76,
    examples:
      "Doc 2 - (21007) ; Doc 2.2 - (21024) ; Doc 2.3 - (21072) ; Doc 2.4 - (21026) ; Doc 2.5 - (21037) ; Doc 2.9 - (TS 145)",
  },
  {
    combination: "Orant + date",
    count: 37,
    examples:
      "Doc 1 - (21057) ; Doc 1.1 - (TS 1691) ; Doc 10.6 - (JE temp. 18/4/46/8)",
  },
  {
    combination: "Orant + filiation",
    count: 23,
    examples:
      "Doc 1 - (21057) ; Doc 1.1 - (TS 1691) ; Doc 32 - (1051)",
  },
  {
    combination: "Scène collective + date",
    count: 20,
    examples:
      "Doc 1.1 - (TS 1691) ; Doc 10.6 - (JE temp. 18/4/46/8) ; Doc 23.2 - (1302)",
  },
  {
    combination: "Banquet + filiation",
    count: 6,
    examples:
      "Doc 8 - (21125) ; Doc 17 - (TS 1930) ; Doc 21.6 - (JE 65489) ; Doc 21.9 - (F 1955/11.2) ; Annexe 4",
  },
];

const interpretations = [
  {
    title: "Enfant seul",
    text: "Orant + âge est la combinaison dominante (76 fiches). Identification minimale ; la posture peut signaler une protection, sans lecture exclusive.",
    color: "border-orange-200 bg-orange-50",
  },
  {
    title: "Cellule familiale",
    text: "Banquet + filiation (6 fiches) : l’adulte est couché, l’enfant est rattaché au parent par l’inscription.",
    color: "border-blue-200 bg-blue-50",
  },
  {
    title: "Événement collectif",
    text: "Scène collective + date (20 fiches) : séries datées, notamment Kappa. L’hypothèse d’une catastrophe ou d’une révolte reste à discuter.",
    color: "border-purple-200 bg-purple-50",
  },
  {
    title: "Anépigraphe",
    text: "17 fiches/annexes sans inscription : hypothèses économiques, invisibilisation ou enfant vivant selon Zaky, à vérifier.",
    color: "border-slate-200 bg-slate-50",
  },
];

function ChartCard({ title, data, note }) {
  return (
    <section className="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
      <h2 className="mb-3 text-lg font-semibold text-slate-800">{title}</h2>
      <div className="h-72 w-full">
        <ResponsiveContainer width="100%" height="100%">
          <BarChart
            data={data}
            layout="vertical"
            margin={{ top: 8, right: 28, left: 8, bottom: 8 }}
          >
            <CartesianGrid strokeDasharray="3 3" horizontal={false} />
            <XAxis type="number" allowDecimals={false} />
            <YAxis
              type="category"
              dataKey="name"
              width={170}
              tick={{ fontSize: 12 }}
            />
            <Tooltip />
            <Bar dataKey="value" fill="#FA500F" radius={[0, 5, 5, 0]} />
          </BarChart>
        </ResponsiveContainer>
      </div>
      {note ? <p className="mt-2 text-xs text-slate-500">{note}</p> : null}
    </section>
  );
}

function DataTable({ rows, firstLabel }) {
  return (
    <div className="overflow-x-auto rounded-xl border border-slate-200 bg-white shadow-sm">
      <table className="w-full text-left text-sm">
        <thead className="bg-slate-100 text-slate-600">
          <tr>
            <th className="p-3 font-medium">{firstLabel}</th>
            <th className="p-3 font-medium">Fiches</th>
            <th className="p-3 font-medium">Exemples de documents</th>
          </tr>
        </thead>
        <tbody>
          {rows.map((row) => (
            <tr key={row.category || row.combination} className="border-t border-slate-100 align-top">
              <td className="p-3 font-medium text-slate-800">
                {row.category || row.combination}
              </td>
              <td className="p-3 text-slate-600">{row.count}</td>
              <td className="p-3 text-xs leading-relaxed text-slate-600">
                {row.examples}
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

function FlowSchema() {
  return (
    <svg
      viewBox="0 0 960 230"
      className="w-full rounded-xl border border-slate-200 bg-white p-2"
      role="img"
      aria-label="Schéma de lecture croisée du corpus"
    >
      <defs>
        <marker
          id="arrow"
          markerWidth="8"
          markerHeight="8"
          refX="7"
          refY="4"
          orient="auto"
        >
          <path d="M0,0 L8,4 L0,8 Z" fill="#64748B" />
        </marker>
      </defs>
      <rect x="20" y="85" width="170" height="60" rx="10" fill="#F8FAFC" stroke="#64748B" />
      <text x="105" y="110" textAnchor="middle" fontSize="14" fontWeight="600" fill="#334155">
        Corpus
      </text>
      <text x="105" y="130" textAnchor="middle" fontSize="12" fill="#64748B">
        147 fiches / annexes
      </text>

      <rect x="250" y="25" width="190" height="54" rx="10" fill="#FFF7ED" stroke="#FA500F" />
      <text x="345" y="48" textAnchor="middle" fontSize="14" fontWeight="600" fill="#9A3412">
        Représentations
      </text>
      <text x="345" y="67" textAnchor="middle" fontSize="12" fill="#9A3412">
        orant, banquet, collectif…
      </text>

      <rect x="250" y="151" width="190" height="54" rx="10" fill="#EFF6FF" stroke="#2A9AF0" />
      <text x="345" y="174" textAnchor="middle" fontSize="14" fontWeight="600" fill="#1E40AF">
        Inscriptions
      </text>
      <text x="345" y="193" textAnchor="middle" fontSize="12" fill="#1E40AF">
        âge, date, filiation…
      </text>

      <rect x="510" y="85" width="190" height="60" rx="10" fill="#F5F3FF" stroke="#9734B5" />
      <text x="605" y="110" textAnchor="middle" fontSize="14" fontWeight="600" fill="#6B21A8">
        Croisement
      </text>
      <text x="605" y="130" textAnchor="middle" fontSize="12" fill="#6B21A8">
        deux critères combinés
      </text>

      <rect x="770" y="85" width="170" height="60" rx="10" fill="#F0FDF4" stroke="#3AA475" />
      <text x="855" y="110" textAnchor="middle" fontSize="14" fontWeight="600" fill="#166534">
        Interprétation
      </text>
      <text x="855" y="130" textAnchor="middle" fontSize="12" fill="#166534">
        posture + épigraphie
      </text>

      <line x1="190" y1="115" x2="245" y2="55" stroke="#64748B" strokeWidth="2" markerEnd="url(#arrow)" />
      <line x1="190" y1="115" x2="245" y2="175" stroke="#64748B" strokeWidth="2" markerEnd="url(#arrow)" />
      <line x1="440" y1="52" x2="505" y2="100" stroke="#64748B" strokeWidth="2" markerEnd="url(#arrow)" />
      <line x1="440" y1="178" x2="505" y2="130" stroke="#64748B" strokeWidth="2" markerEnd="url(#arrow)" />
      <line x1="700" y1="115" x2="765" y2="115" stroke="#64748B" strokeWidth="2" markerEnd="url(#arrow)" />
    </svg>
  );
}

export default function App() {
  const [tab, setTab] = useState("representations");
  const tabs = [
    { id: "representations", label: "Représentations" },
    { id: "inscriptions", label: "Inscriptions" },
    { id: "croisement", label: "Croisement & lecture" },
  ];

  return (
    <div className="min-h-screen bg-slate-50 p-6 text-slate-900">
      <div className="mx-auto max-w-7xl space-y-5">
        <header>
          <div className="mb-2 inline-flex rounded-full bg-orange-100 px-3 py-1 text-xs font-medium text-orange-800">
            Analyse textuelle des fiches
          </div>
          <h1 className="text-3xl font-semibold tracking-tight text-slate-900">
            Térénouthis : représentations et inscriptions
          </h1>
          <p className="mt-2 max-w-3xl text-sm leading-relaxed text-slate-600">
            Synthèse visuelle des catégories pertinentes pour la recherche sur la mort de l’enfant.
            Les comptages portent sur les 147 fiches et annexes du fichier de corpus ; les catégories
            se chevauchent et doivent être consolidées manuellement.
          </p>
        </header>

        <FlowSchema />

        <div className="flex flex-wrap gap-2">
          {tabs.map((item) => (
            <button
              key={item.id}
              onClick={() => setTab(item.id)}
              className={
                "rounded-lg px-4 py-2 text-sm font-medium transition " +
                (tab === item.id
                  ? "bg-slate-900 text-white"
                  : "bg-white text-slate-700 ring-1 ring-slate-200 hover:bg-slate-100")
              }
            >
              {item.label}
            </button>
          ))}
        </div>

        {tab === "representations" ? (
          <div className="grid gap-4 lg:grid-cols-2">
            <ChartCard
              title="Motifs de représentation repérés"
              data={representationData}
              note="Une même stèle peut mentionner plusieurs motifs : orant et banquet, par exemple."
            />
            <DataTable rows={representationRows} firstLabel="Type" />
          </div>
        ) : null}

        {tab === "inscriptions" ? (
          <div className="grid gap-4 lg:grid-cols-2">
            <ChartCard
              title="Informations épigraphiques repérées"
              data={inscriptionData}
              note="Les catégories ne sont pas exclusives : une inscription peut contenir âge, date et filiation."
            />
            <DataTable rows={inscriptionRows} firstLabel="Type" />
          </div>
        ) : null}

        {tab === "croisement" ? (
          <div className="space-y-4">
            <ChartCard
              title="Combinaisons les plus visibles"
              data={crossData}
              note="Comptages textuels croisés dans les fiches ; exemples précis dans le tableau."
            />
            <DataTable rows={crossRows} firstLabel="Combinaison" />
            <div className="grid gap-4 md:grid-cols-2">
              {interpretations.map((item) => (
                <section
                  key={item.title}
                  className={"rounded-xl border p-4 " + item.color}
                >
                  <h3 className="mb-1 font-semibold text-slate-800">{item.title}</h3>
                  <p className="text-sm leading-relaxed text-slate-700">{item.text}</p>
                </section>
              ))}
            </div>
          </div>
        ) : null}

        <footer className="rounded-xl border border-amber-200 bg-amber-50 p-4 text-xs leading-relaxed text-amber-900">
          <strong>Points de vigilance :</strong> 31 fiches ont une description explicitement « Inconnu » ;
          la synthèse (Volume I) laisse encore les sections II.A et II.B à l’état de plan. Les comptages
          ci-dessus sont un repérage textuel utile pour la discussion, pas encore une statistique définitive.
          Sources : Fiche - Corpus LIEN.pdf ; Volume II - Corpus.pdf ; V2 - Volume I - Synthèse.pdf.
        </footer>
      </div>
    </div>
  );
}
