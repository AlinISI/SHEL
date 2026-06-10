[SHEL_stakeholder_map_v3.html](https://github.com/user-attachments/files/28775369/SHEL_stakeholder_map_v3.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SHEL Stakeholder Map v3 — Intellisense Systems</title>
<style>
:root{--font-sans:system-ui,-apple-system,BlinkMacSystemFont,'Segoe UI',Helvetica,Arial,sans-serif;--color-text-primary:#111827;--color-text-secondary:#6b7280;--color-background-primary:#ffffff;--color-background-secondary:#f9fafb;--color-background-tertiary:#f3f4f6;--color-border-secondary:#e5e7eb;}
@media(prefers-color-scheme:dark){:root{--color-text-primary:#f9fafb;--color-text-secondary:#9ca3af;--color-background-primary:#111827;--color-background-secondary:#1f2937;--color-background-tertiary:#374151;--color-border-secondary:#374151;}}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--color-background-primary);font-family:var(--font-sans);min-height:100vh}
.topbar{background:var(--color-background-secondary);border-bottom:1px solid var(--color-border-secondary);padding:10px 16px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:8px;position:sticky;top:0;z-index:100}
.topbar-title{font-size:13px;font-weight:600;color:var(--color-text-primary)}
.topbar-sub{font-size:11px;color:var(--color-text-secondary)}
.wrap{padding:12px}
.leg{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px;font-size:11px;color:var(--color-text-secondary);align-items:center}
.li{display:flex;align-items:center;gap:4px}
.lc{width:10px;height:10px;border-radius:50%;flex-shrink:0}
.cv{position:relative;width:100%;height:2360px}
.cv svg{position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;overflow:visible}
.nd{position:absolute;border-radius:10px;padding:7px 10px;font-size:11px;border:1px solid;cursor:pointer;transition:transform .15s,box-shadow .15s;width:154px;line-height:1.35}
.nd:hover{transform:translateY(-3px);box-shadow:0 5px 16px rgba(0,0,0,.14)}
.nd.active{box-shadow:0 0 0 2.5px #3b82f6}
.nm{font-weight:600;font-size:11.5px;line-height:1.3}
.rl{font-size:10px;margin-top:2px;opacity:.82}
.og{font-size:9.5px;margin-top:1px;opacity:.62}
.st{position:absolute;top:4px;right:6px;font-size:12px;color:#c9a227}
.tg{font-size:9px;margin-top:3px;opacity:.6;font-style:italic}
/* Navy */
.nv{background:#E6F1FB;border-color:#185FA5;color:#0C447C}
.nw{background:#D4E8FA;border-color:#1251A0;color:#032750;border-width:2px}
/* Dahlgren — teal, visually distinct from Navy blue */
.dahl{background:#E0F4F2;border-color:#0A7878;color:#043838}
.dahlk{background:#C6ECEA;border-color:#0A7070;color:#022828;border-width:2.5px}
/* Intellisense */
.id{background:#FFFBEE;border-color:#A87000;color:#3E2800;border-width:2.5px}
/* LM org */
.lmo{background:#FFF4EC;border-color:#C84800;color:#7C2500}
.lmk{background:#FFEADB;border-color:#C84800;color:#601800;border-width:2px}
/* Context */
.sr{background:#F1F0EE;border-color:#A8A69E;color:#4A4844}
@media(prefers-color-scheme:dark){
.nv{background:#0C2F5A;border-color:#5B9BD4;color:#B5D4F4}
.nw{background:#071D3A;border-color:#85B7EB;color:#C8E2F8;border-width:2px}
.dahl{background:#032020;border-color:#3ABABA;color:#80D8D8}
.dahlk{background:#021414;border-color:#3ABABA;color:#60C8C8;border-width:2.5px}
.id{background:#3A2700;border-color:#D4A010;color:#F5D060;border-width:2.5px}
.lmo{background:#3A1400;border-color:#E07040;color:#FAC090}
.lmk{background:#2A0800;border-color:#E07040;color:#FFCBA0;border-width:2px}
.sr{background:#222220;border-color:#5F5E5A;color:#A0A09A}
}
.band{position:absolute;left:0;right:0;border-top:1px dashed var(--color-border-secondary);padding-top:4px;padding-left:10px;font-size:9px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;opacity:.32;color:var(--color-text-primary);pointer-events:none}
.pan{background:var(--color-background-primary);border:1px solid var(--color-border-secondary);padding:14px 16px;display:none;margin-top:10px;border-radius:10px;box-shadow:0 2px 14px rgba(0,0,0,.09)}
.pan.open{display:block}
.pan h3{font-size:13px;font-weight:700;margin-bottom:2px;color:var(--color-text-primary)}
.pm{color:var(--color-text-secondary);font-size:11px;margin-bottom:8px;border-bottom:1px solid var(--color-border-secondary);padding-bottom:8px}
.pi{font-size:11px;line-height:1.75;color:var(--color-text-primary)}
.pi b{font-weight:600}
.xb{float:right;cursor:pointer;font-size:16px;color:var(--color-text-secondary);background:none;border:none;padding:0;margin-left:8px}
.xb:hover{color:var(--color-text-primary)}
.ac{display:flex;gap:6px;flex-wrap:wrap;margin-top:10px;padding-top:8px;border-top:1px solid var(--color-border-secondary)}
.ac-label{font-size:10px;color:var(--color-text-secondary);width:100%;margin-bottom:2px}
.ab{font-size:10px;padding:4px 10px;border:1px solid var(--color-border-secondary);border-radius:6px;cursor:pointer;background:var(--color-background-secondary);color:var(--color-text-primary);transition:background .1s}
.ab:hover{background:var(--color-background-tertiary)}
.toast{position:fixed;bottom:20px;right:20px;background:#1f2937;color:#f9fafb;padding:10px 16px;border-radius:8px;font-size:12px;font-family:var(--font-sans);box-shadow:0 4px 12px rgba(0,0,0,.2);opacity:0;transform:translateY(8px);transition:opacity .2s,transform .2s;pointer-events:none;z-index:999;max-width:320px}
.toast.show{opacity:1;transform:translateY(0)}
</style>
</head>
<body>
<div class="topbar">
  <div>
    <div class="topbar-title">SHEL Stakeholder Map — v3</div>
    <div class="topbar-sub">Intellisense Systems · SBIR Phase II · N00024-25-C-S242 · Splitter for High-Energy Lasers</div>
  </div>
  <div style="font-size:10px;color:var(--color-text-secondary)">Click any node · Prompts copy to clipboard</div>
</div>
<div class="wrap">
<div class="leg">
  <div class="li"><div class="lc" style="background:#378ADD"></div>Navy / Gov't org</div>
  <div class="li"><div class="lc" style="background:#1251A0"></div>Key Navy contact ★</div>
  <div class="li"><div class="lc" style="background:#0A7878"></div>NSWC Dahlgren — TDA &amp; prototype delivery</div>
  <div class="li"><div class="lc" style="background:#A87000"></div>Intellisense</div>
  <div class="li"><div class="lc" style="background:#C84800"></div>Lockheed Martin HELIOS</div>
  <div class="li"><div class="lc" style="background:#A8A69E"></div>Future programs / context</div>
  <div class="li"><span style="font-size:13px;color:#c9a227">★</span>&nbsp;Known direct contact</div>
</div>

<div class="cv" id="cv"><svg id="svgl"></svg>

<!-- BANDS -->
<div class="band" style="top:10px">Echelon I — Department of the Navy</div>
<div class="band" style="top:102px">Echelon II — Systems Commands &amp; Warfare Centers (peer organizations)</div>
<div class="band" style="top:220px">Program Executive Offices &amp; Subordinate Commands / Labs</div>
<div class="band" style="top:326px">Program Directorates</div>
<div class="band" style="top:414px">Known Contacts — Government Side</div>
<div class="band" style="top:700px">Intellisense Systems Inc.</div>
<div class="band" style="top:876px">Prime Contractor — Lockheed Martin HELIOS / SNLWS</div>
<div class="band" style="top:978px">Known Contacts — Lockheed Martin</div>
<div class="band" style="top:1370px">Future Transition Targets &amp; Adjacent Programs</div>

<!-- ══ ROW 0: DON ══════════════════════════════════════════════════ -->
<div class="nd nv" id="don" style="top:22px;left:362px">
  <div class="nm">Dept. of the Navy</div>
  <div class="rl">Echelon I — ASN (RD&amp;A)</div>
  <div class="og">Acquisition policy &amp; oversight</div>
</div>

<!-- ══ ROW 1: ECHELON II PEERS ════════════════════════════════════
     NAVSEA=C0(8), N96=C1(200), NSWC Crane=C2(392), NSWCDD=C3(584), (+ room right)
     Node width 154, gaps ~38px
-->
<div class="nd nv" id="navsea" style="top:118px;left:8px">
  <div class="nm">NAVSEA</div>
  <div class="rl">Naval Sea Systems Command</div>
  <div class="og">Washington Navy Yard, DC</div>
  <div class="tg">Contracting authority · SHEL contract issued here</div>
</div>

<div class="nd nv" id="n96" style="top:118px;left:222px">
  <div class="nm">OPNAV N96</div>
  <div class="rl">Surface Warfare Division (CNO)</div>
  <div class="og">Requirements owner — HEL programs</div>
  <div class="tg">Sets ORDs · controls POM/budget · owns NLFoS · Echelon II peer of NAVSEA</div>
</div>

<div class="nd nv" id="nswccrane" style="top:118px;left:436px">
  <div class="nm">NSWC Crane</div>
  <div class="rl">Naval Surface Warfare Ctr, Crane Div.</div>
  <div class="og">Crane, Indiana</div>
  <div class="tg">EW · IR sensors · ECM RDT&amp;E · Manke's career origin · supports IWS 2.0</div>
</div>

<div class="nd dahl" id="nswcdd" style="top:118px;left:650px">
  <div class="nm">NSWC Dahlgren (NSWCDD)</div>
  <div class="rl">Technical Direction Agent — DE</div>
  <div class="og">Dahlgren, Virginia</div>
  <div class="tg">TDA &amp; lead system integrator for PMS 405 · Laser Lethality Lab · <b>SHEL prototype delivery site</b></div>
</div>

<!-- ══ ROW 2: PEOs, COMMANDS, LABS ══════════════════════════════ -->
<div class="nd nv" id="peoiws" style="top:234px;left:8px">
  <div class="nm">PEO IWS</div>
  <div class="rl">Integrated Warfare Systems</div>
  <div class="og">NAVSEA PEO · Wash. Navy Yard</div>
  <div class="tg">Acquisition executor for all surface ship combat systems</div>
</div>

<div class="nd nv" id="pms405" style="top:234px;left:172px">
  <div class="nm">PMS 405</div>
  <div class="rl">DE &amp; Electric Weapon Systems PM</div>
  <div class="og">NAVSEA program office</div>
  <div class="tg">Manages Navy DE portfolio · NSWCDD is TDA to this office · Schriempf's home</div>
</div>

<div class="nd nv" id="helcap" style="top:234px;left:436px">
  <div class="nm">HELCAP</div>
  <div class="rl">HEL Counter Anti-Ship CM Testbed</div>
  <div class="og">Under NSWC Crane</div>
  <div class="tg">SSL-TM technology transferred here · $14.978M FY27 upgrade · secondary SHEL test venue</div>
</div>

<div class="nd dahl" id="lethlab" style="top:234px;left:650px">
  <div class="nm">Laser Lethality &amp; Dev. Facility</div>
  <div class="rl">NSWCDD HEL test labs</div>
  <div class="og">Dahlgren, VA — under Dr. Lloyd</div>
  <div class="tg">WWII tunnel · 4 km range · atmospheric control · maritime boundary layer testing · <b>SHEL hardware evaluated here</b></div>
</div>

<!-- ══ ROW 3: DIRECTORATES ════════════════════════════════════════ -->
<div class="nd nv" id="iws20" style="top:338px;left:8px">
  <div class="nm">IWS 2.0</div>
  <div class="rl">Above Water Sensors &amp; Lasers</div>
  <div class="og">PEO IWS directorate</div>
  <div class="tg">Owns HELIOS · ODIN · SHEL SBIR · JLWS transition</div>
</div>

<!-- ══ ROW 4: GOV CONTACTS ════════════════════════════════════════
     Left cluster: IWS 2.0 people (Anthony, Manke, Dressman)
     Center-left: PEO IWS admin (Marker, Caird, Kitchens)
     Center-right: PMS 405 (Schriempf)
     Right: NSWCDD (Lloyd)
-->
<div class="nd nw" id="marker" style="top:428px;left:8px">
  <div class="st">★</div>
  <div class="nm">Douglas Marker</div>
  <div class="rl">SBIR/STTR/RIF Mgr · ONR Liaison</div>
  <div class="og">PEO IWS · douglas.l.marker.civ</div>
  <div class="tg">IWS SBIR mgr since FY2002 · controls NAVSEA RIF · Champion of Sm. Bus. 2019</div>
</div>

<div class="nd nw" id="anthony" style="top:428px;left:172px">
  <div class="st">★</div>
  <div class="nm">Timothy Anthony</div>
  <div class="rl">TPOC — SHEL (N241-041)</div>
  <div class="og">PEO IWS 2.0 · timothy.a.anthony3.civ</div>
  <div class="tg">Authored SBIR topic · fielded all Q&amp;A · deep PIBE / 300 kW HEL architecture knowledge</div>
</div>

<div class="nd nw" id="manke" style="top:428px;left:336px">
  <div class="st">★</div>
  <div class="nm">Gerald "Jerry" Manke II, PhD</div>
  <div class="rl">Previous TPOC — SHEL</div>
  <div class="og">PEO IWS 2.0 · gerald.c.manke.civ</div>
  <div class="tg">Former Chief Scientist NSWC Crane · briefed DSB · femtosecond laser / DIRCM background</div>
</div>

<div class="nd nw" id="dressman" style="top:428px;left:500px">
  <div class="st">★</div>
  <div class="nm">Lawrence "Larry" Dressman</div>
  <div class="rl">Tech Specialist / Topic Author</div>
  <div class="og">PEO IWS 2.0 · lawrence.j.dressman.civ</div>
  <div class="tg">Wrote N241-041 topic · TPOC-2 on multiple topics · EO/IR sensors &amp; HPM switch expertise</div>
</div>

<div class="nd nw" id="schriempf" style="top:428px;left:664px">
  <div class="st">★</div>
  <div class="nm">Dr. John Schriempf</div>
  <div class="rl">HQE — Laser Effectiveness (CTR)</div>
  <div class="og">PMS 405 · john.t.schriempf.ctr</div>
  <div class="tg">PhD Solid State Physics (CMU) · 70+ papers · APS/DEPS Fellow · NRL career · lethality authority</div>
</div>

<!-- Lloyd — under NSWCDD, high visual priority -->
<div class="nd dahlk" id="lloyd" style="top:428px;left:828px">
  <div class="st">★</div>
  <div class="nm">Dr. Christopher Lloyd</div>
  <div class="rl">Navy Distinguished Scientist — DE</div>
  <div class="og">NSWCDD ST Senior Executive</div>
  <div class="tg">Apptd. July 14, 2024 · DoN's foremost DE authority · leads Laser Lethality team · <b>his group receives &amp; evaluates SHEL</b></div>
</div>

<!-- Admin row -->
<div class="nd nw" id="kitchens" style="top:554px;left:8px">
  <div class="st">★</div>
  <div class="nm">David Kitchens</div>
  <div class="rl">Tech Support Contractor</div>
  <div class="og">PEO IWS · david.m.kitchens4.ctr</div>
  <div class="tg">Embedded support contractor · consistent IWS meeting participant</div>
</div>

<div class="nd nw" id="caird" style="top:554px;left:172px">
  <div class="st">★</div>
  <div class="nm">John "Jack" Caird</div>
  <div class="rl">Contracts / COR (CTR)</div>
  <div class="og">PEO IWS · john.e.caird.ctr</div>
  <div class="tg">Contractual compliance · attends IWS meetings · blocking authority on contract actions</div>
</div>

<!-- ══ INTELLISENSE — CENTER, SPACED OUT ═════════════════════════ -->
<div class="nd id" id="intel" style="top:716px;left:330px;width:210px;padding:14px 14px">
  <div class="nm" style="font-size:13.5px">Intellisense Systems Inc.</div>
  <div class="rl" style="font-size:11px;margin-top:4px">SBIR Phase II Awardee · Torrance, CA</div>
  <div class="og" style="font-size:10px;margin-top:3px">N00024-25-C-S242 · $1,399,977</div>
  <div class="tg" style="font-size:9.5px;margin-top:6px;line-height:1.5">SHEL: tunable grating · 50/50–20/80 split ratio · 31 MW rated · &gt;98.5% efficiency · &lt;5 ms switch · &lt;5% beam quality degradation · thermal lensing mitigation · auto feedback loops</div>
</div>

<!-- ══ LM HELIOS UMBRELLA ════════════════════════════════════════ -->
<div class="nd lmo" id="lm_helios" style="top:896px;left:462px;width:178px">
  <div class="nm">Lockheed Martin — HELIOS / SNLWS</div>
  <div class="rl">Prime contractor · RMS Division</div>
  <div class="og">60 kW · USS Preble · Presumptive JLWS prime</div>
  <div class="tg">SBC fiber laser core · $675M JLWS pipeline · JBCS contracts Q4 2026</div>
</div>

<!-- ══ LM ROW A: Senior Fellows & Principal Architects ══════════
     Cols: 172, 336, 500, 664, 828
-->
<div class="nd lmk" id="loftus" style="top:994px;left:172px">
  <div class="st">★</div>
  <div class="nm">Dr. Thomas H. Loftus</div>
  <div class="rl">POC — LM Aculight</div>
  <div class="og">Bothell WA · thomas.h.loftus@lmco.com</div>
  <div class="tg">Inventor: SBC patents US7535631 &amp; US8526110 · HELIOS original tech architect</div>
</div>

<div class="nd lmk" id="afzal" style="top:994px;left:336px">
  <div class="st">★</div>
  <div class="nm">Dr. Robert Afzal</div>
  <div class="rl">Senior Fellow — Lasers &amp; Sensors</div>
  <div class="og">LM Aculight · Seattle · robert.afzal@lmco.com</div>
  <div class="tg">NASA Goddard → Aculight (acq. 2008) · SBC architect · HELIOS public face · LM laser weapons roadmap</div>
</div>

<div class="nd lmk" id="seward" style="top:994px;left:500px">
  <div class="st">★</div>
  <div class="nm">Dr. Anthony Seward</div>
  <div class="rl">Principal Systems Architect — Optics</div>
  <div class="og">LM · Albuquerque NM · anthony.j.seward@lmco.com</div>
  <div class="tg">PhD EE/Optics NMSU · D.E.A. Obs. Paris–Meudon · ex-MZA (DoD wave-optics) · adaptive optics &amp; beam propagation</div>
</div>

<div class="nd lmk" id="shepsis" style="top:994px;left:664px">
  <div class="st">★</div>
  <div class="nm">Aleksandra "Aleks" Shepsis</div>
  <div class="rl">LM Fellow — Thermal Management</div>
  <div class="og">LM Aculight · Lynnwood WA · aleks.shepsis@lmco.com</div>
  <div class="tg">Pioneered two-phase pumped loop Army/Navy DE · 300 kW Army DE thermal architect · SPIE PW 2026 · evaluates SHEL 4.5 kW grating heat load</div>
</div>

<div class="nd lmk" id="lindke" style="top:994px;left:828px">
  <div class="st">★</div>
  <div class="nm">Chad Lindke</div>
  <div class="rl">Sr. Staff Systems Architect</div>
  <div class="og">LM Aculight · Bothell WA · chad.lindke@lmco.com</div>
  <div class="tg">Michigan Tech · laser &amp; sensor systems architecture · COTS HW design · defines subsystem ICDs SHEL must meet</div>
</div>

<!-- ══ LM ROW B: Project Engineers ══════════════════════════════ -->
<div class="nd lmk" id="veen" style="top:1118px;left:336px">
  <div class="st">★</div>
  <div class="nm">Andrew ter Veen</div>
  <div class="rl">Project Engineer — HELIOS (Primary)</div>
  <div class="og">LM · San Diego/Encinitas · andrew.ter.veen@lmco.com</div>
  <div class="tg">Day-to-day LM interface for SHEL · carries internal proposals up to Morin → Fellows</div>
</div>

<div class="nd lmk" id="morin" style="top:1118px;left:500px">
  <div class="st">★</div>
  <div class="nm">Eugene Morin</div>
  <div class="rl">Project Engineering Mgr (Secondary)</div>
  <div class="og">LM Defense &amp; Space · RI · eugene.n.morin@lmco.com</div>
  <div class="tg">M.S. Ocean Engineering URI 2019 · shipboard integration focus · decision-maker above ter Veen</div>
</div>

<!-- ══ FUTURE PROGRAMS ════════════════════════════════════════════ -->
<div class="nd sr" id="jlws" style="top:1386px;left:8px">
  <div class="nm">JLWS</div>
  <div class="rl">Joint Laser Weapon System</div>
  <div class="og">Army + Navy · $675M FY27–31</div>
  <div class="tg">150→500 kW containerized · cruise missile defense · Golden Dome · SHEL's Phase III home</div>
</div>

<div class="nd sr" id="jbcs" style="top:1386px;left:172px">
  <div class="nm">JBCS</div>
  <div class="rl">Joint Beam Control System</div>
  <div class="og">Navy · $31.7M contract Q4 2026</div>
  <div class="tg">300–500 kW beam control · SHEL fills the multi-target gap JBCS leaves open</div>
</div>

<div class="nd sr" id="songbow" style="top:1386px;left:336px">
  <div class="nm">Songbow</div>
  <div class="rl">ONR 400 kW Pulsed Fiber Laser</div>
  <div class="og">Coherent Aerospace &amp; Defense · 2025</div>
  <div class="tg">Parallel Navy HEL track · monitor for secondary SHEL transition path</div>
</div>

<div class="nd sr" id="helios_ship" style="top:1386px;left:500px">
  <div class="nm">USS Preble (DDG-88)</div>
  <div class="rl">HELIOS host · Yokosuka, Japan</div>
  <div class="og">Arleigh Burke DDG · forward deployed</div>
  <div class="tg">Only deployed HEL · 4 drones Jan 2026 · operational data = SHEL design benchmark</div>
</div>

<div class="nd sr" id="rif" style="top:1386px;left:664px">
  <div class="nm">NAVSEA RIF</div>
  <div class="rl">Rapid Innovation Fund</div>
  <div class="og">Marker is RIF Execution Manager</div>
  <div class="tg">Fast-track bridge Phase II → Phase III · Marker controls this path</div>
</div>

</div><!-- /cv -->

<div class="pan" id="pan">
  <button class="xb" onclick="cp()">&#x2715;</button>
  <h3 id="pn"></h3>
  <div class="pm" id="pm"></div>
  <div class="pi" id="pi"></div>
  <div class="ac" id="pa"></div>
</div>
<div class="toast" id="toast"></div>
</div>

<script>
const D={
don:{n:'Dept. of the Navy',m:'Echelon I — ASN (RD&A) / SECNAV',i:'<b>Top of the Navy acquisition chain.</b> The ASN (RD&A) is the Navy Acquisition Executive — every PEO reports through this chain. For SHEL, relevant for reading top-down budget mandate signals: the FY2027 budget\'s emphasis on directed energy, Golden Dome, and JLWS reflects an Echelon I priority protecting the SHEL pipeline.',a:['What ASN RDA budget signals affect SHEL Phase III planning?']},
navsea:{n:'NAVSEA — Naval Sea Systems Command',m:'Washington Navy Yard, DC | Echelon II Systems Command',i:'<b>NAVSEA is the contracting and systems command authority for all surface ship systems.</b> PEO IWS and PMS 405 both report to NAVSEA. The SHEL contract (N00024-25-C-S242) was issued under NAVSEA authority. NAVSEA also governs the technical warfare centers (NSWCDD, NSWC Crane) that support its acquisition programs.',a:['What is NAVSEA\'s role in SBIR Phase III transitions?']},
n96:{n:'OPNAV N96 — Surface Warfare Division',m:'Office of the Chief of Naval Operations | Requirements owner — HEL programs | Echelon II peer of NAVSEA',i:'<b>N96 defines what the fleet needs — an Echelon II peer to NAVSEA, not a subordinate.</b><br><br>N96 writes Operational Requirements Documents (ORDs), controls POM budget inputs, and owns the Navy Laser Family of Systems (NLFoS) including SNLWS, ODIN, and future JLWS requirements.<br><br><b>The chain: N96 sets requirement → PEO IWS 2.0 executes acquisition → LM builds.</b><br><br>For SHEL to survive beyond Phase II, N96 must include beam-splitting capability in the JLWS ORD. This is an active advocacy target.',a:['How do we get SHEL beam-splitting specified in the JLWS ORD?']},
nswccrane:{n:'NSWC Crane — Naval Surface Warfare Center, Crane Division',m:'Crane, Indiana | EW · IR sensors · ECM | Echelon II warfare center',i:'<b>NSWC Crane is the technical warfare center for EW, IR countermeasures, and ECM — and Manke\'s career origin. It is distinct from Dahlgren in both mission and SHEL relevance.</b><br><br>Crane focuses on EW, sensors, and IR countermeasures. Manke rose to Chief Scientist of the IR Countermeasures division here before transitioning to PEO IWS. Crane provides technical support to IWS 2.0 on sensor and EW programs but is not the primary evaluator for SHEL hardware — that role belongs to Dahlgren.',a:['What is Crane\'s role vs. Dahlgren\'s role in IWS 2.0 technical support?']},
nswcdd:{n:'NSWC Dahlgren Division (NSWCDD)',m:'Dahlgren, Virginia | Technical Direction Agent (TDA) — Navy Laser Programs | SHEL Phase II prototype delivery site',i:'<b>NSWCDD is the most critical government technical node for SHEL — the Technical Direction Agent for PMS 405 and the contractually specified delivery site for the SHEL Phase II prototype.</b><br><br><b>Three confirmed roles:</b><br>1. <b>TDA for PMS 405</b> on Navy laser weapon programs — provides independent technical authority<br>2. <b>Lead system integrator</b> for transitioning DE from S&T to fielded systems<br>3. <b>Prototype delivery site</b> — N241-041 explicitly states: "At the conclusion of Phase II, prototype hardware and software shall be delivered to NSWC Dahlgren along with complete test data, installation and operation instructions, and any auxiliary software and special hardware necessary to operate the prototype."<br><br><b>NSWCDD facilities:</b><br>• Laser Lethality and Development Facility<br>• Potomac River Test Range (up to 4 km)<br>• WWII tunnel — environmentally controlled, atmospheric studies<br>• Laser Firing Range across Upper Machodoc Creek — maritime boundary layer testing<br>• Two simultaneous HEL test series capability',a:['What acceptance criteria will NSWCDD apply to the SHEL prototype?','Who specifically at NSWCDD will receive and evaluate SHEL hardware?']},
peoiws:{n:'PEO IWS — Program Executive Office, Integrated Warfare Systems',m:'Washington Navy Yard, DC | Under NAVSEA',i:'<b>PEO IWS is the Navy\'s acquisition office for all surface ship combat systems — the organization that contractually owns SHEL.</b><br><br>Directorates:<br>• IWS 1.0 — Aegis Combat System<br>• <b>IWS 2.0 — Above Water Sensors & Lasers ← your lane</b><br>• IWS 3.0 — Surface Ship Weapons<br>• IWS 5.0 — Undersea Systems<br>• IWS 6.0 — Command & Control<br><br>Led by a Flag Officer (Rear Admiral). Marker, Caird, and Kitchens operate at the PEO IWS level above individual directorates.',a:['What is the Phase III acquisition decision chain at PEO IWS?']},
pms405:{n:'PMS 405 — Directed Energy & Electric Weapon Systems',m:'NAVSEA program office | Washington Navy Yard, DC',i:'<b>PMS 405 is NAVSEA\'s dedicated DE program office — Schriempf\'s home and the office for which NSWCDD serves as Technical Direction Agent.</b><br><br>PMS 405 manages Navy DE and electric weapon technology development and transition. NSWCDD provides hands-on technical execution (hardware testing, system integration) while PMS 405 manages the acquisition — Schriempf does program-level lethality assessment, Lloyd\'s team does physical hardware evaluation.',a:['How do Schriempf (PMS 405) and Lloyd (NSWCDD) divide SHEL evaluation responsibility?']},
helcap:{n:'HELCAP — HEL Counter Anti-Ship CM Project',m:'Land-based HEL testbed | Under NSWC Crane | $14.978M FY2027 upgrade',i:'<b>The Navy\'s primary land-based HEL testbed for SNLWS/HELIOS — a secondary SHEL test venue under NSWC Crane\'s command.</b><br><br>HELCAP received SSL-TM technology transfer and supports SNLWS/IWS 2.0 program testing. For SHEL, the contractually specified evaluation happens at NSWCDD\'s Laser Lethality Facility. HELCAP is a secondary option for higher-power integration testing.',a:['What relationship does HELCAP have with the NSWCDD Laser Lethality Facility for SHEL testing?']},
lethlab:{n:'Laser Lethality & Dev. Facility — NSWCDD',m:'Dahlgren, VA | Led by Dr. Lloyd | Where SHEL prototype will be tested',i:'<b>The specific NSWCDD facility where the SHEL prototype will be evaluated after delivery — one of the Navy\'s most capable HEL test environments.</b><br><br><b>Capabilities:</b><br>• Repurposed WWII tunnel — atmospheric control, long-range indoor testing<br>• Introduce moisture and aerosols to simulate maritime conditions<br>• Potomac River Test Range — fires across Upper Machodoc Creek, up to 4 km<br>• Two simultaneous HEL test series in separate laboratories<br>• Has trained Sailors to operate HEL systems and delivered integrated laser weapons to Arleigh Burke DDGs<br><br>Lloyd\'s team tests from subcomponents up to full systems — SHEL as an optical subcomponent falls directly in their wheelhouse.',a:['What test protocols does NSWCDD use for optical subcomponents like SHEL?']},
iws20:{n:'IWS 2.0 — Above Water Sensors & Lasers',m:'PEO IWS directorate | Washington Navy Yard, DC',i:'<b>The directorate that owns SHEL and all Navy shipboard laser programs.</b><br><br>Portfolio: SNLWS Increment 1 (HELIOS) · ODIN · SHEL SBIR N241-041 · JLWS transition (150→500 kW)<br><br>October 2024: SPA won $163.8M 5-year engineering support contract for IWS 2.0 — aggressive near-term program growth signal.<br><br><b>Phase III path:</b> IWS 2.0 PM must specify beam-splitting in JLWS/HELIOS upgrade requirements — happening now.',a:['What IWS 2.0 programs could SHEL transition into?','How do we get IWS 2.0 to include SHEL in JLWS subsystem specs?']},
marker:{n:'Douglas L. Marker',m:'SBIR/STTR/RIF Program Manager & ONR Liaison — PEO IWS | douglas.l.marker.civ@us.navy.mil | Confidence: High',i:'<b>The most important administrative gateway for SHEL\'s transition beyond Phase II — controls both the SBIR pipeline and the NAVSEA RIF.</b><br><br>• PEO IWS SBIR manager since FY2002 — institutional memory for every IWS SBIR<br>• NAVSEA RIF Execution Manager — controls fast-track bridge funding between Phase II and Phase III<br>• Previously Technology Director at PEO TAD (Surface Weapons) and PEO TSC (TBMD)<br>• Charter Member, BMDO Joint Technology Board<br>• ONR Liaison added 2024<br>• Awards: Meritorious Civilian Service (2002), Champion of Small Business Commercialization (2019)',a:['What are NAVSEA RIF eligibility criteria and how does SHEL qualify?','Draft a Phase II progress brief to flag SHEL for Phase III with Marker']},
anthony:{n:'Timothy Anthony',m:'TPOC — SHEL N241-041 | PEO IWS 2.0 | timothy.a.anthony3.civ@us.navy.mil | Confidence: Medium',i:'<b>The active technical decision-maker on the SHEL contract — authored the SBIR topic and is the primary government counterpart for all technical work.</b><br><br>Anthony authored N241-041 and handled all proposer Q&A. His responses show deep familiarity with:<br>• Shipboard HEL beam path topology<br>• PIBE (Power-in-the-Bucket Efficiency) beam quality metrics<br>• 300 kW+ free-space power requirements<br>• Maritime environmental constraints<br><br>He replaced Manke as primary TPOC. His technical endorsement is required for Phase III. As topic author, he defined success criteria.',a:['Draft a quarterly technical update for Anthony','What PIBE metrics did Anthony specify in N241-041?']},
manke:{n:'Gerald "Jerry" Manke II, PhD',m:'Previous TPOC — SHEL | PEO IWS 2.0 | gerald.c.manke.civ@us.navy.mil | Confidence: High',i:'<b>Previous TPOC who remains engaged — most technically credentialed government IWS contact for SHEL.</b><br><br>Built career at NSWC Crane, becoming Chief Scientist of the IR Countermeasures division. He:<br>• Briefed the Defense Science Board<br>• Oversaw design/prototyping of every IR countermeasure used by Navy and Marine Corps aircraft<br>• Championed femtosecond pulse laser research for DIRCM<br><br>Continues attending SHEL IWS meetings despite no longer being primary TPOC — advisory/senior reviewer role. His DSB relationships and Crane network are a strategic asset.',a:['What aspects of SHEL would Manke evaluate most critically?','How do we use Manke\'s DSB relationships for SHEL visibility?']},
dressman:{n:'Lawrence "Larry" Dressman',m:'Tech Specialist / Topic Author — PEO IWS 2.0 | lawrence.j.dressman.civ@us.navy.mil | Confidence: High',i:'<b>The person who wrote the N241-041 SBIR topic — he defined the Navy\'s requirement for SHEL.</b><br><br>Documented Topic Author on multiple NAVSEA SBIRs:<br>• FY23 — "Innovative Optics for Wide Field of View IR Sensors" (SPEIR program)<br>• FY24.2 — "Low-Cost High-Power Microwave Switches for Radar and EW"<br>• N241-041 — "High Power Optical Splitter for Laser Weapon Systems"<br><br>As TPOC-2 he provides secondary technical oversight and peer review. His topic framing defines the performance standard for Phase III evaluation.',a:['What exact requirements did Dressman specify in N241-041?','How should SHEL deliverables align to Dressman\'s original topic framing?']},
schriempf:{n:'Dr. John T. Schriempf',m:'HQE — Laser Effectiveness (CTR) | PMS 405 | john.t.schriempf.ctr@us.navy.mil | Confidence: High',i:'<b>The DoD\'s most credentialed laser effectiveness expert — provides program-level lethality assessment at PMS 405 that complements Lloyd\'s hardware evaluation at Dahlgren.</b><br><br>• PhD Solid State Physics, Carnegie Mellon<br>• NRL — authority on HEL applications<br>• Penn State APL — Dept. Head, High Energy Processing Division<br>• ARL Electro-Optics Center — Director of Laser Technology<br>• NAVSEA PMS 405 HQE since October 2008<br>• APS Fellow · DEPS Fellow · Laser Institute of America Board · DEPS Board of Directors<br>• 70+ published papers<br><br>Evaluates whether SHEL\'s &lt;5% beam quality degradation is sufficient to maintain target lethality at 300 kW+.',a:['What lethality metrics would Schriempf apply to SHEL at 300 kW?','How does the Schriempf/Lloyd evaluation split work for SHEL?']},
lloyd:{n:'Dr. Christopher Lloyd',m:'Navy Distinguished Scientist for Directed Energy — NSWCDD | ST Senior Executive | Appointed July 14, 2024 | Confidence: High',i:'<b>The Department of the Navy\'s foremost DE authority — and the head of the team that will physically receive, test, and evaluate the SHEL prototype at Dahlgren.</b><br><br><b>Appointment:</b> Navy Distinguished Scientist for Directed Energy, Scientific and Professional (ST) Senior Executive. Appointed July 14, 2024. One of the most senior science positions in the entire Navy civilian workforce.<br><br><b>Official mandate:</b> "Fulfills a critical mandate as the Department of the Navy\'s foremost authority in the research, development, test, evaluation, integration and deployment of directed-energy weapon systems and related technologies."<br><br><b>What his team does:</b><br>• Leads NSWCDD laser lethality efforts<br>• Integration experience from subcomponents up to full systems<br>• Rigorous testing, modeling, and simulation to drive requirements<br>• Regularly briefs senior DoD leaders, military leaders from allied nations, and government officials<br>• Has delivered HEL systems to Arleigh Burke destroyers on schedule under pandemic conditions<br><br><b>His approach:</b> "We\'re interested in overall weapon lethality. We have to understand weapon system performance specs, atmospheric conditions, and the impact on overall effectiveness. We work very closely with the atmospheric community."<br><br><b>SHEL critical path:</b> N241-041 specifies delivery to "NSWC Dahlgren Division" — Lloyd\'s organization. His team\'s positive technical assessment is required for Phase III recommendation.',a:['How do we engage Lloyd\'s team ahead of SHEL prototype delivery?','What evaluation criteria will NSWCDD apply to the SHEL prototype?','Draft an advance technical briefing for Lloyd\'s team']},
kitchens:{n:'David Kitchens',m:'Tech Support Contractor — PEO IWS | david.m.kitchens4.ctr@us.navy.mil | Confidence: Low',i:'<b>Contractor embedded in PEO IWS providing technical or program management support.</b><br><br>.ctr4 suffix indicates long-tenure embedded contractor. No public biography found. Consistent IWS meeting participant. Treat as useful secondary touchpoint for meeting logistics and document routing.',a:['What coordination role does Kitchens play in IWS reviews?']},
caird:{n:'John "Jack" Caird',m:'Contracts / COR (CTR) — PEO IWS | john.e.caird.ctr@us.navy.mil | Confidence: Low',i:'<b>Contractual compliance representative — attends IWS meetings to verify contractual obligations are met, not a technical contributor.</b><br><br>Standard COR function on a DoD SBIR Phase II. Has blocking authority on contract actions: modifications, deliverable schedule changes, funding actions. Engage Caird on administrative compliance; escalate technical issues to Anthony or Manke.',a:['What contract actions require Caird\'s involvement?']},
intel:{n:'Intellisense Systems Inc.',m:'SBIR Phase II Awardee | 21041 S Western Ave, Torrance, CA 90501 | Contract N00024-25-C-S242 · $1,399,977',i:'<b>Central hub of this map — developing SHEL under SBIR Phase II with NAVSEA/PEO IWS.</b><br><br><b>SHEL key specifications:</b><br>• Tunable diffraction grating — variable splitting ratio 50/50 to 20/80<br>• &gt;98.5% transmission efficiency (≤1.5% absorbed → 4.5 kW heat at 300 kW)<br>• &lt;5 ms switching time for rapid target handoff<br>• 31 MW continuous wave rated (100× Navy\'s 300 kW goal)<br>• Thermal management subsystem — mitigates thermal lensing<br>• &lt;5% PIBE beam quality degradation<br>• Automatic control and feedback loops<br>• Rugged substrates — deployable on Navy vessels<br><br><b>Phase II contractual deliverable:</b> Prototype hardware and software delivered to NSWC Dahlgren with complete test data, installation/operation instructions, and all auxiliary hardware/software.<br><br><b>Note on classification:</b> N241-041 states: "It is probable that the work under this effort will be classified under Phase II."<br><br><b>Business contact:</b> Selvy Utama · (310) 320-1827 · notify@intellisenseinc.com · UEI: C4Y5CNN55L37',a:['What is our Phase III transition strategy?','What BD actions should we prioritize this quarter?','Draft a capability one-pager for IWS 2.0 PM']},
lm_helios:{n:'Lockheed Martin — HELIOS / SNLWS',m:'Prime contractor · Rotary & Mission Systems | SBC fiber laser core',i:'<b>Prime contractor for HELIOS and presumptive JLWS prime — the industrial integrator SHEL must work through to reach fielded Navy systems.</b><br><br>LM delivered HELIOS (60 kW) to USS Preble August 2022. The 2008 Aculight acquisition gave LM ownership of the SBC fiber laser technology at HELIOS\'s core — the beam system SHEL interfaces with post-combining.<br><br><b>JLWS timeline:</b> $31.7M JBCS contracts Q4 2026 · $30M containerized JLWS by March 2027 · $675.93M through FY2031. CEO Taiclet: "four drone threats neutralized" Jan 2026.',a:['What is LM\'s SBC architecture and where does a beam splitter interface?','How do we make the case that SHEL belongs in the JLWS proposal?']},
loftus:{n:'Dr. Thomas H. Loftus',m:'POC — LM Aculight | Bothell, WA | thomas.h.loftus@lmco.com | Confidence: High',i:'<b>One of the original architects of the SBC laser technology that became the heart of HELIOS.</b><br><br>Listed as POC for Aculight Corporation in a 2023 Navy SBIR success story crediting Aculight\'s SBC fiber laser as the core HELIOS technology.<br><br>Named inventor on foundational SBC patents:<br>• US7535631B2 — Spectral beam combining of high-power fiber lasers<br>• US8526110B1 — SBC continuation<br><br>As SBC inventor, he understands better than anyone how a post-SBC beam splitter must interface with the optical path and what spectral characteristics must be preserved.',a:['What SBC output beam characteristics must SHEL preserve after splitting?','Draft an intro to Loftus connecting SHEL to his SBC patent architecture']},
afzal:{n:'Dr. Robert Afzal',m:'Senior Fellow — Lasers & Sensors, LM Aculight | Seattle | robert.afzal@lmco.com | Confidence: Very High',i:'<b>Lockheed Martin\'s most prominent public voice on directed energy and architect of their laser weapons technology roadmap.</b><br><br>• B.A. Trinity College (1984)<br>• ~10 years at NASA Goddard: lead laser developer on Mars Global Surveyor, ICESat, MESSENGER<br>• Co-founded laser startup, Providence RI → acquired by Aculight → acquired by LM 2008<br>• Senior Fellow — owns LM laser weapons technology roadmap<br><br>On HELIOS: "It\'s a watershed moment for us, to move out of the domain of S&T and into delivering real laser weapon system capability." His organizational buy-in on SHEL carries significant weight.',a:['What is Afzal\'s public position on scalable HEL and multi-target engagement?','How does SHEL\'s tunable grating align with the LM SBC roadmap?']},
seward:{n:'Dr. Anthony Seward',m:'Principal Systems Architect — Laser & Optical | LM, Albuquerque NM | anthony.j.seward@lmco.com | Confidence: High',i:'<b>Principal optical systems architect with the strongest adaptive optics and beam propagation credentials on the HELIOS team — will most rigorously evaluate SHEL\'s wavefront quality claim.</b><br><br>• B.S./M.S. EE (Optics) 1990/1992<br>• D.E.A. Optique et Photonique — Observatoire de Paris–Meudon (1994–95)<br>• PhD EE/Optics — New Mexico State University (2005)<br>• Prior: MZA Associates — DoD\'s leading wave-optics modeling firm; adaptive optics and beam propagation<br><br>SHEL\'s &lt;5% PIBE degradation claim is fundamentally a wavefront/beam propagation question. Seward will want wavefront error data across the full splitting ratio range.',a:['What wavefront quality data should we generate to address Seward\'s review?','What adaptive optics metrics would Seward apply to SHEL?']},
shepsis:{n:'Aleksandra "Aleks" Shepsis',m:'LM Fellow — Thermal Management | LM Aculight, Lynnwood WA | aleks.shepsis@lmco.com | Confidence: High',i:'<b>LM Fellow and definitive DE thermal management expert — the person who will assess whether SHEL\'s thermal design is credible at 300 kW.</b><br><br>• Pioneered first two-phase pumped loop thermal management for Army and Navy DE programs<br>• Designed low-SWaP airborne DE thermal system<br>• Led thermal architecture for 300 kW-class Army DE System (IFPC-HEL)<br>• SPIE Photonics West 2026 presenter<br>• University of Washington educated<br><br><b>The critical number:</b> &gt;98.5% efficiency = ~1.5% absorbed = 4.5 kW continuous heat in the grating element at 300 kW. Shepsis designed the full thermal system for 300 kW Army DE — she will immediately recognize whether SHEL\'s thermal approach is credible.',a:['What thermal interface data would Shepsis need to evaluate SHEL\'s grating heat load?','How does 4.5 kW grating heat compare to loads in the IFPC-HEL system Shepsis designed?']},
lindke:{n:'Chad Lindke',m:'Senior Staff Systems Architect — LM Aculight | Bothell/Lynnwood WA | chad.lindke@lmco.com | Confidence: High',i:'<b>Senior systems architect who likely defines the subsystem ICDs (Interface Control Documents) that SHEL must conform to for JLWS integration.</b><br><br>• Michigan Technological University<br>• Specialty: advanced system architecture for laser and sensor systems<br>• Expertise: COTS-based HW design, white paper authorship, critical item testing<br>• Background in system integration and test on ocean systems and ground-based radar<br>• Senior Staff level — below Fellow tier (Afzal, Shepsis) but above project engineers<br><br>His white paper authorship background makes him the right contact for a SHEL system integration architecture discussion.',a:['What system-level ICDs does Lindke define for HELIOS/JLWS subsystems?','Draft a SHEL system integration white paper aimed at Lindke\'s criteria']},
veen:{n:'Andrew ter Veen',m:'Project Engineer — HELIOS (Primary LM contact) | San Diego/Encinitas CA | andrew.ter.veen@lmco.com | Confidence: Medium',i:'<b>Primary day-to-day Lockheed contact for SHEL — the key relationship for commercial transition into LM\'s JLWS proposal.</b><br><br>Veen is the principal point of contact for LM\'s engagement with Intellisense on SHEL. Background includes time as a test technician at TE Connectivity before joining Lockheed; educated at MiraCosta College.<br><br>As project engineer, he understands HELIOS system architecture at the integration interface level. He would carry an internal SHEL inclusion proposal up through Morin and then to the senior technical staff.<br><br><b>Note:</b> Full surname is ter Veen (Dutch origin), not "Veen."',a:['Draft a SHEL Phase II progress brief for Andrew ter Veen','What integration specs would ter Veen need from SHEL for JLWS?']},
morin:{n:'Eugene Morin',m:'Project Engineering Manager — LM Defense & Space | Rhode Island (Middletown) | eugene.n.morin@lmco.com | Confidence: Medium',i:'<b>Engineering management lead above ter Veen — the LM decision-maker for whether SHEL gets included in a HELIOS/JLWS architecture proposal.</b><br><br>• B.S. — University of Massachusetts<br>• M.S. Ocean Engineering — University of Rhode Island (May 2019)<br><br>His ocean engineering background (maritime systems, structural mechanics) is relevant to shipboard integration. As project engineering manager, Morin is the right person to engage on teaming agreements and formal proposals to include SHEL as a JLWS subcomponent.',a:['What teaming structure would work for LM to bring SHEL into JLWS?','Draft an executive summary for Morin on SHEL capabilities']},
jlws:{n:'JLWS — Joint Laser Weapon System',m:'Army + Navy · $675.93M FY2027–FY2031 · Part of Golden Dome',i:'<b>The primary Phase III transition target for SHEL.</b><br><br>Joint Army-Navy program: containerized 150 kW scalable to 300–500 kW, designed to counter cruise missiles under Golden Dome homeland missile defense architecture.<br><br>• $675.93M through FY2031 (Army + Navy combined)<br>• Navy FY2027: $79.84M under SNLWS program element<br>• $31.7M JBCS contracts Q4 2026 (LM expected)<br>• $30M containerized JLWS by March 2027<br><br>SHEL\'s 31 MW rated capacity exceeds JLWS power levels by 100×. &lt;5 ms switching enables rapid target handoff. Must be on IWS 2.0 radar as JLWS subsystem candidate during requirements specification — happening now.',a:['How do we get SHEL into the JLWS subsystem specification before contract award?','What power and efficiency specs does JLWS require of a beam splitter?']},
jbcs:{n:'JBCS — Joint Beam Control System',m:'Navy · $31.7M contract expected Q4 2026',i:'<b>The beam control system for 300–500 kW class lasers — SHEL\'s splitting function fills the multi-target gap JBCS alone leaves open.</b><br><br>JBCS handles pointing, tracking, and atmospheric compensation. SHEL handles power splitting between engagement channels. Without a beam splitter, JBCS can only engage one target at a time per laser source. Getting SHEL specified as a JBCS interfacing subsystem in the Q4 2026 contract scope would be a major milestone.',a:['What is the JBCS architecture and where does SHEL interface?','Who at NAVSEA is writing the JBCS contract specification?']},
songbow:{n:'Songbow — ONR 400 kW Pulsed Fiber Laser',m:'ONR · Coherent Aerospace & Defense · Awarded 2025',i:'<b>Parallel Navy HEL R&D track — monitor for secondary SHEL transition path.</b><br><br>Songbow develops modular pulsed fiber lasers, beam combining, and control toward 400 kW. If Songbow\'s beam combining creates multi-output routing needs that SHEL\'s tunable splitting could fill, ONR engagement becomes a secondary transition path.',a:['Does Songbow\'s beam combining architecture create a secondary SHEL opportunity?']},
helios_ship:{n:'USS Preble (DDG-88)',m:'HELIOS host · Arleigh Burke DDG · Yokosuka, Japan',i:'<b>The only ship with a deployed HELIOS system — the operational data that benchmarks SHEL specs.</b><br><br>• Aug 2022: HELIOS delivered and installed<br>• FY2024: Drone engaged (first HELIOS airborne engagement)<br>• May 2025: CNO disclosed only 1/3 intended power — credibility crisis<br>• Aug 2025: LM insisted full power operational<br>• Jan 2026: CEO Taiclet — 4 drone threats neutralized<br>• Forward deployed Yokosuka since Oct 12, 2024<br><br>Preble\'s beam quality, thermal, and power output data is the ground truth SHEL specs should be benchmarked against.',a:['What beam quality and power data from USS Preble should SHEL spec reference?']},
rif:{n:'NAVSEA Rapid Innovation Fund (RIF)',m:'Fast-track bridge funding · Marker is RIF Execution Manager',i:'<b>The RIF can bridge SHEL between Phase II completion and a Phase III contract — controlled by Douglas Marker.</b><br><br>The RIF rapidly transitions mature technologies to the fleet, bypassing the full acquisition cycle timeline. Marker\'s dual role as PEO IWS SBIR Manager and NAVSEA RIF Execution Manager makes him the single person who can open this path. Frame SHEL Phase II deliverables with RIF eligibility in mind from the start.',a:['What are RIF eligibility criteria and how does SHEL meet them?','Draft a RIF transition pitch for Douglas Marker']}
};

let activeNode=null;
function toast(msg){const t=document.getElementById('toast');t.textContent=msg;t.classList.add('show');setTimeout(()=>t.classList.remove('show'),2800)}
function sendPrompt(text){if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(text).then(()=>toast('Copied: "'+text+'"'))}else{const ta=document.createElement('textarea');ta.value=text;ta.style.cssText='position:fixed;opacity:0';document.body.appendChild(ta);ta.select();document.execCommand('copy');document.body.removeChild(ta);toast('Copied: "'+text+'"')}}
function cp(){document.getElementById('pan').classList.remove('open');if(activeNode){document.getElementById(activeNode)?.classList.remove('active');activeNode=null}}
function op(id){const d=D[id];if(!d)return;if(activeNode)document.getElementById(activeNode)?.classList.remove('active');activeNode=id;document.getElementById(id)?.classList.add('active');document.getElementById('pn').textContent=d.n;document.getElementById('pm').textContent=d.m;document.getElementById('pi').innerHTML=d.i;const ar=document.getElementById('pa');ar.innerHTML='';if(d.a&&d.a.length){const lbl=document.createElement('div');lbl.className='ac-label';lbl.textContent='Copy prompt:';ar.appendChild(lbl);d.a.forEach(t=>{const b=document.createElement('button');b.className='ab';b.textContent=t+' \u2197';b.onclick=()=>sendPrompt(t);ar.appendChild(b)})}document.getElementById('pan').classList.add('open');document.getElementById('pan').scrollIntoView({behavior:'smooth',block:'nearest'})}
document.querySelectorAll('.nd').forEach(el=>el.addEventListener('click',()=>op(el.id)));

function mid(id){const cv=document.getElementById('cv'),el=document.getElementById(id);if(!el||!cv)return null;const c=cv.getBoundingClientRect(),e=el.getBoundingClientRect();return{x:e.left-c.left+e.width/2,y:e.top-c.top+e.height/2}}
function ln(s,a,b,col,dash,w){const pa=mid(a),pb=mid(b);if(!pa||!pb)return;const l=document.createElementNS('http://www.w3.org/2000/svg','line');l.setAttribute('x1',pa.x);l.setAttribute('y1',pa.y);l.setAttribute('x2',pb.x);l.setAttribute('y2',pb.y);l.setAttribute('stroke',col);l.setAttribute('stroke-width',w||'1');l.setAttribute('opacity','0.28');if(dash)l.setAttribute('stroke-dasharray','4 3');s.appendChild(l)}

function draw(){
  const s=document.getElementById('svgl');s.innerHTML='';
  const NV='#378ADD',DA='#0A7878',LM='#C84800',ID='#A87000',SR='#888880';

  // DON → Echelon II
  ln(s,'don','navsea',NV);
  ln(s,'don','n96',NV,true);
  ln(s,'don','nswccrane',NV,true);
  ln(s,'don','nswcdd',NV,true);

  // NAVSEA → PEO IWS, PMS 405
  ln(s,'navsea','peoiws',NV);
  ln(s,'navsea','pms405',NV);

  // N96 → IWS 2.0 (requirements feed)
  ln(s,'n96','iws20',NV,true);

  // NSWC Crane → HELCAP
  ln(s,'nswccrane','helcap',NV);
  ln(s,'nswccrane','manke','#888',true);

  // NSWCDD hierarchy
  ln(s,'nswcdd','lethlab',DA);
  ln(s,'nswcdd','lloyd',DA);
  // NSWCDD ↔ PMS 405 (TDA relationship)
  ln(s,'nswcdd','pms405',DA,true);
  // Lethlab ↔ Lloyd
  ln(s,'lethlab','lloyd',DA,true);

  // PEO IWS → IWS 2.0, admin contacts
  ln(s,'peoiws','iws20',NV);
  ln(s,'peoiws','marker',NV);
  ln(s,'peoiws','caird',NV,true);
  ln(s,'peoiws','kitchens',NV,true);

  // PMS 405 → Schriempf
  ln(s,'pms405','schriempf',NV);

  // IWS 2.0 → its personnel
  ln(s,'iws20','anthony',NV);
  ln(s,'iws20','manke',NV);
  ln(s,'iws20','dressman',NV);

  // Schriempf ↔ Lloyd (coupled evaluation)
  ln(s,'schriempf','lloyd',DA,true);

  // Gov contacts → Intellisense
  ln(s,'anthony','intel',NV,'','1.5');
  ln(s,'manke','intel',NV,true);
  ln(s,'dressman','intel',NV,true);
  ln(s,'schriempf','intel',NV,true);
  ln(s,'marker','intel',NV,true);

  // NSWCDD / Lloyd → Intellisense (prototype delivery — most important link)
  ln(s,'lloyd','intel',DA,'','2');
  ln(s,'lethlab','intel',DA,true);

  // Intellisense ↔ LM
  ln(s,'intel','veen',LM,'','1.5');
  ln(s,'intel','morin',LM,true);

  // LM umbrella → all individuals
  ln(s,'lm_helios','loftus',LM);
  ln(s,'lm_helios','afzal',LM);
  ln(s,'lm_helios','seward',LM);
  ln(s,'lm_helios','shepsis',LM);
  ln(s,'lm_helios','lindke',LM);
  ln(s,'lm_helios','veen',LM);
  ln(s,'lm_helios','morin',LM);

  // IWS 2.0 → LM program relationship
  ln(s,'iws20','lm_helios',NV,true);

  // Future programs
  ln(s,'iws20','jlws',SR,true);
  ln(s,'pms405','jlws',SR,true);
  ln(s,'lm_helios','jlws',LM,true);
  ln(s,'intel','jlws',ID,true);
  ln(s,'jlws','jbcs',SR);
  ln(s,'helcap','jlws',SR,true);
  ln(s,'jlws','helios_ship',SR,true);
  ln(s,'lm_helios','helios_ship',LM,true);
  ln(s,'marker','rif',NV);
  ln(s,'rif','jlws',SR,true);
}
setTimeout(draw,300);window.addEventListener('resize',draw);
</script>
</body>
</html>
