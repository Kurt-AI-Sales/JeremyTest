<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Copilote Dossiers RH — Bonneval Waters (IDCC 1513)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.6.0/mammoth.browser.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }
    @keyframes pulseMic {
      0%, 100% { box-shadow: 0 0 0 0 rgba(225, 29, 72, 0.35); }
      50% { box-shadow: 0 0 0 6px rgba(225, 29, 72, 0); }
    }
    .mic-recording {
      animation: pulseMic 1.4s infinite;
    }
  </style>
</head>
<body class="min-h-screen bg-slate-50 text-slate-900 antialiased">

  <!-- En-tête épuré + barre rapide Collaborateur / Dossier -->
  <header class="sticky top-0 z-30 border-b border-slate-200 bg-white/95 backdrop-blur">
    <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-3 px-4 py-3 sm:px-6">
      <div class="flex items-center gap-2.5">
        <div class="flex h-9 w-9 items-center justify-center rounded-xl bg-sky-950 text-xs font-extrabold text-cyan-300">
          BW
        </div>
        <div>
          <h1 class="text-sm font-bold text-slate-900 sm:text-base">Copilote Dossiers RH · Bonneval Waters</h1>
          <p class="hidden text-[11px] text-slate-500 sm:block">Sources de Bonneval (Séez · Savoie) · IDCC 1513 (Brochure 3247) · Entreprise à mission · RGPD</p>
        </div>
      </div>

      <!-- Sélecteur direct de collaborateur / dossier actif -->
      <div class="flex flex-1 items-center justify-end gap-2 sm:max-w-lg">
        <label for="top-case-switcher" class="sr-only">Dossier collaborateur actif</label>
        <select
          id="top-case-switcher"
          class="min-w-0 flex-1 rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs font-semibold text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none sm:text-sm"
        ></select>
        <button
          id="btn-new-case-top"
          type="button"
          class="shrink-0 rounded-xl bg-sky-700 px-3 py-2 text-xs font-bold text-white shadow-sm transition hover:bg-sky-800"
        >
          + Nouveau
        </button>
      </div>
    </div>

    <!-- Navigation simple (4 espaces max) -->
    <div class="border-t border-slate-100 bg-slate-50/70">
      <nav aria-label="Navigation principale" class="mx-auto flex max-w-6xl gap-1 overflow-x-auto px-4 py-1.5 sm:px-6">
        <button data-nav="dossier" class="nav-tab rounded-lg bg-sky-950 px-3 py-1.5 text-xs font-semibold text-white">
          1. Espace Dossier
        </button>
        <button data-nav="historique" class="nav-tab rounded-lg px-3 py-1.5 text-xs font-semibold text-slate-600 hover:bg-slate-200/70">
          2. Historique (<span id="cases-count-badge">0</span>)
        </button>
        <button data-nav="negociation" class="nav-tab rounded-lg px-3 py-1.5 text-xs font-semibold text-slate-600 hover:bg-slate-200/70">
          3. Négociation
        </button>
        <button data-nav="reperes" class="nav-tab rounded-lg px-3 py-1.5 text-xs font-semibold text-slate-600 hover:bg-slate-200/70">
          4. Normes IDCC 1513
        </button>
      </nav>
    </div>
  </header>

  <!-- Alerte RGPD discrète (apparait uniquement si un nom/email/NIR est détecté) -->
  <div id="rgpd-banner" class="mx-auto hidden max-w-6xl px-4 pt-3 sm:px-6">
    <div class="flex items-center justify-between gap-3 rounded-xl border border-rose-300 bg-rose-50 px-4 py-2.5 text-xs text-rose-900">
      <p><strong>Vigilance RGPD :</strong> <span id="rgpd-detail">Donnée personnelle détectée. Utilisez un code anonymisé (ex. Collaborateur A).</span></p>
      <button id="rgpd-dismiss" type="button" class="shrink-0 rounded-lg bg-rose-100 px-2.5 py-1 font-semibold text-rose-900 hover:bg-rose-200">OK</button>
    </div>
  </div>

  <!-- Panneau de création rapide d'un nouveau collaborateur / dossier -->
  <div id="new-case-modal" class="mx-auto hidden max-w-6xl px-4 pt-4 sm:px-6">
    <div class="rounded-2xl border border-sky-300 bg-sky-50 p-4 shadow-sm">
      <div class="flex items-center justify-between">
        <h2 class="text-sm font-bold text-slate-900">Créer un nouveau dossier collaborateur (anonymisé)</h2>
        <button id="btn-close-new-case" type="button" class="text-xs font-semibold text-slate-500 hover:text-slate-800">Fermer</button>
      </div>
      <div class="mt-3 grid grid-cols-1 gap-3 sm:grid-cols-4">
        <input id="new-alias" type="text" placeholder="Alias (ex. Collaborateur D)" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-medium text-slate-900 focus:border-sky-600 focus:outline-none" />
        <input id="new-role" type="text" placeholder="Poste & Pôle (ex. Conducteur ligne · Usine Séez)" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-medium text-slate-900 focus:border-sky-600 focus:outline-none" />
        <select id="new-idcc" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-medium text-slate-900 focus:border-sky-600 focus:outline-none">
          <option value="Ouvriers / Employés Eaux Embouteillées (IDCC 1513 · Niveaux I à III)">Ouvriers / Employés (IDCC 1513 · Niv. I-III)</option>
          <option value="Techniciens / Agents de maîtrise (IDCC 1513 · Niveaux IV à V)">Techniciens / AM (IDCC 1513 · Niv. IV-V)</option>
          <option value="Cadres Eaux Embouteillées (IDCC 1513 · Niveaux VI à VII)">Cadres (IDCC 1513 · Niv. VI-VII)</option>
          <option value="Commerciaux CHR / GMS — VRP ou Cadres (IDCC 1513 / ANI 1975)">Force de vente CHR / GMS (IDCC 1513 / VRP)</option>
          <option value="Distribution / Entrepositaire Boissons (IDCC 1536)">Distribution Boissons (IDCC 1536)</option>
        </select>
        <button id="btn-confirm-new-case" type="button" class="rounded-xl bg-sky-950 px-4 py-2 text-xs font-bold text-white hover:bg-sky-900">
          Ouvrir ce dossier
        </button>
      </div>
    </div>
  </div>

  <!-- Contenu principal -->
  <main class="mx-auto max-w-6xl px-4 py-6 sm:px-6">

    <!-- ==================== VUE 1 : ESPACE DOSSIER (3 ÉTAPES CLAIRES) ==================== -->
    <section id="view-dossier" class="space-y-6">

      <!-- Bandeau résumé du collaborateur actif -->
      <div class="flex flex-col gap-3 rounded-2xl border border-slate-200 bg-white p-4 shadow-sm sm:flex-row sm:items-center sm:justify-between sm:p-5">
        <div class="space-y-1">
          <div class="flex flex-wrap items-center gap-2">
            <span id="active-case-alias" class="text-lg font-extrabold text-slate-900">Collaborateur A</span>
            <span id="active-case-status-badge" class="rounded-full bg-sky-100 px-2.5 py-0.5 text-[11px] font-bold text-sky-900">En cours</span>
            <span id="active-case-updated" class="text-[11px] text-slate-400"></span>
          </div>
          <p id="active-case-subtitle" class="text-xs text-slate-600">Responsable Secteur CHR / GD · Force de vente · Cadres Eaux Embouteillées (IDCC 1513)</p>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <select id="case-status-select" aria-label="Statut du dossier" class="rounded-xl border border-slate-300 bg-slate-50 px-3 py-1.5 text-xs font-semibold text-slate-800 focus:border-sky-600 focus:outline-none">
            <option value="En cours">Statut : En cours</option>
            <option value="Convocation envoyée">Statut : Convocation envoyée</option>
            <option value="Entretien tenu">Statut : Entretien tenu</option>
            <option value="Clôturé">Statut : Clôturé</option>
          </select>
          <button id="btn-go-history" type="button" class="rounded-xl border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 hover:bg-slate-50">
            Voir l'historique
          </button>
        </div>
      </div>

      <!-- ÉTAPE 1 : CADRER & IMPORTER LES FAITS / FICHE DE POSTE -->
      <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
          <div>
            <span class="text-[11px] font-extrabold uppercase tracking-wider text-sky-700">Étape 1 · Qualification &amp; Pièces du dossier</span>
            <h2 class="text-base font-bold text-slate-900">Cadrer la situation et rassembler les faits / documents</h2>
          </div>
          <span class="rounded-lg bg-slate-100 px-2.5 py-1 text-[11px] font-medium text-slate-600">Sauvegarde automatique locale</span>
        </div>

        <!-- 3 champs essentiels -->
        <div class="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-3">
          <div>
            <label for="case-motif" class="block text-xs font-semibold text-slate-700">Motif / Procédure envisagée</label>
            <select id="case-motif" class="mt-1 w-full rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs font-medium text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none">
              <option value="Licenciement disciplinaire (faute réelle et sérieuse)">Licenciement — Faute réelle et sérieuse</option>
              <option value="Licenciement pour faute grave">Licenciement — Faute grave</option>
              <option value="Insuffisance professionnelle">Licenciement — Insuffisance professionnelle</option>
              <option value="Inaptitude non professionnelle">Inaptitude — Origine non professionnelle</option>
              <option value="Inaptitude professionnelle (AT/MP)">Inaptitude — Origine AT / MP</option>
              <option value="Rupture période d'essai (IDCC 1513)">Rupture période d'essai (IDCC 1513)</option>
              <option value="Rupture conventionnelle / Transaction">Rupture conventionnelle / Transaction</option>
            </select>
          </div>

          <div>
            <label for="case-idcc" class="block text-xs font-semibold text-slate-700">Convention collective &amp; Catégorie (Bonneval)</label>
            <select id="case-idcc" class="mt-1 w-full rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs font-medium text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none">
              <option value="Ouvriers / Employés Eaux Embouteillées (IDCC 1513 · Niveaux I à III)">Ouvriers / Employés (IDCC 1513 · Usine &amp; Logistique Séez)</option>
              <option value="Techniciens / Agents de maîtrise (IDCC 1513 · Niveaux IV à V)">Techniciens / AM (IDCC 1513 · Qualité IFS &amp; Maintenance)</option>
              <option value="Cadres Eaux Embouteillées (IDCC 1513 · Niveaux VI à VII)">Cadres (IDCC 1513 · Commercial &amp; Siège)</option>
              <option value="Commerciaux CHR / GMS — VRP ou Cadres (IDCC 1513 / ANI 1975)">Force de vente CHR / GMS / Bio (IDCC 1513 / VRP)</option>
              <option value="Distribution / Entrepositaire Boissons (IDCC 1536)">Distribution / Entrepositaire Boissons (IDCC 1536)</option>
            </select>
          </div>

          <div>
            <label for="case-seniority" class="block text-xs font-semibold text-slate-700">Ancienneté, Pôle &amp; Marque/Périmètre</label>
            <input id="case-seniority" type="text" placeholder="Ex. 3 ans · Responsable Secteur CHR (Bonneval / Joséphine)" class="mt-1 w-full rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs font-medium text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none" />
          </div>
        </div>

        <!-- Import automatique multi-pièces (Fiche de poste, Historique mails, Comptes rendus) -->
        <div id="dropzone-project" class="mt-4 rounded-2xl border-2 border-dashed border-sky-300 bg-sky-50/40 p-4 transition">
          <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
            <div class="space-y-0.5">
              <div class="flex flex-wrap items-center gap-2">
                <span class="rounded-md bg-sky-700 px-2 py-0.5 text-[10px] font-bold uppercase tracking-wider text-white">Import &amp; Setup Auto</span>
                <span class="text-xs font-bold text-slate-900">Déposez ou collez vos documents (fiche de poste, mails, rapports qualité IFS, CRM...)</span>
              </div>
              <p class="text-[11px] text-slate-600">
                Lecture native <strong>PDF (.pdf)</strong>, <strong>Word (.docx)</strong> et fichiers texte/mails (<code>.eml</code>, <code>.txt</code>, <code>.csv</code>, <code>.md</code>, <code>.rtf</code>). Détection automatique du poste, statut IDCC 1513, dates et motif.
              </p>
            </div>
            <div class="flex shrink-0 flex-wrap items-center gap-2">
              <button
                id="btn-toggle-bulk-paste"
                type="button"
                class="rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-semibold text-slate-800 hover:bg-slate-100"
              >
                Coller mails / texte brut
              </button>
              <label class="inline-flex cursor-pointer items-center gap-1.5 rounded-lg bg-sky-700 px-3 py-1.5 text-xs font-bold text-white shadow-sm hover:bg-sky-800">
                <span>+ Charger PDF / Fichiers</span>
                <input id="doc-file-input" type="file" multiple accept=".pdf,.docx,.doc,.txt,.md,.csv,.eml,.msg,.rtf,.html,.htm,.log,.json" class="hidden" />
              </label>
            </div>
          </div>

          <!-- Zone de collage massif optionnelle -->
          <div id="bulk-paste-box" class="mt-3 hidden rounded-xl border border-slate-200 bg-slate-50 p-3">
            <div class="flex items-center justify-between gap-2">
              <label for="bulk-paste-text" class="text-xs font-bold text-slate-800">Collez ici l'intégralité des échanges mails, comptes rendus ou fiche de poste</label>
              <button id="btn-cancel-bulk" type="button" class="text-xs font-semibold text-slate-500 hover:text-slate-800">Fermer</button>
            </div>
            <textarea
              id="bulk-paste-text"
              rows="5"
              placeholder="Collez tout le bloc brut ici (même long) : l'outil extraira automatiquement les dates, le poste, le statut IDCC 1513, les faits et le motif..."
              class="mt-2 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-xs text-slate-900 focus:border-sky-600 focus:outline-none"
            ></textarea>
            <div class="mt-2 flex justify-end">
              <button
                id="btn-process-bulk"
                type="button"
                class="rounded-lg bg-sky-950 px-3.5 py-1.5 text-xs font-bold text-white hover:bg-sky-900"
              >
                Analyser &amp; Pré-remplir le dossier
              </button>
            </div>
          </div>

          <!-- Résumé de l'analyse automatique du projet -->
          <div id="setup-summary-banner" class="mt-3 hidden rounded-xl border border-emerald-200 bg-emerald-50/90 p-3 text-xs text-emerald-950"></div>
        </div>

        <!-- Ajout d'un fait / document (avec dictée vocale) -->
        <div class="mt-4 rounded-xl border border-slate-200 bg-slate-50/80 p-3.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs font-bold text-slate-800">Ajouter un fait daté, un constat ou un extrait de fiche de poste</span>
            <span id="voice-status" class="text-[11px] font-medium text-slate-500"></span>
          </div>

          <div class="mt-2 flex flex-col gap-2 sm:flex-row">
            <select id="new-doc-type" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-semibold text-slate-800 focus:border-sky-600 focus:outline-none">
              <option value="Fait chronologique">Fait chronologique</option>
              <option value="Fiche de poste">Fiche de poste</option>
              <option value="Preuve / Mail / CRM / Qualité">Preuve / Mail / CRM / Qualité</option>
              <option value="Avis médical / CSE">Avis médical / CSE</option>
            </select>
            <input id="new-doc-date" type="date" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-medium text-slate-800 focus:border-sky-600 focus:outline-none" />
            <input id="new-doc-title" type="text" placeholder="Titre court (ex. Non-respect protocole hygiène ligne embouteillage)" class="flex-1 rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-medium text-slate-900 focus:border-sky-600 focus:outline-none" />
          </div>

          <div class="mt-2">
            <textarea
              id="new-doc-content"
              rows="2"
              placeholder="Saisissez ou dictez les faits précis (qui, quoi, où, quand, consignes IFS/sécurité ou objectifs commerciaux...)"
              class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs text-slate-900 focus:border-sky-600 focus:outline-none"
            ></textarea>
          </div>

          <div class="mt-2 flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2">
              <button
                id="btn-mic-fact"
                type="button"
                class="inline-flex items-center gap-1.5 rounded-xl border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 hover:bg-slate-100"
              >
                <span class="h-2 w-2 rounded-full bg-rose-500"></span>
                <span id="mic-fact-label">Dicter les faits</span>
              </button>
              <button
                id="btn-clean-speech"
                type="button"
                class="inline-flex items-center gap-1 rounded-xl border border-sky-200 bg-sky-50 px-2.5 py-1.5 text-xs font-semibold text-sky-900 hover:bg-sky-100"
                title="Supprime automatiquement les hésitations orales (euh, du coup, en fait, voilà...) et met en forme"
              >
                Nettoyer tics oraux
              </button>
            </div>
            <button
              id="btn-add-doc"
              type="button"
              class="rounded-xl bg-sky-700 px-4 py-1.5 text-xs font-bold text-white shadow-sm hover:bg-sky-800"
            >
              + Ajouter au dossier
            </button>
          </div>
        </div>

        <!-- Liste des pièces et faits enregistrés dans ce dossier -->
        <div id="docs-list" class="mt-4 space-y-2"></div>
      </div>

      <!-- ÉTAPE 2 : DIAGNOSTIC JURIDIQUE, DÉLAIS & QUESTIONS AU COPILOTE -->
      <div class="grid grid-cols-1 gap-6 lg:grid-cols-12">

        <!-- Synthèse & Vigilance IDCC 1513 (7 cols) -->
        <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm lg:col-span-7">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
            <div>
              <span class="text-[11px] font-extrabold uppercase tracking-wider text-sky-700">Étape 2 · Analyse &amp; Sécurisation</span>
              <h2 class="text-base font-bold text-slate-900">Points de contrôle &amp; Délais impératifs</h2>
            </div>
            <div class="inline-flex rounded-xl border border-slate-200 bg-slate-100 p-0.5 text-xs font-semibold">
              <button id="mode-allege" type="button" class="rounded-lg bg-sky-950 px-2.5 py-1 text-white">Synthèse</button>
              <button id="mode-complet" type="button" class="rounded-lg px-2.5 py-1 text-slate-600 hover:text-slate-900">Détail complet</button>
            </div>
          </div>

          <div id="diagnostic-output" class="mt-4 space-y-3 text-xs leading-relaxed text-slate-700"></div>
        </div>

        <!-- Fil de questions RH sur ce dossier (5 cols) -->
        <div class="flex flex-col rounded-2xl border border-slate-200 bg-white p-5 shadow-sm lg:col-span-5">
          <div class="border-b border-slate-100 pb-3">
            <span class="text-[11px] font-extrabold uppercase tracking-wider text-indigo-700">Copilote Juridique · IDCC 1513</span>
            <h2 class="text-base font-bold text-slate-900">Poser une question sur ce dossier</h2>
          </div>

          <div id="case-chat-feed" class="mt-3 max-h-72 flex-1 space-y-2.5 overflow-y-auto pr-1 text-xs"></div>

          <div class="mt-3 space-y-2 border-t border-slate-100 pt-3">
            <div class="flex gap-2">
              <input
                id="case-chat-input"
                type="text"
                placeholder="Ex. Quel préavis ou risque prud'homal ?"
                class="min-w-0 flex-1 rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none"
              />
              <button id="btn-mic-chat" type="button" title="Dicter une question" class="shrink-0 rounded-xl border border-slate-300 bg-white px-2.5 py-2 text-xs font-bold text-slate-700 hover:bg-slate-100">
                Micro
              </button>
              <button id="btn-send-chat" type="button" class="shrink-0 rounded-xl bg-sky-950 px-3.5 py-2 text-xs font-bold text-white hover:bg-sky-900">
                Analyser
              </button>
            </div>
            <div class="flex flex-wrap gap-1.5 text-[11px]">
              <button type="button" data-quick-q="Quels sont les délais à respecter pour ce dossier ?" class="quick-q rounded-lg bg-slate-100 px-2 py-1 font-medium text-slate-700 hover:bg-slate-200">Délais procédure</button>
              <button type="button" data-quick-q="Quel préavis et quelles indemnités prévoir sous IDCC 1513 ?" class="quick-q rounded-lg bg-slate-100 px-2 py-1 font-medium text-slate-700 hover:bg-slate-200">Préavis &amp; Indemnités</button>
              <button type="button" data-quick-q="Comment sécuriser la preuve et la fiche de poste ?" class="quick-q rounded-lg bg-slate-100 px-2 py-1 font-medium text-slate-700 hover:bg-slate-200">Preuve &amp; Fiche de poste</button>
            </div>
          </div>
        </div>
      </div>

      <!-- ÉTAPE 3 : COURRIER / TRAME PRÊTE À RELIRE -->
      <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3">
          <div>
            <span class="text-[11px] font-extrabold uppercase tracking-wider text-emerald-700">Étape 3 · Rédaction &amp; Export</span>
            <h2 class="text-base font-bold text-slate-900">Projet de courrier adapté au dossier</h2>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <select id="letter-template-select" aria-label="Type de courrier" class="rounded-xl border border-slate-300 bg-slate-50 px-3 py-1.5 text-xs font-semibold text-slate-800 focus:border-sky-600 focus:outline-none">
              <option value="convocation">Convocation entretien préalable</option>
              <option value="convocation_map">Convocation + Mise à pied conservatoire</option>
              <option value="licenciement_simple">Licenciement — Faute réelle et sérieuse</option>
              <option value="licenciement_grave">Licenciement — Faute grave</option>
              <option value="licenciement_insuffisance">Licenciement — Insuffisance professionnelle</option>
              <option value="licenciement_inaptitude">Licenciement — Inaptitude &amp; reclassement</option>
              <option value="rupture_essai">Notification rupture période d'essai</option>
              <option value="note_conseil">Note de synthèse pour avocat / direction</option>
            </select>
            <button id="btn-regenerate-letter" type="button" class="rounded-xl border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 hover:bg-slate-50">
              Actualiser depuis les faits
            </button>
            <button id="btn-copy-letter" type="button" class="rounded-xl bg-sky-950 px-3.5 py-1.5 text-xs font-bold text-white hover:bg-sky-900">
              Copier le texte
            </button>
            <button id="btn-download-case" type="button" class="rounded-xl bg-emerald-700 px-3.5 py-1.5 text-xs font-bold text-white hover:bg-emerald-800">
              Exporter le dossier (.md)
            </button>
          </div>
        </div>

        <textarea
          id="letter-editor"
          rows="11"
          class="mt-4 w-full rounded-xl border border-slate-300 bg-slate-50/70 p-4 font-mono text-xs leading-relaxed text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none"
        ></textarea>
        <p id="copy-feedback" class="mt-2 text-xs font-semibold text-emerald-700"></p>
      </div>
    </section>

    <!-- ==================== VUE 2 : HISTORIQUE DE TOUS LES DOSSIERS ==================== -->
    <section id="view-historique" class="hidden space-y-5">
      <div class="flex flex-col gap-3 rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h2 class="text-base font-bold text-slate-900">Historique des dossiers collaborateurs (Base locale)</h2>
          <p class="text-xs text-slate-600">Retrouvez chaque dossier, ses faits datés, ses échanges et son projet de courrier.</p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <input id="history-search" type="text" placeholder="Rechercher un dossier, pôle, motif..." class="rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none" />
          <button id="btn-new-case-hist" type="button" class="rounded-xl bg-sky-700 px-3.5 py-2 text-xs font-bold text-white hover:bg-sky-800">
            + Nouveau collaborateur
          </button>
        </div>
      </div>

      <div id="history-grid" class="grid grid-cols-1 gap-4 md:grid-cols-2"></div>
    </section>

    <!-- ==================== VUE 3 : NÉGOCIATION (BATNA / ZOPA) ==================== -->
    <section id="view-negociation" class="hidden space-y-5">
      <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
          <div>
            <span class="text-[11px] font-extrabold uppercase tracking-wider text-indigo-700">Préparation d'entretien</span>
            <h2 class="text-base font-bold text-slate-900">Cadrage Négociation · BATNA, ZOPA &amp; Leviers Bonneval Waters</h2>
          </div>
          <select id="nego-scenario" class="rounded-xl border border-slate-300 bg-slate-50 px-3 py-1.5 text-xs font-semibold text-slate-800 focus:border-sky-600 focus:outline-none">
            <option value="rc">Rupture conventionnelle individuelle</option>
            <option value="transaction">Protocole transactionnel (après licenciement)</option>
            <option value="commercial">Objectifs / Secteur CHR-GD / Voiture de fonction</option>
            <option value="cse">Dialogue CSE / Organisation d'équipe Séez</option>
          </select>
        </div>

        <div id="nego-content" class="mt-4 grid grid-cols-1 gap-4 md:grid-cols-2"></div>
      </div>
    </section>

    <!-- ==================== VUE 4 : NORMES EN VIGUEUR — BONNEVAL WATERS (IDCC 1513) ==================== -->
    <section id="view-reperes" class="hidden space-y-5">
      <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
        <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <h2 class="text-base font-bold text-slate-900">Normes Sociales en Vigueur — Bonneval Waters (IDCC 1513 · Brochure 3247)</h2>
            <p class="text-xs text-slate-600">CCN des activités de production des eaux embouteillées et boissons rafraîchissantes (NAF 11.07A) — à jour des avenants 2026.</p>
          </div>
          <input id="glossary-search" type="text" placeholder="Filtrer (ex. préavis, 1513, pause, maladie, VRP, 2026...)" class="rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs text-slate-900 focus:border-sky-600 focus:bg-white focus:outline-none sm:w-72" />
        </div>

        <div id="glossary-grid" class="mt-4 grid grid-cols-1 gap-3 md:grid-cols-2"></div>
      </div>
    </section>

  </main>

  <footer class="mx-auto max-w-6xl px-4 pb-8 pt-2 text-[11px] text-slate-500 sm:px-6">
    Copilote d'aide à la structuration RH — Périmètre Bonneval Waters / Bonneval Émergence (IDCC 1513 · NAF 11.07A · Entreprise à mission). Ne remplace pas une validation juridique formelle.
  </footer>

  <script>
    // ==================== DONNÉES DE RÉFÉRENCE BONNEVAL WATERS (IDCC 1513) ====================
    const STORAGE_KEY = "bonneval_waters_rh_copilote_v1";

    const MOTIF_RULES = {
      "Licenciement disciplinaire (faute réelle et sérieuse)": {
        delaiEngagement: "2 mois maximum à compter de la connaissance exacte des faits fautifs (art. L. 1332-4).",
        convocation: "Au moins 5 jours ouvrables entre la présentation de la LRAR (ou remise en main propre) et l'entretien préalable.",
        notification: "Au moins 2 jours ouvrables et au plus 1 mois après l'entretien préalable.",
        indemnites: "Préavis IDCC 1513 (1 à 3 mois selon statut/ancienneté) + indemnité conventionnelle (art. 3.12 : 1/4 mois/an ≤ 10 ans, 1/3 > 10 ans).",
        vigilance: "Vérifier les rappels écrits antérieurs, la cohérence avec la fiche de poste et le règlement intérieur du site de Séez / siège.",
        defaultLetter: "licenciement_simple"
      },
      "Licenciement pour faute grave": {
        delaiEngagement: "2 mois maximum à compter de la connaissance des faits (action immédiate recommandée si mise à pied conservatoire).",
        convocation: "Au moins 5 jours ouvrables avant l'entretien. Si mise à pied conservatoire : la notifier en même temps que la convocation.",
        notification: "Au moins 2 jours ouvrables et au plus 1 mois après l'entretien préalable.",
        indemnites: "Rupture immédiate sans préavis ni indemnité de licenciement (salaire de mise à pied conservatoire non dû si faute grave confirmée).",
        vigilance: "Charge de la preuve exclusivement sur l'employeur ; le doute profite au salarié. Sur ligne d'embouteillage (normes IFS / sécurité), vérifier la formation et les consignes écrites.",
        defaultLetter: "convocation_map"
      },
      "Insuffisance professionnelle": {
        delaiEngagement: "Pas de prescription disciplinaire de 2 mois (motif non disciplinaire), mais s'appuyer sur des faits objectifs récents et étayés.",
        convocation: "Au moins 5 jours ouvrables avant l'entretien préalable (sans mise à pied conservatoire).",
        notification: "Au moins 2 jours ouvrables après l'entretien préalable.",
        indemnites: "Préavis IDCC 1513 (art. 3.11) + indemnité conventionnelle de licenciement (art. 3.12) + 2 h/jour pour recherche d'emploi.",
        vigilance: "Comparer objectivement les résultats (CRM, objectifs CHR/GD, qualité) avec la fiche de poste, les moyens fournis et l'accompagnement managérial.",
        defaultLetter: "licenciement_insuffisance"
      },
      "Inaptitude non professionnelle": {
        delaiEngagement: "Délai d'1 mois après l'avis d'inaptitude du médecin du travail : au-delà, reprise obligatoire du versement du salaire (art. L. 1226-4).",
        convocation: "Consultation du CSE avant proposition de reclassement, puis convocation à entretien préalable (5 jours ouvrables) en cas d'impossibilité de reclassement.",
        notification: "Au moins 2 jours ouvrables après l'entretien préalable.",
        indemnites: "Indemnité conventionnelle de licenciement (art. 3.12 IDCC 1513). Pas d'indemnité compensatrice de préavis.",
        vigilance: "Tracer toutes les recherches loyales et sérieuses de reclassement sur l'usine de Séez et les fonctions support/commerciales (ou conserver la dispense expresse du médecin).",
        defaultLetter: "licenciement_inaptitude"
      },
      "Inaptitude professionnelle (AT/MP)": {
        delaiEngagement: "Délai d'1 mois après l'avis d'inaptitude : au-delà, reprise du versement du salaire (art. L. 1226-11).",
        convocation: "Consultation obligatoire du CSE avant toute proposition de reclassement, puis entretien préalable (5 jours ouvrables).",
        notification: "Notification écrite des motifs s'opposant au reclassement avant l'entretien, puis licenciement (au moins 2 jours ouvrables après).",
        indemnites: "Indemnité spéciale égale au DOUBLE de l'indemnité légale/conventionnelle + indemnité compensatrice égale au préavis IDCC 1513 (art. L. 1226-14).",
        vigilance: "Régime protecteur renforcé : vérifier le lien AT/MP reconnu, la consultation régulière du CSE et l'assiette des 3 derniers mois avant arrêt.",
        defaultLetter: "licenciement_inaptitude"
      },
      "Rupture période d'essai (IDCC 1513)": {
        delaiEngagement: "Uniquement avant le terme exact de la période d'essai (renouvellement inclus si prévu au contrat et accepté par écrit).",
        convocation: "Pas d'entretien préalable obligatoire (sauf motif disciplinaire), mais respect impératif du délai de prévenance légal/conventionnel.",
        notification: "Délai de prévenance employeur : 24 h (< 8 j), 48 h (8 j à 1 mois), 2 semaines (1 à 3 mois), 1 mois (> 3 mois de présence).",
        indemnites: "Aucune indemnité de licenciement. Si le délai de prévenance dépasse le terme de l'essai, verser une indemnité compensatrice pour la période non exécutée.",
        vigilance: "La rupture doit être liée à l'évaluation des compétences professionnelles et non à un motif discriminatoire ou économique.",
        defaultLetter: "rupture_essai"
      },
      "Rupture conventionnelle / Transaction": {
        delaiEngagement: "Délai de rétractation de 15 jours calendaires dès le lendemain de la signature + 15 jours ouvrables d'instruction DREETS.",
        convocation: "Un ou plusieurs entretiens avec droit d'assistance du salarié (et de l'employeur si le salarié est assisté).",
        notification: "Rupture effective au plus tôt le lendemain de l'homologation. Transaction : uniquement APRÈS notification d'une rupture déjà intervenue.",
        indemnites: "Indemnité spécifique ≥ indemnité conventionnelle IDCC 1513 (art. 3.12 : 1/4 mois/an ≤ 10 ans, 1/3 > 10 ans).",
        vigilance: "Écarter tout vice du consentement ; pour une transaction avec un commercial ou cadre, régler explicitement le sort des primes variables et du véhicule de fonction.",
        defaultLetter: "note_conseil"
      }
    };

    const IDCC_PREAVIS_INFO = {
      "Ouvriers / Employés Eaux Embouteillées (IDCC 1513 · Niveaux I à III)": "IDCC 1513 (art. 3.11) : Préavis de licenciement de 1 mois (< 2 ans d'ancienneté), porté à 2 mois dès 2 ans d'ancienneté continue. Heures recherche d'emploi : 2 h/jour. Travail posté usine Séez : pause casse-croûte rémunérée de 20 min dès 6 h continues (art. 6.8).",
      "Techniciens / Agents de maîtrise (IDCC 1513 · Niveaux IV à V)": "IDCC 1513 (art. 3.11) : Préavis de 2 mois (+ 1 mois supplémentaire si licenciement économique et salarié âgé de plus de 50 ans). Heures recherche d'emploi : 2 h/jour.",
      "Cadres Eaux Embouteillées (IDCC 1513 · Niveaux VI à VII)": "IDCC 1513 (art. 3.11) : Préavis de 3 mois (+ 1 mois supplémentaire si licenciement économique et salarié âgé de plus de 50 ans). Minima 2026 revalorisés (avenants n° 46 et n° 47).",
      "Commerciaux CHR / GMS — VRP ou Cadres (IDCC 1513 / ANI 1975)": "Vérifier si le contrat relève du statut Cadre/TAM IDCC 1513 (préavis 2 à 3 mois) ou du statut VRP (préavis 1 à 3 mois + éventuelle indemnité de clientèle, véhicule de fonction et solde primes variables).",
      "Distribution / Entrepositaire Boissons (IDCC 1536)": "Appliquer les durées de préavis et indemnités conventionnelles de la CCN des distributeurs conseils hors domicile (IDCC 1536) si rattachement distribution."
    };

    const GLOSSARY_DATA = [
      { title: "Convention applicable Bonneval Waters", tag: "IDCC 1513 · NAF 11.07A", text: "CCN des activités de production des eaux embouteillées, boissons rafraîchissantes sans alcool et de bière (Brochure JO 3247 · IDCC 1513). Couvre l'usine d'embouteillage de Séez (73700), la qualité IFS, la logistique et la force de vente." },
      { title: "Grilles salaires & Avenants 2026", tag: "Mise à jour 2026", text: "Avenant n° 46 (3 fév. 2026) et Avenant n° 47 (17 sept. 2026) : salaires minima hiérarchiques et Rémunérations Annuelles Garanties (RAG) du Niveau I (1 839,80 €) au Niveau VII (5 180,31 €+)." },
      { title: "Préavis de licenciement (art. 3.11)", tag: "Rupture IDCC 1513", text: "Ouvriers & Employés : 1 mois (< 2 ans), 2 mois (≥ 2 ans). Techniciens & Agents de maîtrise : 2 mois. Cadres : 3 mois (+ 1 mois si licenciement économique et > 50 ans). Droit à 2 h/jour pour recherche d'emploi." },
      { title: "Indemnité de licenciement (art. 3.12)", tag: "Indemnités", text: "1/4 de mois de salaire par année d'ancienneté jusqu'à 10 ans, puis 1/3 de mois au-delà de 10 ans. Salaire de référence : moyenne la plus favorable des 12 ou 3 derniers mois." },
      { title: "Travail posté & Pause casse-croûte", tag: "Usine Séez · Art. 6.8", text: "En travail posté (2x8 / 3x8 sur lignes d'embouteillage), lorsque l'horaire ininterrompu dépasse 6 heures, le personnel bénéficie d'un temps de pause casse-croûte rémunéré d'au moins 20 minutes inclus dans le temps de travail." },
      { title: "Cycles & Saisonnalité Eaux Minérales", tag: "Temps de travail", text: "Aménagement possible sur cycle de 8 semaines (contingent 90 h/an en cycle, sinon 220 h/an) pour absorber les pics estivaux et la saison hivernale des stations de Haute-Tarentaise." },
      { title: "Arrêt maladie & Prévoyance", tag: "Protection sociale", text: "Dès 1 an d'ancienneté, maintien de salaire après un délai de carence de 5 jours en maladie non professionnelle (complément employeur 90 % puis 85 % selon barème IDCC 1513 et prévoyance)." },
      { title: "Force de vente CHR / GMS & Entreprise à mission", tag: "Bonneval Waters", text: "Gammes Bonneval, Joséphine et Roche Claire : veiller à l'objectivité des objectifs CRM/sell-out, au règlement des primes variables en cas de rupture et au respect de la charte qualité IFS." }
    ];

    const NEGO_SCENARIOS = {
      rc: {
        batna: "Maintien d'une collaboration en perte d'alignement ou engagement d'une procédure unilatérale incertaine (aléa prud'homal + coût de remplacement en Haute-Tarentaise ou sur secteur commercial).",
        zopa: "Plancher légal/conventionnel IDCC 1513 (art. 3.12 : 1/4 mois/an ≤ 10 ans, 1/3 > 10 ans) jusqu'au plafond mandat validé par la Direction.",
        leviers: "Calendrier de sortie adapté à la saisonnalité (pics été / stations d'hiver), dispense d'activité rémunérée, portabilité mutuelle/prévoyance, restitution encadrée du véhicule/matériel.",
        sequence: "1. Poser un cadre factuel bienveillant · 2. Explorer les attentes du collaborateur · 3. Présenter le calendrier (15 j calendaires rétractation + 15 j ouvrables DREETS) · 4. Formaliser."
      },
      transaction: {
        batna: "Contentieux prud'homal (barème Macron selon ancienneté + rappels éventuels de primes variables CHR/GD, heures supplémentaires ou frais de déplacement).",
        zopa: "Entre le risque minimal estimé et l'enveloppe maximale autorisée par la Direction, en contrepartie d'un désistement d'instance et d'action.",
        leviers: "Solde clair des commissions / primes sur objectifs en cours, clause de confidentialité réciproque, rédaction apaisée de l'objet du différend.",
        sequence: "Règle d'or : la transaction ne peut être signée qu'APRÈS la réception de la lettre de licenciement notifiée, avec concessions réciproques réelles."
      },
      commercial: {
        batna: "Blocage sur l'évolution du portefeuille CHR / Grande Distribution ou refus de modification d'un élément contractuel (rémunération variable, secteur géographique).",
        zopa: "Ajustement progressif des objectifs semestriels, accompagnement terrain, prime d'atteinte intermédiaire ou aménagement de sectorisation.",
        leviers: "Moyens marketing/PLV Bonneval, véhicule de fonction, télétravail / organisation des tournées, formation commerciale.",
        sequence: "1. Partager les données objectives CRM/sell-out · 2. Identifier les freins terrain · 3. Formaliser un plan d'action écrit daté ou un avenant."
      },
      cse: {
        batna: "Tension sociale ou blocage sur l'organisation des équipes de production/logistique de Séez ou les rythmes saisonniers.",
        zopa: "Visibilité anticipée sur les cycles de 8 semaines, respect strict des pauses casse-croûte (20 min > 6 h) et des engagements d'entreprise à mission.",
        leviers: "Information claire en amont, suivi des indicateurs sécurité/qualité IFS, concertation sur les plannings haute saison.",
        sequence: "1. Présenter les faits objectifs et le cadre IDCC 1513 · 2. Répondre point par point aux questions des élus · 3. Consigner fidèlement les échanges."
      }
    };

    // ==================== GESTION DE LA BASE LOCALE MULTI-COLLABORATEURS ====================
    const DEFAULT_CASES = [
      {
        id: "case_bw_1",
        alias: "Collaborateur A",
        role: "Responsable Secteur CHR / GMS · Force de vente",
        idcc: "Cadres Eaux Embouteillées (IDCC 1513 · Niveaux VI à VII)",
        motif: "Insuffisance professionnelle",
        seniority: "2 ans et 6 mois · Secteur Rhône-Alpes / Savoie",
        status: "En cours",
        updatedAt: "Aujourd'hui",
        docs: [
          {
            id: "d1",
            type: "Fait chronologique",
            date: new Date(Date.now() - 8 * 86400000).toISOString().slice(0, 10),
            title: "Écart persistant sur le référencement CHR / GMS et reporting CRM",
            content: "Constat sur les deux derniers trimestres d'un taux de prospection inférieur de 35 % aux objectifs fixés sur les gammes Bonneval et Joséphine malgré deux points d'accompagnement managériaux écrits."
          },
          {
            id: "d2",
            type: "Fiche de poste",
            date: new Date(Date.now() - 180 * 86400000).toISOString().slice(0, 10),
            title: "Fiche de poste Responsable Secteur Commercial",
            content: "Prospection et développement des réseaux CHR, GMS et Bio, mise en avant des eaux minérales Bonneval / Joséphine / Roche Claire et saisie hebdomadaire du CRM."
          }
        ],
        chat: [
          {
            role: "assistant",
            text: "Dossier Collaborateur A prêt (IDCC 1513 · Cadre). Préavis conventionnel de 3 mois (art. 3.11) et 2 h/jour pour recherche d'emploi. Veillez à bien appuyer l'insuffisance sur des éléments chiffrés objectifs (CRM / sell-out) et l'accompagnement réalisé."
          }
        ],
        customLetter: ""
      },
      {
        id: "case_bw_2",
        alias: "Collaborateur B",
        role: "Conducteur de ligne embouteillage · Usine de Séez",
        idcc: "Ouvriers / Employés Eaux Embouteillées (IDCC 1513 · Niveaux I à III)",
        motif: "Licenciement disciplinaire (faute réelle et sérieuse)",
        seniority: "3 ans · Équipe postée 2x8 · Séez",
        status: "Convocation envoyée",
        updatedAt: "Hier",
        docs: [
          {
            id: "d3",
            type: "Preuve / Mail / CRM / Qualité",
            date: new Date(Date.now() - 12 * 86400000).toISOString().slice(0, 10),
            title: "Non-respect répété des contrôles qualité IFS en fin de poste",
            content: "Omission de deux relevés obligatoires de traçabilité lot et contrôle bouchonnage sur la ligne verre/PET de Séez malgré un premier rappel écrit le mois précédent."
          }
        ],
        chat: [
          {
            role: "assistant",
            text: "Pour un Ouvrier/Employé IDCC 1513 avec ≥ 2 ans d'ancienneté, le préavis hors faute grave est de 2 mois (art. 3.11). Les faits datent de 12 jours : le délai disciplinaire de 2 mois (art. L. 1332-4) est respecté."
          }
        ],
        customLetter: ""
      },
      {
        id: "case_bw_3",
        alias: "Collaborateur C",
        role: "Cariste / Préparateur logistique · Entrepôt Séez",
        idcc: "Ouvriers / Employés Eaux Embouteillées (IDCC 1513 · Niveaux I à III)",
        motif: "Inaptitude non professionnelle",
        seniority: "4 ans · Logistique & Expéditions Séez",
        status: "En cours",
        updatedAt: "Il y a 2 jours",
        docs: [
          {
            id: "d4",
            type: "Avis médical / CSE",
            date: new Date(Date.now() - 6 * 86400000).toISOString().slice(0, 10),
            title: "Avis d'inaptitude du médecin du travail avec restriction port de charges",
            content: "Inapte au poste de préparateur de commandes / manutention palettes > 10 kg. Étude de reclassement en cours sur poste administratif / contrôle qualité à Séez."
          }
        ],
        chat: [
          {
            role: "assistant",
            text: "Attention au délai impératif d'1 mois à compter de l'avis d'inaptitude (art. L. 1226-4) : à défaut de reclassement ou de licenciement dans ce délai, le salaire doit être repris. Pensez à consulter le CSE avant toute proposition."
          }
        ],
        customLetter: ""
      }
    ];

    let cases = loadCases();
    let activeCaseId = cases[0]?.id || null;
    let detailMode = "allege";

    function loadCases() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length > 0) return parsed;
        }
      } catch (e) {}
      return JSON.parse(JSON.stringify(DEFAULT_CASES));
    }

    function saveCases() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(cases));
      } catch (e) {}
      const badge = document.getElementById("cases-count-badge");
      if (badge) badge.textContent = String(cases.length);
    }

    function getActiveCase() {
      return cases.find((c) => c.id === activeCaseId) || cases[0];
    }

    function touchCase(c) {
      const now = new Date();
      c.updatedAt = now.toLocaleDateString("fr-FR") + " " + now.toLocaleTimeString("fr-FR", { hour: "2-digit", minute: "2-digit" });
      saveCases();
    }

    // ==================== RGPD & SÉCURITÉ ====================
    function checkRGPD(text) {
      if (!text) return;
      const emailRegex = /[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/;
      const nirRegex = /\b[12]\s?\d{2}\s?\d{2}\s?\d{2}\s?\d{3}\s?\d{3}\s?\d{2}\b/;
      const civiliteRegex = /\b(Monsieur|Madame|M\.|Mme)\s+[A-ZÉÈÊÀÂÎÔÛÇ][a-zéèêàâîôûç]{2,}/;

      let reason = "";
      if (nirRegex.test(text)) reason = "Numéro de sécurité sociale (NIR) repéré.";
      else if (emailRegex.test(text)) reason = "Adresse e-mail nominative repérée.";
      else if (civiliteRegex.test(text)) reason = "Nom propre précédé d'une civilité repéré.";

      if (reason) {
        const banner = document.getElementById("rgpd-banner");
        const detail = document.getElementById("rgpd-detail");
        if (detail) detail.textContent = reason + " Remplacez par un alias (ex. Collaborateur A).";
        if (banner) banner.classList.remove("hidden");
      }
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    async function copyTextSafely(text) {
      try {
        if (navigator.clipboard && window.isSecureContext) {
          await navigator.clipboard.writeText(text);
          return true;
        }
      } catch (e) {}
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.position = "fixed";
      ta.style.left = "-9999px";
      document.body.appendChild(ta);
      ta.select();
      let ok = false;
      try {
        ok = document.execCommand("copy");
      } catch (e) {}
      document.body.removeChild(ta);
      return ok;
    }

    // ==================== NETTOYEUR DE DICTÉE VOCALE HUMAINE ====================
    function sanitizeHumanSpeechText(rawText) {
      if (!rawText) return "";
      let text = String(rawText).replace(/\s+/g, " ").trim();

      const fillerPatterns = [
        /\b(euh+|heu+|hum+|ben|bah|bon ben|bon bah|en fait|du coup|voilà|voila|genre|tu vois|vous voyez|comment dire|si tu veux|si vous voulez|on va dire|en gros|bref|quoi)\b[,;:.!?]*/gi,
        /^(alors|donc|bon|et donc|et bien|eh bien)\s+/i
      ];
      fillerPatterns.forEach((rx) => {
        text = text.replace(rx, " ");
      });

      text = text.replace(/\b([a-zàâäéèêëïîôöùûüç]{2,})\s+\1\b/gi, "$1");

      const acronyms = [
        [/\bi\s*d\s*c\s*c\b/gi, "IDCC"],
        [/\bi\s*f\s*s\b/gi, "IFS"],
        [/\bc\s*h\s*r\b/gi, "CHR"],
        [/\bg\s*d\b/gi, "GD"],
        [/\bc\s*r\s*m\b/gi, "CRM"],
        [/\be\s*p\s*i\b/gi, "EPI"],
        [/\bc\s*s\s*e\b/gi, "CSE"],
        [/\ba\s*t\s*\/?\s*m\s*p\b/gi, "AT/MP"],
        [/\bc\s*d\s*i\b/gi, "CDI"],
        [/\bc\s*d\s*d\b/gi, "CDD"],
        [/\bl\s*r\s*a\s*r\b/gi, "LRAR"],
        [/\bv\s*r\s*p\b/gi, "VRP"]
      ];
      acronyms.forEach(([rx, rep]) => {
        text = text.replace(rx, rep);
      });

      text = text
        .replace(/\s+([,.;:!?])/g, "$1")
        .replace(/([,.;:!?]){2,}/g, "$1")
        .replace(/\s+/g, " ")
        .trim();

      if (text.length > 0) {
        text = text.charAt(0).toUpperCase() + text.slice(1);
        if (!/[.!?]$/.test(text)) {
          text += ".";
        }
      }
      return text;
    }

    // ==================== RENDU DES VUES ====================
    function switchTab(tabName) {
      ["dossier", "historique", "negociation", "reperes"].forEach((name) => {
        const el = document.getElementById("view-" + name);
        if (el) el.classList.toggle("hidden", name !== tabName);
      });
      document.querySelectorAll(".nav-tab").forEach((btn) => {
        const isCurrent = btn.getAttribute("data-nav") === tabName;
        btn.className = isCurrent
          ? "nav-tab rounded-lg bg-sky-950 px-3 py-1.5 text-xs font-semibold text-white"
          : "nav-tab rounded-lg px-3 py-1.5 text-xs font-semibold text-slate-600 hover:bg-slate-200/70";
      });
      if (tabName === "historique") renderHistory();
      if (tabName === "negociation") renderNego();
      if (tabName === "reperes") renderGlossary();
    }

    function renderTopSwitcher() {
      const sel = document.getElementById("top-case-switcher");
      if (!sel) return;
      sel.innerHTML = cases
        .map(
          (c) =>
            `<option value="${escapeHtml(c.id)}" ${c.id === activeCaseId ? "selected" : ""}>${escapeHtml(c.alias)} — ${escapeHtml(c.motif)} (${escapeHtml(c.status)})</option>`
        )
        .join("");
      const badge = document.getElementById("cases-count-badge");
      if (badge) badge.textContent = String(cases.length);
    }

    function renderActiveCase() {
      const c = getActiveCase();
      if (!c) return;
      activeCaseId = c.id;
      renderTopSwitcher();

      document.getElementById("active-case-alias").textContent = c.alias;
      document.getElementById("active-case-subtitle").textContent = `${c.role || "Poste à préciser"} · ${c.idcc}`;
      document.getElementById("active-case-updated").textContent = c.updatedAt ? `Mis à jour : ${c.updatedAt}` : "";

      const statusBadge = document.getElementById("active-case-status-badge");
      statusBadge.textContent = c.status;
      statusBadge.className =
        c.status === "Clôturé"
          ? "rounded-full bg-emerald-100 px-2.5 py-0.5 text-[11px] font-bold text-emerald-900"
          : "rounded-full bg-sky-100 px-2.5 py-0.5 text-[11px] font-bold text-sky-900";

      document.getElementById("case-status-select").value = c.status;
      document.getElementById("case-motif").value = c.motif;
      document.getElementById("case-idcc").value = c.idcc;
      document.getElementById("case-seniority").value = c.seniority || "";

      const docsList = document.getElementById("docs-list");
      if (!c.docs || c.docs.length === 0) {
        docsList.innerHTML = `<p class="rounded-xl border border-dashed border-slate-300 p-3 text-center text-xs text-slate-500">Aucun fait ou document enregistré pour ce collaborateur. Ajoutez-en un ci-dessus ou importez un PDF / fichier.</p>`;
      } else {
        docsList.innerHTML = c.docs
          .map(
            (d) => `
          <div class="flex items-start justify-between gap-3 rounded-xl border border-slate-200 bg-white p-3">
            <div class="min-w-0 flex-1">
              <div class="flex flex-wrap items-center gap-2">
                <span class="rounded bg-sky-100 px-2 py-0.5 text-[10px] font-bold text-sky-900">${escapeHtml(d.type)}</span>
                ${d.date ? `<span class="text-[11px] font-semibold text-slate-500">${escapeHtml(d.date)}</span>` : ""}
                <span class="text-xs font-bold text-slate-900">${escapeHtml(d.title)}</span>
              </div>
              <p class="mt-1 text-xs text-slate-700">${escapeHtml(d.content)}</p>
            </div>
            <button type="button" data-del-doc="${escapeHtml(d.id)}" class="shrink-0 rounded-lg px-2 py-1 text-[11px] font-semibold text-slate-400 hover:bg-rose-50 hover:text-rose-700">Retirer</button>
          </div>`
          )
          .join("");

        docsList.querySelectorAll("[data-del-doc]").forEach((btn) => {
          btn.addEventListener("click", () => {
            const docId = btn.getAttribute("data-del-doc");
            c.docs = c.docs.filter((item) => item.id !== docId);
            touchCase(c);
            renderActiveCase();
          });
        });
      }

      renderDiagnostic(c);
      renderCaseChat(c);

      const rule = MOTIF_RULES[c.motif] || MOTIF_RULES["Licenciement disciplinaire (faute réelle et sérieuse)"];
      const tplSel = document.getElementById("letter-template-select");
      if (!c.customLetter) {
        tplSel.value = rule.defaultLetter;
        document.getElementById("letter-editor").value = buildLetterTemplate(c, tplSel.value);
      } else {
        document.getElementById("letter-editor").value = c.customLetter;
      }
    }

    function renderDiagnostic(c) {
      const rule = MOTIF_RULES[c.motif] || MOTIF_RULES["Licenciement disciplinaire (faute réelle et sérieuse)"];
      const idccNote = IDCC_PREAVIS_INFO[c.idcc] || "";
      const out = document.getElementById("diagnostic-output");

      let prescriptionAlert = "";
      const isDisciplinaire = c.motif.toLowerCase().includes("faute") || c.motif.toLowerCase().includes("disciplinaire");
      if (isDisciplinaire && c.docs && c.docs.length > 0) {
        const now = Date.now();
        const oldFact = c.docs.find((d) => {
          if (!d.date || d.type === "Fiche de poste") return false;
          const parsedTs = new Date(d.date).getTime();
          if (isNaN(parsedTs)) return false;
          const diffDays = (now - parsedTs) / 86400000;
          return diffDays > 60;
        });
        if (oldFact) {
          prescriptionAlert = `
            <div class="rounded-xl border border-rose-300 bg-rose-50 p-3 text-rose-950">
              <strong>Alerte délai 2 mois (art. L. 1332-4) :</strong> la pièce « ${escapeHtml(oldFact.title)} » est datée du ${escapeHtml(oldFact.date)} (&gt; 60 jours). Vérifiez la date exacte à laquelle la direction en a eu connaissance complète.
            </div>`;
        }
      }

      const hasJobDesc = (c.docs || []).some((d) => d.type === "Fiche de poste");
      const jobDescTip = hasJobDesc
        ? `<span class="font-semibold text-emerald-700">Fiche de poste jointe au dossier :</span> pensez à rattacher précisément les faits reprochés aux missions listées.`
        : `<span class="font-semibold text-sky-800">Conseil dossier :</span> ajoutez les missions clés de la fiche de poste à l'Étape 1 pour verrouiller le périmètre contractuel.`;

      if (detailMode === "allege") {
        out.innerHTML = `
          ${prescriptionAlert}
          <div class="grid grid-cols-1 gap-2.5 sm:grid-cols-2">
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="text-[11px] font-bold uppercase text-sky-800">1. Délai d'engagement</div>
              <p class="mt-1 text-slate-800">${escapeHtml(rule.delaiEngagement)}</p>
            </div>
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="text-[11px] font-bold uppercase text-sky-800">2. Convocation &amp; Entretien</div>
              <p class="mt-1 text-slate-800">${escapeHtml(rule.convocation)}</p>
            </div>
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="text-[11px] font-bold uppercase text-sky-800">3. Notification</div>
              <p class="mt-1 text-slate-800">${escapeHtml(rule.notification)}</p>
            </div>
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="text-[11px] font-bold uppercase text-sky-800">4. Préavis &amp; Indemnités (IDCC 1513)</div>
              <p class="mt-1 text-slate-800">${escapeHtml(rule.indemnites)}</p>
            </div>
          </div>
          <div class="rounded-xl border border-sky-200 bg-sky-50/70 p-3 text-slate-800">
            <strong>Point de vigilance Bonneval Waters :</strong> ${escapeHtml(rule.vigilance)}<br/>
            <span class="mt-1 inline-block">${jobDescTip}</span>
          </div>
        `;
      } else {
        out.innerHTML = `
          ${prescriptionAlert}
          <div class="space-y-2.5">
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="font-bold text-slate-900">Cadre conventionnel (${escapeHtml(c.idcc)})</div>
              <p class="mt-1">${escapeHtml(idccNote)}</p>
            </div>
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="font-bold text-slate-900">Chronologie procédurale impérative</div>
              <ul class="mt-1 list-disc space-y-1 pl-4">
                <li><strong>Engagement :</strong> ${escapeHtml(rule.delaiEngagement)}</li>
                <li><strong>Convocation :</strong> ${escapeHtml(rule.convocation)}</li>
                <li><strong>Notification :</strong> ${escapeHtml(rule.notification)}</li>
              </ul>
            </div>
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
              <div class="font-bold text-slate-900">Conséquences financières &amp; indemnitaires</div>
              <p class="mt-1">${escapeHtml(rule.indemnites)}</p>
            </div>
            <div class="rounded-xl border border-sky-200 bg-sky-50/70 p-3">
              <div class="font-bold text-sky-950">Risque prud'homal &amp; Fiche de poste</div>
              <p class="mt-1">${escapeHtml(rule.vigilance)}</p>
              <p class="mt-1">${jobDescTip}</p>
            </div>
          </div>
        `;
      }
    }

    function renderCaseChat(c) {
      const feed = document.getElementById("case-chat-feed");
      const msgs = c.chat || [];
      feed.innerHTML = msgs
        .map((m) =>
          m.role === "user"
            ? `<div class="ml-6 rounded-xl bg-sky-950 px-3 py-2 text-white">${escapeHtml(m.text)}</div>`
            : `<div class="mr-4 rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-slate-800">${escapeHtml(m.text)}</div>`
        )
        .join("");
      feed.scrollTop = feed.scrollHeight;
    }

    function generateCopilotReply(c, question) {
      const q = question.toLowerCase();
      const rule = MOTIF_RULES[c.motif] || MOTIF_RULES["Licenciement disciplinaire (faute réelle et sérieuse)"];
      const idccNote = IDCC_PREAVIS_INFO[c.idcc] || "";
      const factsCount = (c.docs || []).length;

      if (q.includes("délai") || q.includes("delai") || q.includes("convoc") || q.includes("quand")) {
        return `Pour ${c.alias} (${c.motif}) : ${rule.delaiEngagement} ${rule.convocation} ${rule.notification}`;
      }
      if (q.includes("préavis") || q.includes("preavis") || q.includes("indemnit") || q.includes("combien") || q.includes("1513")) {
        return `Sous ${c.idcc} : ${idccNote} Règle du motif : ${rule.indemnites}`;
      }
      if (q.includes("fiche de poste") || q.includes("preuve") || q.includes("risque") || q.includes("prud")) {
        return `Vous avez actuellement ${factsCount} élément(s) dans le dossier de ${c.alias}. ${rule.vigilance} Assurez-vous que chaque fait soit daté, vérifiable et relié aux missions attendues.`;
      }
      if (q.includes("inaptitude") || q.includes("reclassement") || q.includes("cse")) {
        return `En cas d'inaptitude : respectez le délai d'1 mois après l'avis du médecin du travail (reprise du salaire au-delà), consultez le CSE avant toute proposition de reclassement sur le site de Séez ou le siège. Si origine AT/MP : indemnité spéciale doublée (art. L. 1226-14).`;
      }
      if (q.includes("pause") || q.includes("posté") || q.includes("poste") || q.includes("usine") || q.includes("maladie")) {
        return `Repères IDCC 1513 (embouteillage) : pause casse-croûte rémunérée de 20 min minimum dès que l'horaire continu posté dépasse 6 h (art. 6.8). En arrêt maladie (≥ 1 an d'ancienneté), carence de 5 jours puis complément employeur selon barème conventionnel.`;
      }
      return `Analyse pour ${c.alias} (${c.motif} · ${c.idcc}) : ${rule.vigilance} ${idccNote}`;
    }

    function buildLetterTemplate(c, tplType) {
      const factsLines =
        c.docs && c.docs.length > 0
          ? c.docs.map((d) => `- [${d.date || "Date à préciser"}] ${d.title} : ${d.content}`).join("\n")
          : "- [Date] Décrire précisément les faits objectifs constatés...";

      if (tplType === "convocation" || tplType === "convocation_map") {
        const mapClause =
          tplType === "convocation_map"
            ? "\nCompte tenu de la gravité des faits qui vous sont reprochés et de l'impossibilité de vous maintenir à votre poste pendant la durée de la procédure, nous vous notifions par la présente votre mise à pied à titre conservatoire à effet immédiat, dans l'attente de la décision à intervenir.\n"
            : "";
        return `OBJET : Convocation à un entretien préalable à une éventuelle sanction pouvant aller jusqu'au licenciement
Lettre recommandée avec avis de réception (ou remise en main propre contre décharge)

${c.alias},

Nous vous informons que nous sommes amenés à envisager à votre égard une mesure de licenciement.

En application de l'article L. 1232-2 du Code du travail, nous vous prions de bien vouloir vous présenter le [DATE — minimum 5 jours ouvrables pleins après présentation/remise] à [HEURE] à [ADRESSE — Site de Séez / Siège Bonneval Waters], pour un entretien préalable avec [NOM ET FONCTION DU REPRÉSENTANT EMPLOYEUR].
${mapClause}
Lors de cet entretien, vous pourrez vous faire assister par une personne de votre choix appartenant au personnel de l'entreprise ou, en l'absence d'institutions représentatives du personnel, par un conseiller du salarié inscrit sur la liste départementale consultable à la mairie de [VILLE] ou auprès de la DREETS.

Veuillez agréer, ${c.alias}, l'expression de nos salutations distinguées.

Pour Bonneval Waters
[Nom et qualité du signataire]`;
      }

      if (tplType === "licenciement_simple" || tplType === "licenciement_grave") {
        const isGrave = tplType === "licenciement_grave";
        const suiteText = isGrave
          ? `Compte tenu de la gravité de ces manquements, votre maintien dans l'entreprise s'avère impossible, y compris pendant la durée du préavis. Votre licenciement pour faute grave prend donc effet immédiatement à la date d'envoi de la présente lettre, sans préavis ni indemnité de licenciement${c.motif.includes("grave") ? " (la période de mise à pied conservatoire ne donnant pas lieu à rémunération)" : ""}.`
          : `Ces faits constituent une cause réelle et sérieuse de licenciement. Conformément à la convention collective nationale des activités de production des eaux embouteillées et boissons rafraîchissantes (IDCC 1513, art. 3.11), vous bénéficierez d'un préavis de [1 MOIS / 2 MOIS / 3 MOIS] à compter de la première présentation de cette lettre.`;

        return `OBJET : Notification de licenciement${isGrave ? " pour faute grave" : ""}
Lettre recommandée avec avis de réception

${c.alias},

À la suite de notre entretien préalable du [DATE DE L'ENTRETIEN], nous vous notifions par la présente votre licenciement${isGrave ? " pour faute grave" : ""}, motivé par les faits suivants :

${factsLines}

Vos explications recueillies lors de l'entretien ne nous ont pas permis de modifier notre appréciation de la situation.

${suiteText}

Vos documents de fin de contrat (certificat de travail, attestation France Travail, reçu pour solde de tout compte) ainsi que les sommes vous restant dues seront tenus à votre disposition au terme de votre contrat.

Veuillez agréer, ${c.alias}, l'expression de nos salutations distinguées.

Pour Bonneval Waters
[Nom et qualité du signataire]`;
      }

      if (tplType === "licenciement_insuffisance") {
        return `OBJET : Notification de licenciement pour insuffisance professionnelle
Lettre recommandée avec avis de réception

${c.alias},

À la suite de notre entretien préalable du [DATE DE L'ENTRETIEN], nous vous notifions par la présente votre licenciement pour insuffisance professionnelle.

En votre qualité de [${c.role || "Poste"}] (${c.idcc}) et au regard des missions définies dans votre fiche de poste, nous avons constaté les éléments objectifs et répétés suivants :

${factsLines}

Malgré nos échanges, les moyens mis à votre disposition et l'accompagnement proposé, ces difficultés persistent et nuisent au bon fonctionnement de l'activité.

Conformément à la convention collective nationale des eaux embouteillées et boissons rafraîchissantes (IDCC 1513, art. 3.11), votre préavis d'une durée de [1 MOIS / 2 MOIS / 3 MOIS] débutera à la date de première présentation de la présente lettre.

Vos documents de fin de contrat (certificat de travail, attestation France Travail, reçu pour solde de tout compte) seront tenus à votre disposition au terme de votre contrat.

Veuillez agréer, ${c.alias}, l'expression de nos salutations distinguées.

Pour Bonneval Waters
[Nom et qualité du signataire]`;
      }

      if (tplType === "licenciement_inaptitude") {
        const isAtMp = c.motif.includes("AT/MP");
        return `OBJET : Notification de licenciement pour inaptitude médicale et impossibilité de reclassement
Lettre recommandée avec avis de réception

${c.alias},

À la suite de l'avis d'inaptitude rendu par le médecin du travail le [DATE DE L'AVIS D'INAPTITUDE], nous avons procédé à une recherche loyale et sérieuse de reclassement au sein de Bonneval Waters (site de Séez et fonctions support/commerciales), conformément aux préconisations médicales${isAtMp ? " et après consultation du CSE en date du [DATE AVIS CSE]" : ""}.

Aucun poste compatible avec les conclusions du médecin du travail n'ayant pu être identifié (et après vous avoir notifié par écrit les motifs s'opposant à votre reclassement le [DATE]), nous sommes contraints de vous notifier par la présente votre licenciement pour inaptitude et impossibilité de reclassement.

Votre contrat prend fin dès la date d'envoi de cette lettre${isAtMp ? ". Conformément à l'article L. 1226-14 du Code du travail (origine professionnelle), vous percevrez l'indemnité spéciale de licenciement ainsi que l'indemnité compensatrice égale à l'indemnité compensatrice de préavis." : ", sans préavis rémunéré, avec versement de votre indemnité conventionnelle de licenciement (IDCC 1513, art. 3.12)."}

Veuillez agréer, ${c.alias}, l'expression de nos salutations distinguées.

Pour Bonneval Waters
[Nom et qualité du signataire]`;
      }

      if (tplType === "rupture_essai") {
        return `OBJET : Notification de fin de période d'essai à l'initiative de l'employeur
Lettre remise en main propre contre décharge (ou LRAR)

${c.alias},

Vous avez été engagé(e) au sein de Bonneval Waters à compter du [DATE D'EMBAUCHE] en qualité de [${c.role || "Poste"}] (${c.idcc}), avec une période d'essai de [DURÉE].

Nous vous informons par la présente que nous mettons fin à votre période d'essai, laquelle cessera de produire effet le [DATE DE FIN APRÈS DÉLAI DE PRÉVENANCE : 24 h (< 8 j), 48 h (8 j à 1 mois), 2 sem. (1 à 3 mois) ou 1 mois (> 3 mois)], conformément au délai de prévenance applicable.

Vos documents de fin de contrat et votre solde de tout compte vous seront remis à cette date.

Veuillez agréer, ${c.alias}, l'expression de nos salutations distinguées.

Pour Bonneval Waters
[Nom et qualité du signataire]`;
      }

      return `NOTE DE SYNTHÈSE RH (ANONYMISÉE) — BONNEVAL WATERS — ${c.alias}
Poste & Pôle : ${c.role || "À préciser"}
Convention : ${c.idcc} | Ancienneté : ${c.seniority || "À préciser"}
Motif envisagé : ${c.motif} | Statut : ${c.status}

1. FAITS & PIÈCES DU DOSSIER :
${factsLines}

2. POINTS DE CONTRÔLE JURIDIQUES (IDCC 1513) :
- Engagement : ${(MOTIF_RULES[c.motif] || {}).delaiEngagement || ""}
- Procédure : ${(MOTIF_RULES[c.motif] || {}).convocation || ""}
- Vigilance : ${(MOTIF_RULES[c.motif] || {}).vigilance || ""}

3. QUESTIONS POUR VALIDATION AVOCAT / DIRECTION :
- Confirmation de la qualification juridique retenue au vu des pièces jointes.
- Validation du calendrier de convocation et du chiffrage préavis / indemnités IDCC 1513.`;
    }

    // ==================== VUES SECONDAIRES (HISTORIQUE, NÉGO, REPÈRES) ====================
    function renderHistory() {
      const q = (document.getElementById("history-search")?.value || "").toLowerCase();
      const filtered = cases.filter(
        (c) =>
          c.alias.toLowerCase().includes(q) ||
          (c.role || "").toLowerCase().includes(q) ||
          c.motif.toLowerCase().includes(q) ||
          c.idcc.toLowerCase().includes(q)
      );
      const grid = document.getElementById("history-grid");
      grid.innerHTML = filtered
        .map(
          (c) => `
        <div class="flex flex-col justify-between rounded-2xl border ${c.id === activeCaseId ? "border-sky-400 bg-sky-50/30" : "border-slate-200 bg-white"} p-4 shadow-sm">
          <div>
            <div class="flex items-center justify-between gap-2">
              <span class="text-sm font-extrabold text-slate-900">${escapeHtml(c.alias)}</span>
              <span class="rounded-full bg-slate-100 px-2.5 py-0.5 text-[11px] font-bold text-slate-700">${escapeHtml(c.status)}</span>
            </div>
            <p class="mt-1 text-xs font-medium text-slate-600">${escapeHtml(c.role || "Poste non précisé")} · ${escapeHtml(c.idcc)}</p>
            <p class="mt-2 inline-block rounded-lg bg-sky-100/80 px-2.5 py-1 text-xs font-semibold text-sky-950">${escapeHtml(c.motif)}</p>
            <p class="mt-2 text-[11px] text-slate-500">${(c.docs || []).length} fait(s)/pièce(s) · Mis à jour : ${escapeHtml(c.updatedAt || "—")}</p>
          </div>
          <div class="mt-4 flex items-center justify-between border-t border-slate-100 pt-3">
            <button type="button" data-open-case="${escapeHtml(c.id)}" class="rounded-xl bg-sky-950 px-3.5 py-1.5 text-xs font-bold text-white hover:bg-sky-900">
              Ouvrir le dossier
            </button>
            ${
              cases.length > 1
                ? `<button type="button" data-delete-case="${escapeHtml(c.id)}" class="rounded-lg px-2.5 py-1 text-xs font-semibold text-slate-400 hover:bg-rose-50 hover:text-rose-700">Supprimer</button>`
                : ""
            }
          </div>
        </div>`
        )
        .join("");

      grid.querySelectorAll("[data-open-case]").forEach((btn) => {
        btn.addEventListener("click", () => {
          activeCaseId = btn.getAttribute("data-open-case");
          renderActiveCase();
          switchTab("dossier");
        });
      });

      grid.querySelectorAll("[data-delete-case]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const targetId = btn.getAttribute("data-delete-case");
          cases = cases.filter((item) => item.id !== targetId);
          if (activeCaseId === targetId) activeCaseId = cases[0]?.id || null;
          saveCases();
          renderTopSwitcher();
          renderHistory();
        });
      });
    }

    function renderNego() {
      const key = document.getElementById("nego-scenario")?.value || "rc";
      const data = NEGO_SCENARIOS[key];
      document.getElementById("nego-content").innerHTML = `
        <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
          <div class="text-xs font-extrabold uppercase tracking-wider text-rose-800">1. BATNA (Alternative sans accord)</div>
          <p class="mt-1.5 text-xs leading-relaxed text-slate-700">${escapeHtml(data.batna)}</p>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
          <div class="text-xs font-extrabold uppercase tracking-wider text-emerald-800">2. ZOPA (Zone d'accord possible)</div>
          <p class="mt-1.5 text-xs leading-relaxed text-slate-700">${escapeHtml(data.zopa)}</p>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
          <div class="text-xs font-extrabold uppercase tracking-wider text-indigo-800">3. Leviers intégratifs (Contreparties)</div>
          <p class="mt-1.5 text-xs leading-relaxed text-slate-700">${escapeHtml(data.leviers)}</p>
        </div>
        <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
          <div class="text-xs font-extrabold uppercase tracking-wider text-sky-800">4. Séquençage de l'entretien</div>
          <p class="mt-1.5 text-xs leading-relaxed text-slate-700">${escapeHtml(data.sequence)}</p>
        </div>
      `;
    }

    function renderGlossary() {
      const q = (document.getElementById("glossary-search")?.value || "").toLowerCase();
      const items = GLOSSARY_DATA.filter(
        (g) => g.title.toLowerCase().includes(q) || g.tag.toLowerCase().includes(q) || g.text.toLowerCase().includes(q)
      );
      document.getElementById("glossary-grid").innerHTML = items
        .map(
          (g) => `
        <div class="rounded-xl border border-slate-200 bg-slate-50/70 p-4">
          <div class="flex items-center justify-between gap-2">
            <h3 class="text-xs font-bold text-slate-900">${escapeHtml(g.title)}</h3>
            <span class="rounded bg-sky-100 px-2 py-0.5 text-[10px] font-bold text-sky-900">${escapeHtml(g.tag)}</span>
          </div>
          <p class="mt-1.5 text-xs leading-relaxed text-slate-700">${escapeHtml(g.text)}</p>
        </div>`
        )
        .join("");
    }

    // ==================== IMPORT MULTI-FORMATS & SETUP AUTO ====================
    function setupPdfWorker() {
      try {
        if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
          window.pdfjsLib.GlobalWorkerOptions.workerSrc =
            "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
        }
      } catch (e) {}
    }

    async function extractTextFromPdf(arrayBuffer) {
      if (!window.pdfjsLib) {
        throw new Error("Bibliothèque PDF non chargée. Vérifiez votre connexion internet ou collez le texte brut.");
      }
      setupPdfWorker();
      let pdfDoc;
      try {
        pdfDoc = await window.pdfjsLib.getDocument({ data: arrayBuffer }).promise;
      } catch (workerErr) {
        pdfDoc = await window.pdfjsLib.getDocument({ data: arrayBuffer, disableWorker: true }).promise;
      }

      const pagesText = [];
      for (let pageNum = 1; pageNum <= pdfDoc.numPages; pageNum++) {
        const page = await pdfDoc.getPage(pageNum);
        const textContent = await page.getTextContent();
        const rows = {};
        (textContent.items || []).forEach((item) => {
          const str = (item.str || "").trim();
          if (!str) return;
          const y = item.transform ? Math.round(item.transform[5] / 5) * 5 : 0;
          if (!rows[y]) rows[y] = [];
          rows[y].push({ x: item.transform ? item.transform[4] : 0, str });
        });
        const sortedY = Object.keys(rows)
          .map(Number)
          .sort((a, b) => b - a);
        const pageLines = sortedY.map((y) =>
          rows[y]
            .sort((a, b) => a.x - b.x)
            .map((it) => it.str)
            .join(" ")
        );
        pagesText.push(pageLines.join("\n"));
      }

      const fullText = pagesText.join("\n\n").trim();
      if (fullText.replace(/\s+/g, "").length < 15) {
        throw new Error(
          "Ce PDF semble être un document scanné (image sans texte sélectionnable). Copiez-collez son contenu texte ou utilisez un PDF numérique."
        );
      }
      return fullText;
    }

    async function extractTextFromDocx(arrayBuffer) {
      if (window.mammoth && window.mammoth.extractRawText) {
        const result = await window.mammoth.extractRawText({ arrayBuffer });
        if (result && result.value && result.value.trim()) {
          return result.value.trim();
        }
      }
      throw new Error("Impossible d'extraire le texte de ce fichier Word (.docx). Vous pouvez copier-coller son contenu.");
    }

    function cleanEmailOrMarkupText(raw, ext) {
      let text = String(raw || "");
      if (ext === "html" || ext === "htm") {
        const div = document.createElement("div");
        div.innerHTML = text;
        text = div.textContent || div.innerText || "";
      } else if (ext === "rtf") {
        text = text.replace(/\{\\[^{}]+\}|\\[a-z]+\d* ?|[{}]/gi, " ");
      } else if (ext === "eml") {
        const lines = text.split(/\r?\n/);
        const kept = [];
        let inBody = false;
        for (const line of lines) {
          if (!inBody && line.trim() === "") {
            inBody = true;
            continue;
          }
          if (!inBody) {
            if (/^(Date|Subject|Objet)\s*:/i.test(line)) {
              kept.push(line.trim());
            }
          } else {
            if (!/^(--=|Content-Type:|Content-Transfer-Encoding:)/i.test(line.trim())) {
              kept.push(line);
            }
          }
        }
        text = kept.join("\n");
      }
      return text.replace(/\n{3,}/g, "\n\n").trim();
    }

    async function readSingleFileContent(file) {
      const name = file.name || "Document";
      const ext = name.split(".").pop().toLowerCase();
      if (ext === "pdf") {
        const buf = await file.arrayBuffer();
        return await extractTextFromPdf(buf);
      }
      if (ext === "docx") {
        const buf = await file.arrayBuffer();
        return await extractTextFromDocx(buf);
      }
      const rawText = await file.text();
      return cleanEmailOrMarkupText(rawText, ext);
    }

    function detectIsoDateInText(text) {
      if (!text) return "";
      const iso = text.match(/\b(20\d{2})-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])\b/);
      if (iso) return iso[0];
      const fr = text.match(/\b(0?[1-9]|[12]\d|3[01])[\/.-](0?[1-9]|1[0-2])[\/.-](20\d{2})\b/);
      if (fr) {
        const dd = fr[1].padStart(2, "0");
        const mm = fr[2].padStart(2, "0");
        return `${fr[3]}-${mm}-${dd}`;
      }
      return "";
    }

    function analyzeImportedSource(fileName, rawText) {
      const lower = (fileName + "\n" + rawText).toLowerCase();

      let docType = "Preuve / Mail / CRM / Qualité";
      if (/(fiche de poste|missions principales|rattachement hiérarchique|profil du poste|activités principales)/i.test(lower)) {
        docType = "Fiche de poste";
      } else if (/(médecin du travail|avis d'inaptitude|inapte|reclassement|visite de reprise|avis du cse)/i.test(lower)) {
        docType = "Avis médical / CSE";
      } else if (/(objet\s*:|de\s*:|envoyé\s*:|cordialement|mail|courriel|crm|ifs)/i.test(lower)) {
        docType = "Preuve / Mail / CRM / Qualité";
      } else {
        docType = "Fait chronologique";
      }

      let detectedIdcc = "";
      if (/1536|entrepositaire|distributeur boisson/.test(lower)) detectedIdcc = "Distribution / Entrepositaire Boissons (IDCC 1536)";
      else if (/\bvrp\b|voyageur représentant/.test(lower)) detectedIdcc = "Commerciaux CHR / GMS — VRP ou Cadres (IDCC 1513 / ANI 1975)";
      else if (/\bcadre\b|responsable secteur|directeur|chef des ventes|forfait jours/.test(lower)) detectedIdcc = "Cadres Eaux Embouteillées (IDCC 1513 · Niveaux VI à VII)";
      else if (/technicien|agent de maîtrise|qualité|planification/.test(lower)) detectedIdcc = "Techniciens / Agents de maîtrise (IDCC 1513 · Niveaux IV à V)";
      else if (/ouvrier|conducteur de ligne|opérateur|cariste|préparateur|embouteillage|séez|1513/.test(lower)) detectedIdcc = "Ouvriers / Employés Eaux Embouteillées (IDCC 1513 · Niveaux I à III)";

      let detectedMotif = "";
      if (/inaptitude.*(accident du travail|maladie professionnelle|\bat\b|\bmp\b)|l\.?\s*1226-14/i.test(lower)) {
        detectedMotif = "Inaptitude professionnelle (AT/MP)";
      } else if (/inaptitude|avis d'inaptitude|inapte à son poste/i.test(lower)) {
        detectedMotif = "Inaptitude non professionnelle";
      } else if (/faute grave|mise à pied conservatoire|abandon de poste|ifs.*grave|refus d'obéissance|état d'ébriété|vol\b/i.test(lower)) {
        detectedMotif = "Licenciement pour faute grave";
      } else if (/insuffisance professionnelle|insuffisance de résultats|objectifs non atteints|chiffre d'affaires|crm/i.test(lower)) {
        detectedMotif = "Insuffisance professionnelle";
      } else if (/période d'essai|délai de prévenance/i.test(lower)) {
        detectedMotif = "Rupture période d'essai (IDCC 1513)";
      } else if (/rupture conventionnelle|transaction|protocole transactionnel/i.test(lower)) {
        detectedMotif = "Rupture conventionnelle / Transaction";
      }

      let detectedSeniority = "";
      const senMatch = rawText.match(/(\d+\s*ans?(?:\s*et\s*\d+\s*mois)?)/i);
      const roleMatch = rawText.match(/\b(conducteur de ligne|opérateur de fabrication|cariste|préparateur de commandes|responsable secteur|chef des ventes|technicien qualité|approvisionneur)\b/i);
      if (senMatch || roleMatch) {
        detectedSeniority = [senMatch ? senMatch[1] : "", roleMatch ? roleMatch[1] : ""].filter(Boolean).join(" · ");
      }

      const lines = rawText
        .split(/\r?\n/)
        .map((l) => l.trim())
        .filter((l) => l.length > 12);
      const excerpt = lines.slice(0, 6).join(" — ").slice(0, 460) + (rawText.length > 460 ? "..." : "");

      return {
        docType,
        detectedIdcc,
        detectedMotif,
        detectedSeniority,
        date: detectIsoDateInText(rawText) || new Date().toISOString().slice(0, 10),
        title: fileName.replace(/\.[^.]+$/, ""),
        content: excerpt || rawText.slice(0, 400)
      };
    }

    async function handleImportedFiles(fileList) {
      const c = getActiveCase();
      if (!c || !fileList || fileList.length === 0) return;

      const banner = document.getElementById("setup-summary-banner");
      banner.classList.remove("hidden");
      banner.innerHTML = `<span class="font-semibold">Analyse des fichiers en cours...</span>`;

      const importedTitles = [];
      const errors = [];
      let appliedIdcc = "";
      let appliedMotif = "";

      for (const file of Array.from(fileList)) {
        try {
          const text = await readSingleFileContent(file);
          checkRGPD(text);
          const analysis = analyzeImportedSource(file.name, text);

          c.docs.unshift({
            id: "doc_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
            type: analysis.docType,
            date: analysis.date,
            title: analysis.title,
            content: analysis.content
          });

          if (analysis.detectedIdcc) {
            c.idcc = analysis.detectedIdcc;
            appliedIdcc = analysis.detectedIdcc;
          }
          if (analysis.detectedMotif) {
            c.motif = analysis.detectedMotif;
            appliedMotif = analysis.detectedMotif;
          }
          if (analysis.detectedSeniority && !c.seniority) {
            c.seniority = analysis.detectedSeniority;
          }

          importedTitles.push(`${file.name} (${analysis.docType} · ${analysis.date})`);
        } catch (err) {
          errors.push(`${file.name} : ${err.message || "Erreur de lecture"}`);
        }
      }

      if (importedTitles.length > 0) {
        c.customLetter = "";
        touchCase(c);
        renderActiveCase();
      }

      let html = "";
      if (importedTitles.length > 0) {
        html += `<div><strong>${importedTitles.length} document(s) intégré(s) :</strong> ${escapeHtml(importedTitles.join(", "))}</div>`;
        if (appliedIdcc || appliedMotif) {
          html += `<div class="mt-1 text-[11px]">Cadrage mis à jour automatiquement : ${appliedMotif ? `<strong>${escapeHtml(appliedMotif)}</strong>` : ""} ${appliedIdcc ? `· <strong>${escapeHtml(appliedIdcc)}</strong>` : ""}</div>`;
        }
      }
      if (errors.length > 0) {
        html += `<div class="mt-1 rounded-lg bg-rose-100 px-2.5 py-1.5 text-rose-900"><strong>Attention :</strong> ${escapeHtml(errors.join(" | "))}</div>`;
      }
      banner.innerHTML = html;
    }

    // ==================== INITIALISATION DES ÉVÉNEMENTS ====================
    function initApp() {
      document.querySelectorAll(".nav-tab").forEach((btn) => {
        btn.addEventListener("click", () => switchTab(btn.getAttribute("data-nav")));
      });

      document.getElementById("btn-go-history")?.addEventListener("click", () => switchTab("historique"));

      document.getElementById("top-case-switcher")?.addEventListener("change", (e) => {
        activeCaseId = e.target.value;
        renderActiveCase();
        switchTab("dossier");
      });

      const openNewModal = () => {
        document.getElementById("new-case-modal")?.classList.remove("hidden");
        document.getElementById("new-alias")?.focus();
      };
      document.getElementById("btn-new-case-top")?.addEventListener("click", openNewModal);
      document.getElementById("btn-new-case-hist")?.addEventListener("click", openNewModal);
      document.getElementById("btn-close-new-case")?.addEventListener("click", () => {
        document.getElementById("new-case-modal")?.classList.add("hidden");
      });

      document.getElementById("btn-confirm-new-case")?.addEventListener("click", () => {
        const aliasInput = document.getElementById("new-alias");
        const roleInput = document.getElementById("new-role");
        const idccInput = document.getElementById("new-idcc");

        const alias = (aliasInput?.value || "").trim() || `Collaborateur ${String.fromCharCode(65 + cases.length)}`;
        const role = (roleInput?.value || "").trim() || "Poste & Pôle à préciser";
        const idcc = idccInput?.value || "Ouvriers / Employés Eaux Embouteillées (IDCC 1513 · Niveaux I à III)";

        checkRGPD(alias + " " + role);

        const created = {
          id: "case_" + Date.now(),
          alias,
          role,
          idcc,
          motif: "Licenciement disciplinaire (faute réelle et sérieuse)",
          seniority: "",
          status: "En cours",
          updatedAt: "À l'instant",
          docs: [],
          chat: [
            {
              role: "assistant",
              text: `Dossier ${alias} créé (${idcc}). Déposez une fiche de poste / un PDF ou ajoutez les faits datés pour lancer l'analyse IDCC 1513.`
            }
          ],
          customLetter: ""
        };

        cases.unshift(created);
        activeCaseId = created.id;
        saveCases();

        if (aliasInput) aliasInput.value = "";
        if (roleInput) roleInput.value = "";
        document.getElementById("new-case-modal")?.classList.add("hidden");

        renderActiveCase();
        switchTab("dossier");
      });

      document.getElementById("case-status-select")?.addEventListener("change", (e) => {
        const c = getActiveCase();
        c.status = e.target.value;
        touchCase(c);
        renderActiveCase();
      });

      document.getElementById("case-motif")?.addEventListener("change", (e) => {
        const c = getActiveCase();
        c.motif = e.target.value;
        c.customLetter = "";
        touchCase(c);
        renderActiveCase();
      });

      document.getElementById("case-idcc")?.addEventListener("change", (e) => {
        const c = getActiveCase();
        c.idcc = e.target.value;
        c.customLetter = "";
        touchCase(c);
        renderActiveCase();
      });

      document.getElementById("case-seniority")?.addEventListener("input", (e) => {
        const c = getActiveCase();
        c.seniority = e.target.value;
        checkRGPD(c.seniority);
        touchCase(c);
      });

      document.getElementById("doc-file-input")?.addEventListener("change", async (e) => {
        if (e.target.files && e.target.files.length > 0) {
          await handleImportedFiles(e.target.files);
          e.target.value = "";
        }
      });

      const dropzone = document.getElementById("dropzone-project");
      if (dropzone) {
        ["dragenter", "dragover"].forEach((ev) => {
          dropzone.addEventListener(ev, (e) => {
            e.preventDefault();
            e.stopPropagation();
            dropzone.classList.add("border-sky-600", "bg-sky-100/50");
          });
        });
        ["dragleave", "drop"].forEach((ev) => {
          dropzone.addEventListener(ev, (e) => {
            e.preventDefault();
            e.stopPropagation();
            dropzone.classList.remove("border-sky-600", "bg-sky-100/50");
          });
        });
        dropzone.addEventListener("drop", async (e) => {
          if (e.dataTransfer?.files && e.dataTransfer.files.length > 0) {
            await handleImportedFiles(e.dataTransfer.files);
          }
        });
      }

      document.getElementById("btn-toggle-bulk-paste")?.addEventListener("click", () => {
        document.getElementById("bulk-paste-box")?.classList.toggle("hidden");
        document.getElementById("bulk-paste-text")?.focus();
      });

      document.getElementById("btn-cancel-bulk")?.addEventListener("click", () => {
        document.getElementById("bulk-paste-box")?.classList.add("hidden");
      });

      document.getElementById("btn-process-bulk")?.addEventListener("click", () => {
        const ta = document.getElementById("bulk-paste-text");
        const raw = (ta?.value || "").trim();
        if (!raw) return;

        const c = getActiveCase();
        checkRGPD(raw);
        const analysis = analyzeImportedSource("Extrait collé", raw);

        c.docs.unshift({
          id: "doc_" + Date.now(),
          type: analysis.docType,
          date: analysis.date,
          title: analysis.docType === "Fiche de poste" ? "Extrait Fiche de poste collé" : "Échange / Constat collé",
          content: analysis.content
        });

        if (analysis.detectedIdcc) c.idcc = analysis.detectedIdcc;
        if (analysis.detectedMotif) c.motif = analysis.detectedMotif;
        if (analysis.detectedSeniority && !c.seniority) c.seniority = analysis.detectedSeniority;

        c.customLetter = "";
        touchCase(c);

        if (ta) ta.value = "";
        document.getElementById("bulk-paste-box")?.classList.add("hidden");

        const banner = document.getElementById("setup-summary-banner");
        banner.classList.remove("hidden");
        banner.innerHTML = `<strong>Texte analysé et intégré (${escapeHtml(analysis.docType)}) :</strong> le diagnostic IDCC 1513 et le projet de courrier ont été mis à jour.`;

        renderActiveCase();
      });

      document.getElementById("btn-clean-speech")?.addEventListener("click", () => {
        const contentEl = document.getElementById("new-doc-content");
        if (contentEl && contentEl.value.trim()) {
          contentEl.value = sanitizeHumanSpeechText(contentEl.value);
          const st = document.getElementById("voice-status");
          if (st) st.textContent = "Tics de langage supprimés et texte mis en forme.";
        }
      });

      document.getElementById("btn-add-doc")?.addEventListener("click", () => {
        const typeEl = document.getElementById("new-doc-type");
        const dateEl = document.getElementById("new-doc-date");
        const titleEl = document.getElementById("new-doc-title");
        const contentEl = document.getElementById("new-doc-content");

        const rawContent = (contentEl?.value || "").trim();
        const cleanedContent = sanitizeHumanSpeechText(rawContent);
        const title = (titleEl?.value || "").trim() || (cleanedContent ? cleanedContent.slice(0, 48) : "Fait constaté");
        if (!cleanedContent && !titleEl?.value?.trim()) return;

        checkRGPD(title + " " + cleanedContent);

        const c = getActiveCase();
        c.docs.unshift({
          id: "doc_" + Date.now(),
          type: typeEl?.value || "Fait chronologique",
          date: dateEl?.value || new Date().toISOString().slice(0, 10),
          title,
          content: cleanedContent || title
        });
        c.customLetter = "";
        touchCase(c);

        if (titleEl) titleEl.value = "";
        if (contentEl) contentEl.value = "";
        renderActiveCase();
      });

      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      function attachVoiceButton(btnId, targetInputId, labelId) {
        const btn = document.getElementById(btnId);
        if (!btn) return;
        if (!SpeechRecognition) {
          btn.addEventListener("click", () => {
            const st = document.getElementById("voice-status");
            if (st) st.textContent = "Dictée vocale non prise en charge sur ce navigateur (utilisez Chrome ou Edge).";
          });
          return;
        }

        let recognition = null;
        let listening = false;

        btn.addEventListener("click", () => {
          const st = document.getElementById("voice-status");
          const labelEl = labelId ? document.getElementById(labelId) : null;
          const targetEl = document.getElementById(targetInputId);

          if (listening && recognition) {
            recognition.stop();
            return;
          }

          recognition = new SpeechRecognition();
          recognition.lang = "fr-FR";
          recognition.continuous = false;
          recognition.interimResults = true;

          const baseText = (targetEl?.value || "").trim();

          recognition.onstart = () => {
            listening = true;
            btn.classList.add("mic-recording", "border-rose-400", "bg-rose-50");
            if (labelEl) labelEl.textContent = "Écoute en cours... (cliquer pour arrêter)";
            if (st) st.textContent = "Parlez naturellement : les tics oraux (euh, du coup, en fait...) seront nettoyés automatiquement.";
          };

          recognition.onresult = (event) => {
            let transcript = "";
            for (let i = event.resultIndex; i < event.results.length; i++) {
              transcript += event.results[i][0].transcript;
            }
            if (targetEl) {
              targetEl.value = baseText ? `${baseText} ${transcript}` : transcript;
            }
          };

          recognition.onerror = (event) => {
            if (st) st.textContent = `Micro : ${event.error === "not-allowed" ? "autorisation refusée par le navigateur" : event.error}.`;
          };

          recognition.onend = () => {
            listening = false;
            btn.classList.remove("mic-recording", "border-rose-400", "bg-rose-50");
            if (labelEl) labelEl.textContent = "Dicter les faits";
            if (targetEl && targetEl.value.trim()) {
              targetEl.value = sanitizeHumanSpeechText(targetEl.value);
              checkRGPD(targetEl.value);
              if (st) st.textContent = "Dictée transcrite et nettoyée automatiquement.";
            }
          };

          try {
            recognition.start();
          } catch (e) {
            if (st) st.textContent = "Impossible de démarrer le micro.";
          }
        });
      }

      attachVoiceButton("btn-mic-fact", "new-doc-content", "mic-fact-label");
      attachVoiceButton("btn-mic-chat", "case-chat-input", null);

      document.getElementById("mode-allege")?.addEventListener("click", () => {
        detailMode = "allege";
        document.getElementById("mode-allege").className = "rounded-lg bg-sky-950 px-2.5 py-1 text-white";
        document.getElementById("mode-complet").className = "rounded-lg px-2.5 py-1 text-slate-600 hover:text-slate-900";
        renderDiagnostic(getActiveCase());
      });

      document.getElementById("mode-complet")?.addEventListener("click", () => {
        detailMode = "complet";
        document.getElementById("mode-complet").className = "rounded-lg bg-sky-950 px-2.5 py-1 text-white";
        document.getElementById("mode-allege").className = "rounded-lg px-2.5 py-1 text-slate-600 hover:text-slate-900";
        renderDiagnostic(getActiveCase());
      });

      const sendChatQuestion = (rawQ) => {
        const input = document.getElementById("case-chat-input");
        const q = (rawQ !== undefined ? rawQ : input?.value || "").trim();
        if (!q) return;

        checkRGPD(q);
        const c = getActiveCase();
        c.chat.push({ role: "user", text: q });
        const reply = generateCopilotReply(c, q);
        c.chat.push({ role: "assistant", text: reply });
        touchCase(c);

        if (input && rawQ === undefined) input.value = "";
        renderCaseChat(c);
      };

      document.getElementById("btn-send-chat")?.addEventListener("click", () => sendChatQuestion());
      document.getElementById("case-chat-input")?.addEventListener("keydown", (e) => {
        if (e.key === "Enter") {
          e.preventDefault();
          sendChatQuestion();
        }
      });

      document.querySelectorAll(".quick-q").forEach((btn) => {
        btn.addEventListener("click", () => sendChatQuestion(btn.getAttribute("data-quick-q")));
      });

      document.getElementById("letter-template-select")?.addEventListener("change", (e) => {
        const c = getActiveCase();
        c.customLetter = "";
        document.getElementById("letter-editor").value = buildLetterTemplate(c, e.target.value);
      });

      document.getElementById("btn-regenerate-letter")?.addEventListener("click", () => {
        const c = getActiveCase();
        const tpl = document.getElementById("letter-template-select")?.value || "convocation";
        c.customLetter = "";
        document.getElementById("letter-editor").value = buildLetterTemplate(c, tpl);
        touchCase(c);
      });

      document.getElementById("letter-editor")?.addEventListener("input", (e) => {
        const c = getActiveCase();
        c.customLetter = e.target.value;
        checkRGPD(c.customLetter);
        touchCase(c);
      });

      document.getElementById("btn-copy-letter")?.addEventListener("click", async () => {
        const text = document.getElementById("letter-editor")?.value || "";
        const ok = await copyTextSafely(text);
        const fb = document.getElementById("copy-feedback");
        if (fb) {
          fb.textContent = ok ? "Courrier copié dans le presse-papiers." : "Sélectionnez le texte et appuyez sur Ctrl + C.";
          setTimeout(() => {
            fb.textContent = "";
          }, 3500);
        }
      });

      document.getElementById("btn-download-case")?.addEventListener("click", () => {
        const c = getActiveCase();
        const letterText = document.getElementById("letter-editor")?.value || "";
        const factsMd = (c.docs || [])
          .map((d) => `- **[${d.type}] (${d.date || "—"}) ${d.title}** : ${d.content}`)
          .join("\n");
        const md = `# Dossier RH Bonneval Waters (Anonymisé) — ${c.alias}\n\n- **Poste / Pôle :** ${c.role}\n- **Convention :** ${c.idcc}\n- **Ancienneté :** ${c.seniority || "—"}\n- **Motif :** ${c.motif}\n- **Statut :** ${c.status}\n\n## 1. Faits & Pièces\n${factsMd || "_Aucun fait enregistré_"}\n\n## 2. Projet de courrier\n\`\`\`text\n${letterText}\n\`\`\`\n`;
        const blob = new Blob([md], { type: "text/markdown;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = `dossier_bonneval_${c.alias.toLowerCase().replace(/[^a-z0-9]+/g, "_")}.md`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      });

      document.getElementById("history-search")?.addEventListener("input", renderHistory);
      document.getElementById("nego-scenario")?.addEventListener("change", renderNego);
      document.getElementById("glossary-search")?.addEventListener("input", renderGlossary);

      document.getElementById("rgpd-dismiss")?.addEventListener("click", () => {
        document.getElementById("rgpd-banner")?.classList.add("hidden");
      });

      saveCases();
      renderActiveCase();
    }

    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", initApp);
    } else {
      initApp();
    }
  </script>
</body>
</html>
